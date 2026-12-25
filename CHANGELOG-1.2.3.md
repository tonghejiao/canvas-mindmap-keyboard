# Changelog 1.2.3 / 更新日志 1.2.3

> 2026-12-25 · **Focus hotkey passthrough fix / 修复聚焦期间自定义快捷键失效**
> Hotfix on top of 1.2.2: keeps `Esc` exiting focus, restores the bound focus hotkey while focused.

## Fixed / 修复

**EN** — 1.2.2 pushed a standalone `Scope` (with no parent) to provide the default `Esc` exit. Obsidian's keymap dispatches a key to the top scope only and falls back via `scope.parent`; with `parent === undefined`, **every other hotkey was swallowed while focusing**, including the command hotkey bound to "Focus selected branch". As a result, pressing the hotkey again could neither exit focus on the same node nor switch focus to a newly selected node.

The fix constructs the scope with `app.keymap.getRootScope()` as its parent (the same pattern Obsidian's own `Menu` uses), so unregistered keys fall through to rootScope command hotkeys while `Esc` is handled first by the focus scope.

**中文** —— 1.2.2 为实现默认 `Esc` 退出聚焦推入了一个不带 parent 的独立 `Scope`。Obsidian 的按键派发只查栈顶 scope，未命中时靠 `scope.parent` 回落；由于 parent 为空，**聚焦期间其他所有快捷键都会被吞掉**，包括绑定在「聚焦选中分支」命令上的快捷键。于是聚焦后再次按快捷键既无法退出聚焦，也无法切换到新选中的子节点。

修法与 Obsidian 官方 `Menu` 一致：创建 scope 时把 `app.keymap.getRootScope()` 作为 parent，未注册按键自然回落 rootScope 的命令热键，`Esc` 仍由聚焦 scope 优先接管。

### Restored behavior / 恢复的行为

- Focused on a node, press the bound hotkey again on the **same node** → exits focus and restores the viewport / 已聚焦、选中仍是聚焦根，再按快捷键 → 退出聚焦并还原视口。
- Focused, **select another node** (e.g. a child) and press the hotkey → switches focus root to that node / 已聚焦、改选其他节点再按快捷键 → 切换聚焦根。
- `Esc`, breadcrumbs, the「退出」button, and all other 1.2.2 focus features remain unchanged / `Esc`、面包屑、「退出」按钮及 1.2.2 其余聚焦功能保持不变。

## Verification / 验证

- `test_focus.cjs` loads the shipping `main.js`: **25/25 passed** (2 new cases: `scope.parent = rootScope` with a simulated `Alt+.` dispatch through the top scope reaching rootScope hotkeys, plus the fallback path when `getRootScope` is unavailable).
- Legacy `test_edge_drag.cjs`: **6/6 passed**.

## Notes / 注意

- A full Obsidian restart is required after updating (the plugin does not hot-reload `main.js`).
- `versions.json` no longer lists the abandoned experimental `1.2.1` entry.
