# Changelog 1.2.4 / 更新日志 1.2.4

> 2026-12-29 · **Left expansion / 向左展开**
> New feature release on top of 1.2.3: a whole subtree can grow to the LEFT of its parent, an exact horizontal mirror of the default right expansion. Drag an edge root endpoint to the parent's left side to flip the subtree; drag back to restore.

## New / 新增

**EN** —

- **Left expansion toggle** — new setting **「向左展开 / left expansion」** (off by default). When on, tree edges hanging on the parent's left side turn the child and its whole subtree into left expansion.
- **Drag-to-flip** — grab the **root endpoint** of the edge between node A and its parent, drag it to the parent's **left** side and release: A and all descendants flip to left expansion in one relayout; drag back to the right to restore. The dragged intent is absorbed before layout, validated against the derived tree flow, and persisted per canvas file (`expandSides` in plugin data).
- **Same-side editing** — `Tab` on a left-side node creates its child on the left; `Enter` on a left-side node creates its sibling on the left; drag-to-re-parent hangs the dropped node on the side its new parent currently grows to. New edges carry mirrored endpoints (`left/right`) automatically.
- **Overlap-free mixed layout** — the auto-layout engine now supports left/right mixed trees: each side stacks vertically and is centered on the parent node, reproducing the "new first child / new n-th child" geometry, and every relayout normalizes tree-edge endpoints (`right/left` vs `left/right`).
- **Event-hardened drag-to-re-parent** — reparenting detection binds on `document` capture phase, re-checks the drop target at the final pointer position on release, delays the data rewrite 80 ms so it is not overwritten by Obsidian's own drag finalization, and re-verifies the re-parent 350 ms later.

**中文** —

- **向左展开开关** —— 设置页新增**「向左展开」**开关（默认关闭）。开启后，挂在父节点左侧的树边会把该子节点及其整棵子树翻转为向左展开。
- **拖边整树转向** —— 抓住某节点与上级连线**连在上级一端的根部端点**，拖到上级**左侧**松手：该节点及其全部后代整体左转；拖回右侧即恢复。拖动意图在排版前被吸收、与推导的树流向核对后按画布文件分别保存（插件数据 `expandSides`）。
- **同侧编辑** —— 左侧节点上按 `Tab` 在左侧新建子节点；按 `Enter` 在左侧新建同级节点；拖拽挂父级时按新父节点当前生长侧挂接。新连线端点自动镜像（`left/right`）。
- **左右混排互不遮挡** —— 自动排版引擎支持左右混合树：左右两列各自垂直堆叠、以父节点中心对齐（等价于「新建第 1 个 / 第 n 个左子节点」的几何），每次重排都会把树边端点归一化为 `right/left`（右挂）或 `left/right`（左挂）。
- **挂父级事件层加固** —— 改挂检测绑定到 `document` 捕获阶段、松手时按最终指针位置重检目标、数据重写延迟 80 ms 以免被 Obsidian 拖拽收尾覆盖、350 ms 后复核补挂。

## Removed / 移除

- The experimental context-menu「子级展开方向（子级向左/向右）」entry and its backing `expandDirs` store were removed before release; direction changes happen only by dragging the edge root endpoint. Legacy `expandDirs` records are deleted automatically on first load.
- 发布前移除了实验性质的右键菜单「子级展开方向（子级向左/向右）」入口及其 `expandDirs` 存储；改变展开方向只通过拖动连线根部端点。实验遗留的 `expandDirs` 记录在首次加载时自动删除。

## Verification / 验证

- `test_leftexp.cjs` loads the shipping `main.js`: **20/20 passed** (toggle-off degradation, mirror geometry vs 1.2.3, subtree inheritance, drag-adopt/restore, top/bottom-guard, same-side Tab/Enter, mixed-tree overlap-free, two real-canvas regressions — 25+ node file, colored edges untouched, plus event-level reparent cases).
- Legacy `test_edge_drag.cjs`: **6/6 passed**. `test_focus.cjs`: **26/26 passed**.

## Notes / 注意

- A full Obsidian restart is required after updating (the plugin does not hot-reload `main.js`).
- 更新后需完全重启 Obsidian 生效（插件不热重载 `main.js`）。
- If you used an internal leftexp build: your old right-click direction records are cleaned up on first load; per-node left/right hang records (`expandSides`) are preserved.
- 若此前用过内部 leftexp 构建版：右键方向旧记录会在首次加载时清理；各节点左右挂接记录（`expandSides`）保留。
