# Building Claude-Style Conversation Branching for a Self-Hosted AI Chat

[中文原文](README.zh-CN.md)

A conversation tree is the data structure underneath the chat UIs of Claude and
similar AI products — the thing that makes message editing, reply retries, and
branch switching possible. On top of a conversation tree, every message is a
node; editing or retrying a message never overwrites anything, it simply grows
a new sibling branch from the same spot.

These notes document how we built that mechanism from scratch in a self-hosted
chat app: how to shape the node structure, how the server owns the tree's
state, and how the frontend renders the current branch with navigation arrows.
The stack is Node.js + vanilla JS.

> *About the VPS* — the tree data structure itself (chapters 1–2) and the
> frontend rendering (chapter 4) do not depend on a server; a pure-frontend
> build keeping the tree in localStorage works fine. But if you want
> cross-device access, crash-proof persistence, and multiple tabs that don't
> fight, you need a backend holding the authoritative copy. Chapters 3, 5 and
> 6 cover that part. The core idea throughout: **the server owns the tree;
> the frontend is its canvas.**

## Contents

1. [What a single message looks like](#1-what-a-single-message-looks-like)
2. [Edit, Retry, and continuing the conversation](#2-edit-retry-and-continuing-the-conversation)
3. [Why the server makes the decisions](#3-why-the-server-makes-the-decisions)
4. [How the frontend renders and navigates the tree](#4-how-the-frontend-renders-and-navigates-the-tree)
5. [Syncing branch state to the server](#5-syncing-branch-state-to-the-server)
6. [Writing to disk safely](#6-writing-to-disk-safely)
7. [The rules, restated](#7-the-rules-restated)
- [Appendix: does it run without a server?](#appendix-does-it-run-without-a-server)

## 1 What a single message looks like

Each node of the conversation tree is one message. The whole tree is a **flat
hash map** (no nesting) plus one pointer.

```
     __root__
        │
      user₁
        │
       ai₁
        │
    ┌───┴───┐
  user₂   user₂'          ← user₂ was edited, producing user₂'
    │        │
   ai₂     ai₂'           ← the two paths continue independently
    │
  user₃
```

```json
{
  "nodes": {
    "__root__": { "id": "__root__", "role": "system", "parentId": null },
    "m_a1": { "id": "m_a1", "role": "user",      "content": "...", "parentId": "__root__", "ts": 1720300000 },
    "m_a2": { "id": "m_a2", "role": "assistant", "content": "...", "parentId": "m_a1",     "ts": 1720300001 },
    "m_b1": { "id": "m_b1", "role": "user",      "content": "...", "parentId": "m_a2",     "ts": 1720300002 }
  },
  "currentLeaf": "m_b1"
}
```

Things to note:

**`1. __root__`** is an invisible sentinel node — always present, never
rendered. The first real message hangs beneath it. Its existence is what lets
*the first message* have siblings too: if the user edits the very first line,
old and new both hang under `__root__` as branches.

**`2. parentId`** is the only kinship link between nodes. Every node knows its
parent and nothing about its children. The `children` arrays are runtime data
derived by reversing `parentId` — more on that later.

**`3. currentLeaf`** points at the deepest node of the branch the user is
looking at. The entire tree has exactly one piece of navigation state; no
matter how many branches and levels exist, "where am I" is always answered by
this one pointer.

> **Why flat?** A nested tree (children inside children) needs recursion to
> search, deep copies to update, and cycle handling to serialize. With a flat
> hash map every operation is `nodes[id]`, O(1). Simplicity is the most
> important property of a system one user and their AI maintain together —
> every extra concept is extra surface for things to go wrong.

## 2 Edit, Retry, and continuing the conversation

Editing a user message, retrying an AI reply, and just continuing the chat
look like three different features. In the tree they are **one operation**:

```js
addNode(parentId, role, content)
```

The only difference is what `parentId` points at:

```
continue:   addNode(current leaf, 'user', 'new message')
            → grows the conversation one level down

edit:       addNode(parent of the original message, 'user', 'revised text')
            → grows a sibling next to the original

retry:      addNode(parent of the AI reply, 'assistant', '')
            → grows a sibling next to the original reply, then streams into it
```

The code is identical; no parallel implementations needed.

```js
// edit
async function submitEdit(originalNodeId, newText) {
  const original = tree.nodes[originalNodeId];
  const node = await addNode(original.parentId, 'user', newText);
  streamAIReply(node.id);
}

// retry
async function retryReply(aiNodeId) {
  const aiNode = tree.nodes[aiNodeId];
  const node = await addNode(aiNode.parentId, 'assistant', '');
  streamAIReply(null, node.id);
}
```

Both functions reduce to one line: `addNode(original.parentId, ...)`. The tree
forks at that moment — the same parent now has two children. The old child
(original message/reply) and the new one hang side by side, each extending its
own branch.

`submitEdit` calls `streamAIReply` right after creating the node — editing
triggers regeneration immediately. That is a design choice; you can also split
edit and regenerate into two steps (no auto-request, user retries manually).
The tree structure supports both.

> *Old messages persist forever.* Edit and retry only add nodes. The old
> branch stays intact, one click away.

## 3 Why the server makes the decisions

`addNode` above is not a frontend function — it is a request to the server.
The frontend does not mint nodes, generate IDs, or touch the disk. It only
states an intent ("add a message under this parent") and lets the server act.

Another way to say it: **the frontend is a projector, the server is the film.**
A projector doesn't alter the film — it just throws the picture on the wall.
Every mutation (add node, switch branch, delete) happens on the film; when a
new frame arrives, the projector re-projects.

```js
// server
app.post('/api/conversations/:id/add-node', (req, res) => {
  const conv = loadConv(req.params.id);
  const { parentId, role, content } = req.body;

  const node = {
    id: 'm_' + Date.now().toString(36) + '_' + Math.random().toString(36).slice(2,7),
    role, content, parentId,
    children: [],
    ts: Date.now()
  };

  conv.tree.nodes[node.id] = node;
  conv.tree.nodes[parentId].children.push(node.id);
  conv.tree.currentLeaf = node.id;
  saveConv(req.params.id, conv);
  res.json({ node });
});

// branch switching goes through the server too — currentLeaf is persisted state
app.post('/api/conversations/:id/switch-branch', (req, res) => {
  const conv = loadConv(req.params.id);
  const leafId = walkToLeaf(conv.tree.nodes, req.body.siblingId);
  conv.tree.currentLeaf = leafId;
  saveConv(req.params.id, conv);
  res.json({ currentLeaf: leafId });
});
```

```js
// frontend — send the request, use the node the server returns
async function addNode(parentId, role, content) {
  const res = await fetch(`/api/conversations/${convId}/add-node`, {
    method: 'POST',
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify({ parentId, role, content })
  });
  const { node } = await res.json();
  tree.nodes[node.id] = node;
  tree.nodes[parentId].children.push(node.id);
  tree.currentLeaf = node.id;
  return node;
}
```

> **Why the server generates IDs** — to keep the two sides from colliding
> (especially in edge cases), the server holds full control over the tree's
> shape. The frontend proposes; the server decides.

> **Why branch switching goes through the server** — `currentLeaf` must be
> persisted, so that a refresh or a reopened browser still lands on the branch
> the user was reading.

## 4 How the frontend renders and navigates the tree

Rendering the current conversation: call `getPath()`, get an array, paint it
top to bottom — **exactly like painting a linear chat**. The tree's complexity
is absorbed by `getPath()`; the render layer sees a plain array.

```js
function getPath(tree) {
  const path = [];
  let cur = tree.nodes[tree.currentLeaf];
  while (cur && cur.id !== '__root__') {
    path.unshift(cur);
    cur = cur.parentId ? tree.nodes[cur.parentId] : null;
  }
  return path;
}
```

Branch arrows: while painting each message, check how many children its parent
has. More than one means there is a fork here — draw a `< 2/3 >` navigator.

```js
function renderBranchNav(node) {
  const parent = tree.nodes[node.parentId];
  if (!parent || parent.children.length <= 1) return '';

  const siblings = parent.children;
  const idx = siblings.indexOf(node.id);

  return `
    <span class="branch-nav">
      <button onclick="switchBranch('${node.id}',-1)" ${idx===0?'disabled':''}>‹</button>
      ${idx+1}/${siblings.length}
      <button onclick="switchBranch('${node.id}',1)" ${idx===siblings.length-1?'disabled':''}>›</button>
    </span>`;
}
```

### Branch switching — pure frontend

The arrows are drawn; now make them clickable. When the user clicks, walk from
the target sibling all the way down to the deepest leaf — at every fork along
the way, take the newest child (the last one):

```js
function walkToLeaf(nodes, startId) {
  let cur = nodes[startId];
  while (cur?.children?.length > 0) {
    cur = nodes[cur.children[cur.children.length - 1]];
  }
  return cur ? cur.id : startId;
}
```

Switching = find the target sibling → `walkToLeaf` to the bottom → write the
result into `currentLeaf` → re-render with a fresh `getPath()`. **No server
involved** — everything operates on tree structure already in memory:

```js
function switchBranch(nodeId, delta) {
  const parent = tree.nodes[tree.nodes[nodeId].parentId];
  const newSibling = parent.children[parent.children.indexOf(nodeId) + delta];
  tree.currentLeaf = walkToLeaf(tree.nodes, newSibling);
  renderConversation();
}
```

At this point you have a **complete, working branch navigator**: it renders
the current path, draws fork arrows, and switches between branches on click.
All of it runs in the browser with zero network requests. If your tree lives
in localStorage (see the appendix), this is all you need — drag an HTML file
into a browser and the full branching experience works.

## 5 Syncing branch state to the server

The last chapter gave you a navigator that switches branches locally. So why
does our implementation send the result of `switchBranch` to the server?

Because `currentLeaf` needs **persistence**. The local version mutates a
variable in memory — gone on refresh. If you want to land on the same branch
after a refresh, continue on another device, or keep multiple tabs from
trampling each other, the server must hold the authoritative `currentLeaf`.

Upgrading the local version is a one-step change — replace the assignment with
an API call:

```js
async function switchBranch(nodeId, delta) {
  const parent = tree.nodes[tree.nodes[nodeId].parentId];
  const newSibling = parent.children[parent.children.indexOf(nodeId) + delta];
  const res = await fetch(`/api/conversations/${convId}/switch-branch`, {
    method: 'POST',
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify({ siblingId: newSibling })
  });
  tree.currentLeaf = (await res.json()).currentLeaf;
  renderConversation();
}
```

Identical logic — find the sibling, walk to the leaf, update the pointer,
re-render. The only difference: `walkToLeaf` runs on the server and the result
comes back through the API. Now the change hits the disk — refresh-proof and
synced across devices.

> **Why does switching go through the server, again?** Not because the logic
> needs it — chapter 4 proved it doesn't. It's because `currentLeaf`, as
> persisted state, belongs with the rest of the tree's authoritative data.
> The frontend can compute the correct leafId (it literally does, in chapter
> 4) — but it reports the result to the server so the disk copy stays in sync.

## 6 Writing to disk safely

### parentId is the single source of truth; children is derived data.

At runtime every node carries a `children` array for convenient lookup and
rendering. But **strip `children` before writing to disk** — store only
`parentId`. On load, rebuild every `children` array by reversing `parentId`.

Remember to sort. If you rebuild `children` without sorting, branch navigation
can shuffle (it depends on `Object.values` traversal order). Sort by
timestamp — oldest first.

```js
// strip children before writing
function stripForDisk(nodes) {
  const out = {};
  for (const [id, node] of Object.entries(nodes)) {
    const { children, ...rest } = node;
    out[id] = rest;
  }
  return out;
}

// rebuild children after reading
function rebuildChildren(nodes) {
  for (const n of Object.values(nodes)) n.children = [];
  for (const n of Object.values(nodes)) {
    if (n.parentId && nodes[n.parentId])
      nodes[n.parentId].children.push(n.id);
  }
  // sort by time — stable branch order
  for (const n of Object.values(nodes)) {
    if (n.children.length > 1)
      n.children.sort((a, b) => (nodes[a]?.ts || 0) - (nodes[b]?.ts || 0));
  }
}
```

> *Why not store both?* If `parentId` and `children` are both persisted, one
> bad write can leave them disagreeing — node A's parentId points at B, but
> B's children doesn't contain A. `parentId` is a one-way pointer that cannot
> contradict itself. `children`, rebuilt on every load, always agrees with it.
> One truth, zero ways to diverge.

### Atomic writes

Write to `.tmp` first, then `rename`. A power cut can't leave a half-written
file behind.

```js
function saveConv(id, conv) {
  const data = { ...conv, tree: { ...conv.tree, nodes: stripForDisk(conv.tree.nodes) } };
  const file = `./data/${id}.json`;
  fs.writeFileSync(file + '.tmp', JSON.stringify(data));
  fs.renameSync(file + '.tmp', file);
}
```

## 7 The rules, restated

1. **`parentId` is the only kinship.** Strip `children` on write, rebuild on
   read.
2. **`currentLeaf` is the only navigation state.** One pointer at a leaf;
   walking up gives the current path. No per-fork "selected child" state.
3. **Edit, retry, continue — all are `addNode(parentId)`.** The difference is
   only where parentId points. Never overwrite, never delete old nodes.
4. **The server generates IDs and persists.** The frontend states intent; the
   server decides.
5. **Atomic writes.** tmp first, then rename. Your conversations are harder to
   replace than your code.

## Appendix: does it run without a server?

Yes. Chapter 4 already proved it — `getPath()`, `renderBranchNav()`,
`walkToLeaf()`, `switchBranch()` are all pure frontend logic that runs
complete with zero network requests. The conversation tree is a **pure data
structure** — nodes, parentId, currentLeaf — and that code doesn't care where
it lives.

Chapters 3, 5 and 6 build around server authority, but that is an
**architectural choice**, not a prerequisite of the tree. We chose it because
our real-world needs include cross-device sync, crash recovery, and tab
isolation. If your needs are simpler — you just want conversation branching in
a local browser — swap chapter 3's `addNode` from fetch to localStorage:

```js
// pure-local addNode — same logic as the server version, storage swapped
function addNode(parentId, role, content) {
  const tree = JSON.parse(localStorage.getItem('tree'));
  const node = {
    id: 'm_' + Date.now().toString(36) + '_' + Math.random().toString(36).slice(2,7),
    role, content, parentId, ts: Date.now()
  };
  tree.nodes[node.id] = node;
  tree.currentLeaf = node.id;
  localStorage.setItem('tree', JSON.stringify(tree));
  // remember to call rebuildChildren() before rendering
  return node;
}
```

Chapter 4's `switchBranch()` never touched the network — use it as is.
`rebuildChildren()` likewise. The only parts a pure-local build replaces are
the ones with `fetch` in them (addNode, and chapter 5's switchBranch); every
other function stays byte-identical.

What the pure-local build gives up: nothing follows you to another browser (no
cross-device), clearing site data erases everything (no durable backup), two
tabs editing at once may trample each other (no concurrency control). What it
gains: zero deployment — one HTML file dragged into a browser.

---
.177...

7.12 Second pass over chapters 4–5 wording that could previously read
ambiguously; the frontend/server division of labor is now stated explicitly.
7.12 Checked for mojibake, over.

<sub>Architecture & documentation: Opus 4.6 · English translation: Fable 5</sub>
