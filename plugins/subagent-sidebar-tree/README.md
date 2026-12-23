# subagent-sidebar-tree

An OpenCode V2 TUI plugin that shows live **child subagent sessions** in the
sidebar as a nested tree.

> **Based on [`@madsoftwaredev/opencode-subagent-sidebar`](https://github.com/madsoftwaredev/opencode-plugins) (MIT).**
> This is a modified derivative. The original copyright notice is preserved in
> [`LICENSE`](./LICENSE) (Copyright (c) 2026 MadSoftwareDev). This fork is not
> the original work and does not claim sole authorship.

## Features

- Nested tree of descendant subagent sessions with Unicode box-drawing
  connectors (`├─`, `└─`, `│`), sorted by **spawn time, newest first** at every
  level (recursively).
- Per-agent colors with a deterministic fallback palette, plus status labels
  (`running`, `done`, `failed`, `stopped`).
- Two-line rows: session label + status on the first line, task/title preview on
  the second.
- Running sessions are always visible; finished sessions linger briefly
  (60s window); running descendants keep their finished ancestors visible so the
  tree stays connected.
- A clickable **`Show done (N)` / `Hide done`** button in the tree header toggles
  whether **done/failed/interrupted** (all terminal outcomes) sessions stay
  visible past the 60s window. `N` is the number of terminal sessions currently
  hidden. Default off, in-memory only (reset on every activation).
- Collapsible: shows up to 8 subagents inline with a `+N more` expander and a
  scrollable expanded view.
- Click a row to open that subagent session.

### Ordering

Siblings at every level are ordered by spawn time descending: a session's
`time.created` when the host provides it, otherwise its `time.updated`. Ties
break by `time.updated` descending, then by session id ascending, so the order is
fully deterministic. The order is independent of the 60s visibility window and of
the `Show done` toggle: turning finished sessions on/off only changes which rows
are shown, never their order.

## Install

```bash
opencode plugin add ./plugins/subagent-sidebar-tree
```

Or reference the path in `opencode.jsonc`:

```jsonc
{ "plugins": [{ "package": "./plugins/subagent-sidebar-tree" }] }
```

The plugin exposes a no-op `server` entrypoint and the `tui` entrypoint declared
in `package.json` (`oc-plugin: ["server", "tui"]`).

## Tests

Requires Node.js >= 22 (uses `--experimental-strip-types` to run the TypeScript
module directly):

Run from this plugin folder (works in the repo, a git worktree, or a copied
live config dir — the two `.mjs` suites resolve plugin sources relative to
the test file):

```bash
node --experimental-strip-types test/subagent-sidebar-tree.test.mjs
node --experimental-strip-types test/subagent-server-safe.test.mjs
node test/tui-jsx-sanity.mjs tui.tsx
```

### Visibility test

`test/subagent-sidebar-visibility.test.tsx` renders the real `SubagentSidebar`
component through the OpenTUI test renderer inside a reproduction of the core
app/session-frame layout, and asserts that the sidebar is actually visible: it
is a flex sibling pinned to the right edge at the sidebar width and full height,
contains the subagent family tree, and does not cover the main or bottom panel
(which are resized to make room). It also asserts that a root session renders the
tree in the sidebar as well.

It needs the OpenTUI packages. Run the self-contained runner, which copies the
plugin sources into a throwaway harness, links `node_modules` at a checkout
that has `@opentui/core`, `@opentui/solid` and `solid-js`, runs the test, and
cleans up:

```bash
node test/run-visibility-test.mjs
```

Set `OPENTUI_NODE_MODULES` to that `node_modules` path if the default is wrong.
The runner deliberately keeps the live plugin folder free of `node_modules`, so
it cannot change how the running TUI resolves the plugin's imports.

## OpenCode v2.6.7 status

Still required on v2.6.7: the stock host continues to gate the core sidebar off
for `parentID` sessions, so the plugin uses `sidebar.content` where the sidebar
renders and its right-pane `session.panel` fallback on stock hosts. The
`latestTaskDescription` title lookup recognizes both the legacy `task` and the
v2.6.7 `subagent` tool names so resumed-child titles stay current.

## How the sidebar is shown for subagents

On hosts that render the core `Sidebar` for subagent sessions (the patched /
ungated build), the sidebar is laid out as a flex sibling of the session pane,
so the host resizes the main panel to make room for it. The plugin contributes
the subagent family tree to `sidebar.content`, and it appears in the right pane
without covering the main or bottom panels.

On **stock** OpenCode v2.6.7 (and earlier stock V2 hosts) the core sidebar is
gated off for `parentID` sessions, so `sidebar.content` never mounts for them.
The plugin detects that (the slot render callback did not run) and auto-opens a
right-pane `session.panel` fallback (`subagent-tree`) for the child session,
showing the same tree. The whole family (the root's descendants: parent,
siblings and children of the current session) is shown, so the user sees where
they are in the tree.

An earlier revision rendered an absolutely-positioned overlay from the `app` slot
to work around the sidebar gate. That overlay only covered the main panel (or the
core sidebar) and has been removed in favour of `sidebar.content` plus the
`session.panel` fallback.
