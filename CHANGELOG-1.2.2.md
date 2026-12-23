# Changelog 1.2.2 / 更新日志 1.2.2

> 2026-12-23 · **Focus branch companion UX / 聚焦分支配套体验**
> Builds on 1.2.1: right-click any node → "聚焦此分支" (Focus this branch) shows only that node and its descendants.

## New / 新增

1. **Focus status bar / 聚焦状态条**
   - While focusing, a floating bar at the top of the canvas shows "聚焦中", clickable breadcrumbs and a "退出" (Exit) button. It disappears automatically on exit.
   - A signature guard prevents rebuild loops caused by DOM mutations; view-layer only, never touches `canvas.json`.

2. **Breadcrumbs / 面包屑导航**
   - `全图 › 根 › … › 当前聚焦节点`. Click any level to switch the focus to that node; click "全图" to return to the whole map.
   - Node labels use the first line of text (trimmed, max 24 chars), falling back to the file name / node id.

3. **Viewport bbox fix / 视野适配修正**
   - `fitFocusView()` now excludes **all** hidden nodes — including descendants hidden by collapse *inside* the focused subtree — so the fitted view hugs the actually visible nodes instead of leaving dead space.

4. **Escape exits focus by default / Esc 默认退出聚焦**
   - No hotkey setup needed: press `Esc` while focusing to exit.
   - Implemented via the official `Scope` + `app.keymap.pushScope()` mechanism (top of the keymap stack). Released when exiting focus / switching focus / unloading the plugin.
   - Yields to native behavior while editing a node, dragging, or when a modal/menu is open, or when the focused canvas is not the active view.

## Unchanged / 保持不变

- The "Focus selected branch" command keeps its phase-1 behavior: pressing the bound hotkey again on the focused node exits focus; selecting another node and pressing the hotkey switches the focus to that branch.
- Right-click menu, arrow-key navigation guard, `Enter`-creates-child under focus, zero `canvas.json` writes, in-memory focus state (reopening the canvas restores the full map).
- Parent-child detection still uses colorless primary edges; colored edges (e.g. the "源笔记 md" link in `mmp.canvas`) are treated as decoration.

## Verification / 验证

- `test_focus.cjs` loads the shipping `main.js`: **24/24 passed** (hidden sets, collapse interplay, viewport bbox, navigation guard, menu/commands, state lifecycle, status bar & breadcrumbs, Escape scope, phase-1 behavior regressions).
- Legacy `test_edge_drag.cjs`: **6/6 passed**.

## Notes / 注意

- A full Obsidian restart is required after updating (the plugin does not hot-reload `main.js`).
- If you don't see the focus bar after updating, check that Obsidian version is current and restart once more.
