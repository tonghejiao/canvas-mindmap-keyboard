# Changelog 1.2.5 / 更新日志 1.2.5

> 2026-12-29 · **修复bug (Fix a bug)**
> Bugfix release on top of 1.2.4: collapse-all → expand-all no longer flips left-hung subtrees to the right side.

## Fixed / 修复

**EN** —

- **Collapse / expand no longer corrupts left-expanded subtrees** — on a canvas containing left-hung branches, collapsing all nodes and then expanding them again could leave some descendants growing to the RIGHT of their parent, overlapping the parent. 1.2.5 fixes this at the root cause.

**Root cause**
1. `mmLayoutTrees`'s final edge-direction normalization iterated over **all** edges in the canvas. Nodes inside collapsed subtrees were hidden and did not participate in layout, so their direction record was absent and the normalization defaulted those edges to `right` — silently rewriting left-hung hidden edges.
2. Clicking the collapse button triggers `pointerup`; ~120 ms later `mmAdoptEdgeSides` saw "edge = right ≠ expected = left", mistook the rewritten hidden edge for a user drag intent, and persisted `right` into the per-canvas `expandSides` store. That polluted the inherited side of the whole subtree on the next expand/relayout.
3. Right-hung branches were unaffected because `right` is their default flow, so rewritten edges matched expectations and were never adopted.

**Fix** — added a `visited` guard to the edge-normalization loop in `mmLayoutTrees`: only edges whose `fromNode` was actually laid out in the current pass are rewritten; hidden collapsed subtree edges keep their original direction. Collapsed nodes' own direct child edges are still normalized correctly from their hang-side record.

**Cleanup for already-affected canvases** — previously polluted `expandSides` entries do not disappear on their own. Delete the affected entries (e.g. delete the `expandSides` map for that canvas in plugin `data.json` while Obsidian is closed, or re-drag those edges to the left). Legitimate left/right hang records are preserved.

**中文** —

- **修复「全部折叠 → 再展开」后左向子树部分节点跑右侧** —— 含左向分支的画布在全部折叠后再展开，左挂子树中部分子节点会翻到父节点右侧并与父节点重叠。1.2.5 从根因修复。

**根因**
1. `mmLayoutTrees` 末段「边方向归一化」遍历画布中的**所有**边；折叠隐藏的子树节点没有参与布局（无方向记录），归一化按默认 `right` 重写了这些隐藏的左挂边。
2. 点击折叠按钮触发 `pointerup`；约 120 ms 后 `mmAdoptEdgeSides` 发现「边 = right ≠ 期望 = left」，把被改写的隐藏边误判为用户拖边意图，将 `right` 写进按画布保存的 `expandSides` 挂侧记录，污染整棵子树的继承方向。
3. 右挂分支不受影响，因为 `right` 本就是其默认流向，改写后与期望一致、不会触发误采纳。

**修复** —— 给 `mmLayoutTrees` 的边重写循环加 `visited` 守卫：只归一化本次实际参与布局的节点边，隐藏子树边保持原值；折叠节点自身的直子边仍按挂侧记录正确重写。

**已污染画布的清理** —— 此前写入的错误 `expandSides` 记录不会自动消失：完全退出 Obsidian 后删除该画布的对应记录（或重新把相关连线根部端点拖回左侧）即可；刻意设置的左右挂侧记录应保留。

## Verification / 验证

- `test_leftexp6.cjs`: **6/6 passed** — reproduces the full pre-fix bug chain on real 25+ node canvas data (collapse → adopt pollution → expand → right-side overlap), verifies the fix prevents pollution, and confirms layout geometry is byte-for-byte identical to the un-collapsed baseline.
- Regression: `test_leftexp.cjs` **20/20**, `test_edge_drag.cjs` **6/6**, `test_focus.cjs` **26/26** — **58 assertions total, all green**.

## Notes / 注意

- A full Obsidian restart is required after updating (the plugin does not hot-reload `main.js`).
- 更新后需完全重启 Obsidian 生效（插件不热重载 `main.js`）。
