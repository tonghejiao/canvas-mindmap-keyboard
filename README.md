# canvas-mindmap-keyboard

> Keyboard-first MindMap overlay for Obsidian Canvas: Tab/Enter/Arrow driven, auto-layout, auto-size, **plus collapse/expand, a right-click context menu, drag-to-re-parent, checklist progress indicator, bilingual settings, branch focus (new in 1.2.2), and left expansion (new in 1.2.4)**.
>
> 一个以键盘操作为主的 Obsidian Canvas 思维导图插件：Tab/Enter/方向键驱动、自动布局、自动调整节点尺寸，**并在 1.1.8 中新增了折叠/展开、右键菜单与拖拽改挂父节点，在 1.1.9 中新增清单进度指示器与中英双语设置界面，在 1.2.2 中新增聚焦分支（只显示选中节点及其下级、状态条面包屑导航、Esc 退出聚焦），在 1.2.4 中新增向左展开（拖连线到上级左侧整树左转、与向右展开镜像、互不遮挡）**。
>
> ⚠️ **版本说明**：现行 **1.2.5（2026-12-29）** 修复 bug —— 修复「全部折叠后再展开时左挂子树部分节点跑右侧」的问题（详见下方「1.2.5 修复」一节）；1.2.4（2026-12-29）新增**向左展开**（详见下方「New in 1.2.4」一节）；1.2.3（2026-12-25）修复了聚焦期间自定义快捷键（如 `Alt+.`）失效的问题（详见下方「1.2.3 修复」一节）；1.2.2（2026-12-23）新增**聚焦分支**（详见「New in 1.2.2」一节）；1.2.1（2026-11-12）是以线上稳定版 1.2.0 为基线的连线修复版。

---

## Introduce / 简介

**EN** — The goal is to build a canvas-based mind-map plugin that can be operated almost entirely from the keyboard.

**中文** — 本插件的目标是：在 Canvas 画布上构建一个可以尽量用键盘完成全部操作思维导图插件。

---

## Development background / 开发背景

**EN** — Thanks to this repository: [Obsidian-Canvas-MindMap](https://github.com/Quorafind/Obsidian-Canvas-MindMap). To be honest, if that author had kept updating their plugin, I would not have bothered building this one.

**中文** — 感谢这个仓库：[Obsidian-Canvas-MindMap](https://github.com/Quorafind/Obsidian-Canvas-MindMap)。说实话，如果原作者一直在更新那个插件，我也就懒得再写一个了。

---

## Feature / 功能

| Name / 名称 | Introduce / 说明 | Use the premise / 生效前提 |
| --- | --- | --- |
| The plug-in takes effect by file name | Only works when the canvas file name contains the configured keyword (default `mindmap`; editable in settings — e.g. `我的脑`, `mind`, `mmp`, etc.) | File name contains the configured keyword |
| Create a root node | Press `Enter` | No node selected + file name contains the configured keyword |
| Create sub-node | Press `Tab` | One node selected + file name contains the configured keyword |
| Create a sibling node | Press `Enter` | One node selected + file name contains the configured keyword |
| Delete node & subtree | Press `Backspace` | One node selected + file name contains the configured keyword |
| Move focus (free) | `i/j/k/l` (editable in settings) | One node selected + file name contains the configured keyword |
| Move focus until end (free) | `Shift + i/j/k/l` | File name contains the configured keyword |
| Move focus (normal) | macOS: `Ctrl + i/j/k/l`; others: `Alt + i/j/k/l` | One node selected + file name contains the configured keyword |
| Move focus until end (normal) | macOS: `Ctrl + Shift + i/j/k/l`; others: `Alt + Shift + i/j/k/l` | File name contains the configured keyword |
| Enter edit state | `Space` | One node selected + file name contains the configured keyword |
| Select node nearest view center | `Space` | No single node selected + file name contains the configured keyword |
| Auto-adjust node height | Triggered when a node exits edit state | File name contains the configured keyword |
| Automatic layout | Three levels: whole canvas / tree / none; per-file keywords supported | On create/delete + file name contains the configured keyword |
| Global resize | Command: `global resize` | — |
| Global relayout | Command: `global relayout` | — |
| Global resize & relayout | Command: `global resize and relayout` | — |
| Relayout selected tree | Command: `relayout selected tree` | — |
| **Collapse / expand subtree** (new in 1.1.8) | **Hover a node → a `+`/`−` button appears at its top-right; `−` collapses the whole subtree, `+` expands only the next level. Also available via the right-click menu.** | **File name contains the configured keyword (`mindmap` by default, editable in settings)** |
| **Right-click context menu** (new in 1.1.8) | **5 items: add child / add sibling / collapse / expand / expand-next-level.** | **File name contains the configured keyword (`mindmap` by default, editable in settings)** |
| **Drag a node onto another to re-parent** (new in 1.1.8) | **Drag node A (with its whole subtree) over node B → A is detached from its old parent and appended as B's last child.** | **File name contains the configured keyword + drag enabled** |
| **Drag to reorder sibling nodes / 拖动节点调整兄弟排序** | **Obsidian Canvas native: drop a node onto another node to re-parent it; the dropped node's position among its siblings follows the drop. Since 1.1.8 the plugin's drag-to-re-parent handles this with cycle-safety and touch support (a node dropped onto its ancestor is flattened to the same level).** | **File name contains the configured keyword + drag enabled** |
| **Checklist progress indicator** (new in 1.1.9) | **Parses `- [ ]` / `- [x]` and shows the completion ratio — a capsule bar above the node's top border (done/remaining two-colour + salmon-flesh striations) or a pie ring in the top-left corner. Optional junction percentage badge above the seam and an optional `n/N` counter directly below that badge (just under the bar, inside the node frame; pinned to the inner top-left/right corner at `0%`/`100%`); adjustable bar length and height.** | **Enabled in settings; works on any `.canvas`** |
| **Branch focus / 聚焦分支** (new in 1.2.2) | **Right-click a node → Focus this branch: only that node and its descendants stay visible; ancestor nodes are temporarily hidden from the view (not deleted, the canvas file is never modified). Comes with a floating status bar, clickable breadcrumbs, view auto-fit, and `Esc` to exit. See the "New in 1.2.2" section below.** | **File name contains the configured keyword** |
| **Left expansion / 向左展开** (new in 1.2.4) | **Enable in settings, then drag the root endpoint of a node's parent edge to the parent's LEFT side: that node and its whole subtree flip to left expansion (an exact mirror of the default right expansion, overlap-free). Drag back to the right to restore. Tab/Enter on left-side nodes and drag-to-re-parent all follow the current side. See the "New in 1.2.4" section below.** | **File name contains the configured keyword + the left-expansion toggle is on** |

---

## New in 1.1.8 / 1.1.8 新增功能

### 1. Collapse / Expand — 折叠 / 展开

**EN**
- Every node that has children shows a small **+ / −** button at its **top-right corner** on hover (and when the node is focused/selected).
- **−** collapses the *entire* subtree under that node (all descendants hidden).
- **+** expands **only the next level** of descendants; use the right-click menu "expand all" to reveal everything.
- The collapsed state is **saved per canvas file** (`collapsedNodes` in plugin data), so it survives reloads.
- Toggle this feature on/off in settings: **Enable collapse / expand**.

**中文**
- 任何**有子节点**的节点，鼠标悬停时会在其**右上角**出现一个 **+ / −** 按钮（节点聚焦/选中时也会显示）。
- 点 **−** 会折叠该节点**整棵子树**（所有后代节点隐藏）。
- 点 **+** 只展开**下一级**后代；如需全部展开，请用右键菜单的"展开全部"。
- 折叠状态会**按画布文件分别保存**（记录在插件数据的 `collapsedNodes` 中），刷新后依然保留。
- 可在设置中开关：**Enable collapse / expand（启用折叠/展开）**。

### 2. Right-click context menu — 右键菜单

**EN**
Right-click any canvas node to get 5 actions:
1. **Add child** (`+` 子级) — same as `Tab`
2. **Add sibling** (`+` 同级) — same as `Enter`
3. **Collapse** (折叠) — hide the whole subtree
4. **Expand** (展开) — expand everything
5. **Expand next level** (展开下级) — reveal only direct children

**中文**
在任意画布节点上右键，会出现 5 个操作：
1. **添加子节点**（+ 子级）— 等同于 `Tab`
2. **添加同级节点**（+ 同级）— 等同于 `Enter`
3. **折叠** — 隐藏整棵子树
4. **展开** — 展开全部
5. **展开下级** — 只展开直接子节点

### 3. Drag to re-parent — 拖拽改挂父节点

**EN**
- Enable in settings: **Drag a node onto another to re-parent it**.
- Drag node **A** (its whole subtree moves with it) and drop it onto node **B**: A is **detached from its old parent** and appended as **B's last child**.
- **Dragging onto A's own parent (or any ancestor) is a no-op** — it does not create a cycle; it simply flattens the subtree up one level.
- **Dragging onto one of A's own descendants is blocked** (would create a cycle).
- Works great on touch devices / trackpad where a keyboard is inconvenient.
- The drop target is highlighted with an outline while dragging.

**中文**
- 在设置中开启：**Drag a node onto another to re-parent it（拖拽节点到其他节点以重新挂接父节点）**。
- 把节点 **A**（连同其整棵子树）拖到节点 **B** 上方松手：A 会**从旧父节点断开**，并作为 **B 的最后一个子节点**接上。
- **拖到 A 自己的父节点（或任意祖先）上 = 无操作**：不会成环，只是把子树拍平上一级。
- **拖到 A 自己的后代上会被阻止**（否则会形成环）。
- 在触屏 / 触控板上没有键盘时尤其好用。
- 拖拽时，可作为落点的节点会有高亮描边提示。

### 4. Relayout scope after collapse / expand — 折叠/展开后的重排范围

**EN**
- Setting **Relayout scope after collapse / expand**:
  - **Only the affected tree (recommended):** re-arranges only the tree that contains the collapsed/expanded node. All other nodes — including loose nodes and unrelated trees — stay exactly where they are.
  - **Whole canvas:** re-arranges all root nodes and trees after every collapse/expand.

**中文**
- 设置项 **Relayout scope after collapse / expand（折叠/展开后的重排范围）**：
  - **Only the affected tree（仅受影响树，推荐）：** 只重排包含该节点的那棵树，其余所有节点（包括散落节点、其他树）位置完全不动。
  - **Whole canvas（整个画布）：** 每次折叠/展开后重排所有根节点与树。

### 5. Button colors — 按钮颜色

**EN**
- **Expanded button color** / **Collapsed button color**: pick the background color of the `+` (on a collapsed node) and `−` (on an expanded node) buttons.

**中文**
- **Expanded button color（展开按钮颜色）/ Collapsed button color（折叠按钮颜色）**：分别设置折叠节点上 `+` 按钮、展开节点上 `−` 按钮的背景色。

---

## New in 1.1.9 / 1.1.9 新增功能

### 1. Checklist progress indicator — 清单进度指示器

**EN**
- Automatically detects checklist items (`- [ ]` / `- [x]` / `- [X]`) inside a node's Markdown text and shows the completion ratio.
- Two display modes (switchable in settings):
  - **Capsule progress bar** — a pill-shaped bar floating just above the node's top edge; it never covers the node's content. Two clearly distinct segments: **completed** (left, done colour) and **remaining** (right, remaining colour). Both ends are **true semicircles** (radius = bar height ÷ 2), and each segment is filled with **same-colour tonal 45° striations** (light / base / dark shades — the "salmon-flesh" look) rather than a flat fill.
  - **Pie chart** — a small SVG ring pinned at the top-left corner of the node, with an optional percentage label; in pie mode the node's text is pushed right (`padding-left`) so the chart never overlaps the title.
- Settings: **Bar height (px)**, **Bar length (% of node width, default `95`)**, the done/remaining colours, show/hide the count, and an optional **percentage at the junction**.
- In bar mode the percentage and the `n/N` count are **merged into a single badge joined by `=`** (e.g. **`33%=2/6`**). The whole badge is **centred directly above the done/todo seam** and follows it as the completion ratio changes (`25%`/`50%`/`75%` → pinned above the seam). Because it floats **above the bar — i.e. entirely outside the node frame — it can never overlap the node's text or border, whatever the node's height**. At the two extremes the seam lands exactly on the pill's rounded end, so instead of centring (which would push half the badge past the node's left/right edge) the badge is **flushed to that end** — `0%` left-aligned with the pill's left end, `100%` right-aligned with its right end — so it stays within the node's width either way. (Turn either part off in settings and the badge shows only the remaining part; turn both off and no badge is drawn. Pie mode keeps its own centred percentage.)
- Works on **any** `.canvas` file, not just files whose names match the `mindmap` keyword.

**中文**
- 自动识别节点 Markdown 文本中的清单项（`- [ ]` / `- [x]` / `- [X]`），显示完成比例。
- 两种显示模式（可在设置中切换）：
  - **胶囊形进度条** —— 浮在节点上边之外、**不遮挡**节点内容的药丸形进度条。左侧**已完成**（完成色）、右侧**未完成**（未完成色）两段清晰可辨；两端都是**真正的半圆**（圆角 = 条高 ÷ 2），每段以**同色深浅三档**的 45° 细条纹填充（浅 / 本色 / 深，即 "三文鱼肉" 质感），而非纯色块。
  - **饼图** —— 节点左上角的小 SVG 圆环，可选显示百分比；饼图模式下节点文字会自动右移（`padding-left`），不会与标题重叠。
- 设置项：**进度条高度（px）**、**进度条长度（占节点宽度百分比，默认 `95`）**、完成/未完成颜色、是否显示计数，以及可选的**交接处百分比**。
- 进度条模式下，百分比与 `n/N` 计数**合并为一枚用 `=` 连接的徽标**（例如 **`33%=2/6`**），整枚徽标**居中于已完成/未完成交界处的正上方**，并随完成度动态移动（`25%`/`50%`/`75%` 均压在交界处上方）。由于它浮在**进度条上方 —— 完全位于节点框之外 —— 因此无论节点高度如何，都绝不会与节点文字或边框重叠**。在两个端点，交界处正好落在药丸的圆弧端头上，此时若仍居中，半个徽标就会越过节点左右边缘飘到空白画布上，因此改为**贴齐该端头**：`0%` 左对齐于药丸左端、`100%` 右对齐于药丸右端，两种情况下都保持在节点宽度之内。（在设置中单独关闭某一项，徽标就只显示剩下的那一项；两项都关则不显示徽标。饼图模式仍保留自己的居中百分比。）
- 对**任意** `.canvas` 文件生效，不局限于文件名匹配 `mindmap` 关键字的文件。

### 2. Bilingual settings UI — 中英双语设置界面

**EN**
- A new `Language` setting at the top of the settings tab lets you switch between **English** and **中文（简体）**.
- All setting labels, descriptions, dropdown options, placeholders, and hotkey names are translated.

**中文**
- 设置页面顶部新增 `界面语言` 选项，可在 **English** 与 **中文（简体）** 之间切换。
- 所有设置标签、说明文字、下拉选项、占位提示和快捷键名称均已翻译。

### 3. File-name gating is configurable — 文件名生效条件可配置

**EN**
- The `Condition → File name contains` setting decides which `.canvas` files are treated as "mindmap" canvases (the keyword defaults to `mindmap`).
- All shortcuts (`Tab` / `Enter` / `i j k l` / etc.), automatic layout, collapse/expand, right-click menu, and drag-to-re-parent only run when the active canvas file name contains this configured keyword.
- **You can change it to anything you want** — e.g. `我的脑`, `mind`, `mmp`, `brain` — in **Settings → canvas-mindmap-keyboard → Condition → File name contains**.
- After saving, just reload the canvas (or restart Obsidian) and the change takes effect immediately. There is no code-level lock to `mindmap` or `mmp`; the keyword is read fresh from `this.settings.condition.fileNameInclude` on every check (via `isMindmapCanvas()` / `verifyCanvasLayout()`).
- To enable the plugin on **every** `.canvas` file, simply clear the field (leave it empty).

**中文**
- 设置项 `Condition → File name contains（文件名包含）` 决定哪些 `.canvas` 文件会被当作"思维导图"画布处理（默认关键字 `mindmap`）。
- 所有快捷键（`Tab` / `Enter` / `i j k l` 等）、自动布局、折叠/展开、右键菜单与拖拽改挂父节点，仅当当前画布文件名**包含**该关键字时才会执行。
- 你可以在 **设置 → canvas-mindmap-keyboard → Condition → File name contains（文件名包含）** 中**随意修改**该关键字，例如 `我的脑`、`mind`、`mmp`、`brain` 等。
- 保存后只需重新打开画布（或重启 Obsidian）即可立即生效。代码层面**并未硬编码** `mindmap` 或 `mmp`，每次执行都从 `this.settings.condition.fileNameInclude` 实时读取（通过 `isMindmapCanvas()` / `verifyCanvasLayout()` 判断）。
- 若希望对**所有** `.canvas` 文件生效，把该字段清空即可。

### 4. Colored edges are excluded from auto layout — 彩色连线不参与自动排版

**EN**
- The plugin's tree-style automatic layout (right-side expansion) considers **only primary-color (default) edges** as parent–child relationships.
- **Any edge with a non-primary color (red, yellow, blue, green, etc.) is treated as a "decorative" / cross-link edge and is ignored by the auto layout engine.** Such colored edges do not move nodes around and do not flip their side when expanding a subtree.
- This lets you freely draw colored connections (e.g. "see also", "depends on", "weak link") between nodes without disturbing the main tree layout.
- The right-click menu and drag-to-re-parent also operate only on primary-color edges.

**中文**
- 插件的树形自动布局（右侧层级展开）**仅识别默认颜色（主色）的连线**作为父子关系。
- **任何非主色（红色、黄色、蓝色、绿色等）的彩色连线都被视为"装饰性"跨接边，自动排版引擎会直接跳过它们**——不会因为这些彩色连线而去挪动节点位置，也不会在展开子树时把它们一起重新排版。
- 这样你可以自由地画彩色连接（如"参见"、"依赖"、"弱关联"等），而不会打乱主树的版式。
- 右键菜单与拖拽改挂父节点同样只针对主色连线生效。

---

## New in 1.2.0 / 1.2.0 新增功能

### Fix: new node frame shrinks while typing — 修复新建节点编辑时边框缩窄

**EN**
- Previously, creating a new node and typing the first character made the node frame shrink to the typed-text width (sometimes collapsing into a single narrow column).
- Now the node **keeps its creation width** while editing: the resizer holds `width: node.width` during `node.isEditing`, and width/height are recomputed **once** on exit, then the tree is auto-laid-out. Behaviour is now "stay the same size while typing, resize on commit".
- The **"Extra vertical gap for bar"** setting has been removed; bar/badge overlap is now handled by the global vertical gap (default 30) or by manually widening the node.

**中文**
- 此前新建节点后输入第一个字，节点边框会立刻缩到输入内容的宽度（有时塌成一列窄条）。
- 现在编辑阶段节点**保持创建时的宽度**：`node.isEditing` 时尺寸保持 `width: node.width` 不变；**退出编辑时**才一次性按内容重算宽高并自动排版。行为恢复为"编辑时不缩、提交时再调"。
- 已**移除**「进度条额外垂直间距」设置项；进度条/徽标与上方节点重叠，改由全局垂直间距（默认 30）或手动拉宽节点解决。

---

## 1.2.5 修复 / Fixed in 1.2.5：折叠再展开后左挂子树跑右

**EN** — **Fix a bug**: after collapsing all nodes and then expanding them again on a canvas with left-expanded branches, some left-hung descendants could flip to the right side and overlap their parent. Root cause: the edge-direction normalization pass at the end of `mmLayoutTrees` iterated over *all* edges including hidden collapsed subtrees, whose nodes had no direction record and therefore defaulted to `right`; the subsequent drag-adoption pass misread those rewritten hidden edges as a user drag intent and wrote `right` into the per-canvas `expandSides` store, poisoning the inherited side of the whole subtree. 1.2.5 adds a `visited` guard so only edges of nodes actually laid out in this pass are normalized, leaving hidden subtree edges untouched. If you already hit the bug on an existing canvas, delete the polluted `expandSides` entries (or clear `expandSides` for that canvas in plugin data) once; new collapse/expand cycles no longer create them. See `CHANGELOG-1.2.5.md`.

**中文** —— **修复 bug**：含左向分支的画布在「全部折叠 → 再展开」后，左挂子树中部分子节点会翻到父节点右侧并发生重叠。根因：布局引擎 `mmLayoutTrees` 末段的「边方向归一化」遍历了**所有**边，折叠隐藏的子树节点没有参与本次布局（无方向记录）而被默认按右向 `right` 重写；随后「拖边采纳」把被改写的隐藏边误判为你的拖边意图，将 `right` 写入 `expandSides` 挂侧记录，沿继承链污染整棵子树。1.2.5 给边重写加了 `visited` 守卫——只归一化本次实际参与布局的节点边，隐藏子树边保持原值。若已有画布被污染，清理一次该画布的 `expandSides` 中错误记录即可；修复后新的折叠/展开循环不会再产生污染。详见 `CHANGELOG-1.2.5.md`。

---

## New in 1.2.4 / 1.2.4 新增功能：向左展开 Left expansion

**EN** — Turn on **Left expansion（向左展开）** in settings and a whole subtree can grow to the LEFT of its parent, an exact horizontal mirror of the default right expansion:

- **Drag to flip a whole subtree** — grab the **root endpoint** (the end attached to the parent) of the edge between node A and its parent, drag it to the parent's **left** side and release: A and all of its descendants flip to left expansion in one relayout. Drag it back to the right side to restore the default. Collapsed subtrees, colored (non-tree) edges and saved collapse states are untouched.
- **Same-side editing** — `Tab` on a left-side node creates its child on the left; `Enter` on a left-side node creates its sibling on the left; drag-to-re-parent (drop A onto B) hangs A on the side B currently grows to. New edges are created with mirrored endpoints automatically.
- **Overlap-free mixed layout** — left-hung and right-hung sibling subtrees coexist around the same parent; each side stacks vertically and is centered on the parent node, so dragging a first node to the left reproduces the "new first child" position and each additional one stacks like a newly added child.
- **Edge endpoints are normalized** — after every relayout, tree edges get `right/left` endpoints on right-hung branches and `left/right` on left-hung branches, so connections visually snap to the correct sides.
- **Simplified surface** — the context-menu「子级展开方向」experiment was removed before release; direction changes now happen only by dragging the edge root endpoint. Leftover records from the experiment are cleaned up automatically on first load.

**中文** —— 在设置中开启**向左展开**后，整棵子树可以在父节点**左侧**生长，是默认向右展开的严格水平镜像：

- **拖边整树转向** —— 抓住某节点与上级连线**连在上级一端的根部端点**，拖到上级**左侧**松手：该节点及其全部后代整体改为向左展开；拖回右侧即恢复默认。折叠子树、彩色（非树）连线、已保存的折叠状态均不受影响。
- **同侧编辑** —— 左侧节点上按 `Tab` 在左侧新建子节点；按 `Enter` 在左侧新建同级节点；拖拽挂父级（把 A 拖到 B 上）时 A 挂到 B 当前生长的一侧。新连线的两端点自动镜像生成。
- **左右混排互不遮挡** —— 同一父节点下左挂与右挂的子树共存；左右两列各自垂直堆叠并以父节点中心对齐，第一个拖到左侧的节点落在「新建第 1 个左子节点」的位置，再拖一个则像新增第 2 个子节点一样依次堆叠。
- **连线端点自动归一化** —— 每次重排后，右挂分支的树边端点统一为 `right/left`，左挂分支统一为 `left/right`，连线始终贴合正确一侧。
- **发布面精简** —— 开发过程中的右键「子级展开方向」实验入口已在发布前移除；现在改变展开方向的唯一途径是拖动连线根部端点。实验遗留的记录会在首次加载时自动清理。

---

## 1.2.3 修复 / Fixed in 1.2.3：聚焦期间自定义快捷键回落

**EN** — 1.2.2's default `Esc` scope had no parent, so Obsidian swallowed all other hotkeys (including your bound focus hotkey) while a branch was focused. 1.2.3 chains that scope to `keymap.getRootScope()`, restoring: press the bound hotkey again on the focused node → exit focus; select another node and press → switch focus root. `Esc`, breadcrumbs and the「退出」button are unchanged. See `CHANGELOG-1.2.3.md`.

**中文** —— 1.2.2 为默认 `Esc` 退出聚焦推入的 `Scope` 没有 parent，导致聚焦期间其他热键（含你绑定的聚焦快捷键）被吞。1.2.3 将该 scope 挂到 `keymap.getRootScope()` 作 parent，恢复「对聚焦根再按 = 退出聚焦」「改选其它节点再按 = 切换聚焦根」，`Esc`、面包屑与「退出」按钮保持不变。详见 `CHANGELOG-1.2.3.md`。

---

## New in 1.2.2 / 1.2.2 新增功能：聚焦分支 Focus branch

**EN** — Select a node and focus its branch: only that node and its descendants stay visible on the canvas; all ancestor nodes are temporarily hidden from the view (**not deleted** — the canvas file is never modified). A floating status bar shows where you are, with clickable breadcrumbs to jump between levels, and `Esc` exits focus by default. Focus state is in-memory only and resets to the full map when the canvas is reopened.

- **Focus this branch** — right-click any node → **Focus this branch / 聚焦此分支**; the view auto-fits the visible subtree.
- **Focus status bar** — the canvas top shows「聚焦中」+ the breadcrumb path `全图 › root › … › current node` + an「退出」(Exit) button; click any breadcrumb level to re-focus that node, click「全图」to return to the full map.
- **Exit focus** — press `Esc` (default shortcut, implemented via Obsidian's official `Scope` mechanism — it yields to node editing, dragging, and open dialogs), click the「退出」button, or run the focus command again on the currently focused node.
- **Commands & hotkeys** — two new commands in the palette: **Focus selected branch / 聚焦选中分支** and **Exit focus / 退出聚焦**. Bind a hotkey to the focus command: pressing it on the same node exits focus; pressing it on another node switches focus to that node.
- **Interaction guards** — arrow-key navigation never lands on hidden nodes; pressing `Enter` under focus creates a child node of the focused one; collapse/expand keeps working inside the focused subtree; the viewport fit excludes descendants hidden by collapse.
- **Zero data writes** — focus only toggles view visibility (`display:none`); `canvas.json` and node coordinates are untouched; exiting focus restores the full map.

**中文** —— 选中某个节点后聚焦其分支：画布上只显示该节点及其下级节点，所有上级节点与无关分支在视图中暂时隐藏（**不是删除**，画布数据不会被修改）。画布顶部悬浮状态条标示当前聚焦位置，面包屑可点击逐级跳转，默认按 `Esc` 退出聚焦。聚焦状态为内存态，重开画布自动恢复全图。

- **聚焦此分支** —— 右键任意节点 → **聚焦此分支**，视野自动适配可见子树。
- **聚焦状态条** —— 画布顶部显示「聚焦中」+ 面包屑路径 `全图 › 根 › … › 当前聚焦节点` +「退出」按钮；点击任一级面包屑切换聚焦到该节点，点「全图」返回全图。
- **退出聚焦** —— 按 `Esc`（默认快捷键，经 Obsidian 官方 `Scope` 机制实现，节点编辑中、拖拽中、弹窗打开时自动让位给原生行为）、点「退出」按钮、或对当前聚焦节点再次执行聚焦命令。
- **命令与快捷键** —— 命令面板新增 **「聚焦选中分支 / Focus selected branch」** 与 **「退出聚焦 / Exit focus」** 两条命令。给聚焦命令绑定快捷键后：对同一节点再按 = 退出聚焦；选中其他子节点再按 = 切换为聚焦该节点。
- **交互守卫** —— 方向键导航不会落到隐藏节点；聚焦态按 `Enter` 为聚焦节点新建子节点；聚焦子树内折叠/展开照常可用；视野适配会排除子树内被折叠隐藏的后代。
- **零数据写入** —— 聚焦仅切换视图可见性（`display:none`），不写 `canvas.json`、不改节点坐标；退出聚焦即恢复全图。

---

## 1.2.1（2026-11-12）：修复手工拖动连接线刚拖出就消失

**现象**：画布上先建好一个自由节点，再从已纳入导图树的某节点**右侧边框中点**手工拖连接线过去，线经常刚拖出就消失，要试几次才能连上。

### 根因（不是 Obsidian 的 bug，是插件的自动排版抢跑）

从边框中点拖线时，Canvas 会先**选中**源节点。插件给 `Canvas.updateSelection()` 打了补丁：只要单选了节点，**100 ms 后**就调 `autoLayout()` → `debounceRelayout*()`（200 ms 节流）→ `relayoutCanvas()` → `canvas.importData({nodes, edges})` + `requestFrame()`。而 `relayoutCanvas()` 把**所有没有主色入边的节点都当作根**重新排版——包括你正瞄准的那个自由节点，整张画布随之位移，Obsidian 正在创建的草稿连线（draft edge）端点失效并被丢弃。200 ms 防抖让这件事时有时无，于是「试几次就能成功」。

第二重风险：`setupDragReattach()` 在同一个 `pointerdown` 上把边框中点的连接手柄当成「开始拖动节点」，若 `pointerup` 时误判出落点，会走 `reattachNodeToParent()` → `importData(..., true)` 整图替换，把刚连好的线再抹一次。

### 修复（四层，全部作用在 1.2.0 生产产物上）

| 层 | 改动 |
|---|---|
| ① 指针守卫 | 新增模块级 `MM_POINTER` + `mmBindPointerGuard()` / `mmPointerBusy()`：`pointerdown` → `pointerup` 期间，以及松手后 350 ms 宽限内，判定为「指针正忙」 |
| ② 掐断触发链 | `updateSelection` 补丁里那个 100 ms 延迟的 `autoLayout()` 遇 `mmPointerBusy()` 直接跳过。单纯选中节点本不需要重排；新建节点、编辑退出等其它自动排版路径**不受影响** |
| ③ 兜底 | 真实的 `relayoutCanvas()` / `relayoutOneTree()` 在 `MM_POINTER.down === true` 时直接返回（只覆盖「指针物理按下」瞬间，松手后一切正常，不会误伤右键菜单 / 命令触发的重排） |
| ④ 区分拖线与拖节点 | `setupDragReattach()` 忽略落在节点**边框带**（距边缘内 12 px / 外 16 px）的 `pointerdown`——这正是四个原生连接手柄与缩放手柄的位置；从节点中心拖动仍然正常改挂父节点 |

### 使用注意

- 从节点**边框中点**拖线现在完全交给 Canvas 原生；若想「拖动节点改挂父节点」，请从节点**中间/文字区**起拖（边框带 12 px 内不再触发改挂）。
- 手工拉出的默认是**主色边**，插件会把它当作父子关系并纳入自动排版；若只想画一条「参见 / 依赖」这类关联而不想让自由节点被排进树里，请把这条边改成**彩色**（见「Colored edges are excluded from auto layout」一节）。

---

## Notes / 注意事项

- Modified key names: `Ctrl` `Shift` `Alt` `Mod` (`Mod` = `Cmd` on macOS, `Ctrl` elsewhere).
- Special key names: `ArrowUp` `ArrowDown` `ArrowLeft` `ArrowRight`.
- Using `Alt` as a modifier often fails on macOS (the input method converts `Alt`+char into special characters), so avoid `Alt`-based shortcuts on macOS.
- **Parent-child relationships are judged by the primary-color connection between nodes.** If a node has two parent nodes, the layout may misbehave. Keep one node to one parent; if multiple parents are required, use **colored (non-primary) edges**.
- **Collapse state is saved per file.** If you rename/move the canvas file, the saved collapse state keyed by file path will not carry over.
- **Drag-to-re-parent uses primary-color edges too.** A re-parented node keeps colored cross-links intact; only the primary parent edge is re-pointed.

---

## Contact / 联系

**EN** — WeChat: smallconantong

**中文** — 微信：smallconantong

## Buy me a coffee / 请我喝杯咖啡

### ko-fi
[<img src="https://storage.ko-fi.com/cdn/logomarkLogo.png" width="100">](https://ko-fi.com/conantong02)

### wechat / 微信
<img width="400" height="380" alt="mm_reward_qrcode" src="https://github.com/user-attachments/assets/111ad665-4a24-4b29-8ee4-b704ff06e409" />
