# OpenCode Plugins

A collection of OpenCode V2 plugins, one agent, and a patched-build shim, all
sourced from this repo.

The repo has three top-level directories: `plugins/` holds the plugin packages,
`agents/` holds agent definitions, and `opencode-patch/` holds the patched-build
shim. Root-level files (`README.md`, `LICENSE`, `.gitignore`) are repo
housekeeping.

| Item | Type | Description |
| --- | --- | --- |
| [`subagent-abort`](./plugins/subagent-abort) | server | Registers the `abort_subagent` tool to interrupt active descendant subagent sessions of the calling session (one named descendant, or every running/waiting descendant). Still needed on stock v2.6.7 (stock `session.interrupt` drops `cancelBackground`; native alternative `opencode_session_interrupt`); the patched build restores `cancelBackground`. |
| [`subagent-abort-tui`](./plugins/subagent-abort-tui) | TUI | TUI command (`ctrl+d` / `/abort`) that aborts (interrupts) the child subagent session currently in view **and all of its descendant subagents, recursively**; child-only — does nothing on a main session. Aborting terminates them cleanly: the aborted sessions do not resume, so there is no follow-up activity. On stock v2.6.7 the TUI's `composer.subagent.interrupt` covers interrupting the viewed subagent; this plugin adds recursive, descendants-first subtree abort and on the patched build also cancels the subtree's background work. |
| [`subagent-message`](./plugins/subagent-message) | server | Registers the `message_agent` tool for lineage-scoped agent-to-agent messaging: send to your parent or a direct child only (siblings, non-descendants, and level-skips rejected). Steers an active target, otherwise queues a follow-up. Works on v2.6.7; native `opencode_session_prompt` / `subagent` alternatives exist, and the plugin's strict one-hop lineage guard is unique. |
| [`subagent-sidebar-tree`](./plugins/subagent-sidebar-tree) | TUI | TUI sidebar panel showing child subagent sessions as a nested tree — always sorted by spawn time (newest first, recursively), with a button to toggle showing done/interrupted sessions. Still required on v2.6.7: the stock host gates the core sidebar off for `parentID` sessions; uses `sidebar.content` where rendered and a right-pane `session.panel` fallback on stock hosts. |
| [`subagent-status`](./plugins/subagent-status) | server | `subagent-status` tool that probes a subagent's state without pulling its raw transcript into the caller's context. Three modes: `state` (default; lightweight, no LLM call), `summary` (opt-in; adds an LLM summary), and `all` (the name, state, and sessionID of every active subagent, no LLM call; content renders `name (state) [sessionID]`). |
| [`subagent-steer`](./plugins/subagent-steer) | TUI | TUI plugin for stock hosts: `ctrl+shift+s` / `/steer` opens a prompt dialog that sends a steer to the child subagent currently in view. The stock v2.6.7 TUI still hides its child `<Prompt>`; on the patched build the host's inline child steer composer (patch `0003`) already provides this, and non-TUI/agent use has native `opencode_session_prompt`. |
| [`keep-awake`](./plugins/keep-awake) | server | Keeps a Windows machine awake (display may power off; `keepDisplayOn` opts in) while any session/agent is busy. Windows-only. Still needed for Windows CLI/headless on v2.6.7; Desktop has native system-only keep-awake. |
| [`prefill`](./plugins/prefill) | server | Per-message opt-in message injection (assistant prefill / steering) via a trailing `#prefill` marker stripped before persistence. Still required on v2.6.7 (no upstream equivalent). |
| [`always-background`](./plugins/always-background) | server | Forces background execution for every tool call **except** `shell` and `subagent` via the `execute.before` hook; the exclude list is configurable. **Obsolete on v2.6.7** (subagents are always background and only `shell`/`execute` expose `background`; harmless no-op — do not install on v2.6.7; kept for older hosts). |
| [`opencode-patch`](./opencode-patch) | tooling | Reversible shim that makes `opencode` launch a patched build on an upstream v2.6.7 base (waiting/tick fix, sidebar `parentID` gate removal, child-session inline steer composer, foreground-only interrupt via `cancelBackground`, non-reviving cancellation so abort does not restart the subagent, and parked-`waiting` settlement so an aborted owner returns to idle), shipped as prebuilt **Windows x64** and **Linux x64/arm64** binaries, with a canonical combined patch (`patches/v2.6.7.patch`) plus the five per-fix patches (`0001`–`0005`, including `0004-cancel-background-interrupt` and `0005-abort-does-not-resume`), and switch/revert scripts. Built on upstream v2.6.7 (tag `v2.6.7`, commit `e78283a2217c8c7501c5b45a4687ab1781f8e8c2`); 54 files, +1555/−224, patched tree `d0e94083`. Older releases remain for rollback. |
| [`agents/forced-orchestrator.md`](./agents/forced-orchestrator.md) | agent | Nested-delegation orchestrator; only the `subagent`, `subagent-status`, `subagent-abort`, `message_agent`, `question`, and `skill` tools are allowed, everything else denied. |

## Installation instructions (for AI agents)

Paths below use `%USERPROFILE%` and `<repo-root>` placeholders — substitute
your own. Config root: `~/.config/opencode` (`$env:USERPROFILE\.config\opencode`).

### 1. Register plugins in `~/.config/opencode/opencode.jsonc`

Add entries to the top-level `"plugins"` array. `subagent-abort`,
`subagent-abort-tui`, `subagent-message`, `subagent-sidebar-tree`,
`subagent-status`, and `subagent-steer` are referenced **directly from this
checkout** (path-based, no copy step), so their `<repo-root>` paths point into
`plugins/`. `keep-awake`, `always-background`, and `prefill` load from
`~/.config/opencode/plugins/<name>/`, which must contain a **copy** (never a
symlink) of the repo's `plugins/<name>/` folder. On v2.6.7, `always-background`
is an obsolete no-op (see [Plugin status vs upstream v2.6.7](#plugin-status-vs-upstream-v267));
its entry below is kept only for hosts that still use it.

```jsonc
{
  "plugins": [
    "%USERPROFILE%\\.config\\opencode\\plugins\\keep-awake",
    { "package": "%USERPROFILE%\\.config\\opencode\\plugins\\always-background",
      "options": { "exclude": ["shell", "subagent"] } },
    { "package": "%USERPROFILE%\\.config\\opencode\\plugins\\prefill",
      "options": { "mode": "think-reply-continue", "thinkingSeed": "I should answer...",
                   "seed": "I will give my answer:", "userSeed": "Continue" } },
    { "package": "<repo-root>\\plugins\\subagent-abort" },
    { "package": "<repo-root>\\plugins\\subagent-abort-tui" },
    { "package": "<repo-root>\\plugins\\subagent-status" },
    { "package": "<repo-root>\\plugins\\subagent-message" },
    { "package": "<repo-root>\\plugins\\subagent-sidebar-tree" },
    { "package": "<repo-root>\\plugins\\subagent-steer" }
  ],
  "keybinds": {
    "app.exit": "ctrl+c,<leader>q"
  }
}
```

`subagent-abort-tui` claims `ctrl+d` (default `app.exit`), so the
`keybinds.app.exit` override above is what makes `ctrl+d` stop exiting the app.
Override its own shortcut with
`{ "keybinds": { "subagent.abort": "..." } }`.

Keep each plugin's existing entry (especially `prefill`'s `options` and
`always-background`'s `exclude`) intact when re-registering. If
`always-background` has no `options.exclude`, it defaults to
`["shell", "subagent"]`.

### 2. Refresh a copied plugin

Run from this repo root to copy a plugin into its live dir (repeat per copied
plugin: `keep-awake`, `prefill`, and `always-background` if used on an older
host):

```powershell
Copy-Item -Recurse -Force .\plugins\keep-awake\* "$env:USERPROFILE\.config\opencode\plugins\keep-awake\"
```

The directly-referenced plugins (`subagent-abort`, `subagent-abort-tui`,
`subagent-message`, `subagent-sidebar-tree`, `subagent-status`,
`subagent-steer`) need no copy — editing the checkout is enough after OpenCode
reloads.

### 3. Install the agent

The live agent dir on this host is `~/.config/opencode/agents/` (**plural**; the
host also accepts the singular `agent/`, but only `agents/` exists here). Copy
the definition into it:

```powershell
Copy-Item -Force .\agents\forced-orchestrator.md "$env:USERPROFILE\.config\opencode\agents\forced-orchestrator.md"
```

### 4. Install the `opencode-patch` shim (optional)

`opencode-patch/` makes the `opencode` command resolve to the patched build
(standalone binary first, with a source fallback), without touching the stock
installation. Apply it with:

```powershell
powershell -ExecutionPolicy Bypass -File .\opencode-patch\scripts\switch-patched.ps1
```

Open a **new** shell and verify (`opencode --version` prints `opencode v2.6.7-patched`).
Revert with `.\opencode-patch\scripts\revert-patched.ps1`; fresh installs can
create the shim dir with `.\opencode-patch\scripts\install-shim.ps1`. See
[`opencode-patch/README.md`](./opencode-patch/README.md) for the patch
contents, install details, and the optional build-from-source recipe.

The shim scripts above are **Windows-only**. On Linux, download the `patched-v2.6.7`
`opencode-patched-linux-x64.tar.gz` or `opencode-patched-linux-arm64.tar.gz`
asset, extract it, and put the `opencode` binary on your `PATH` — see
[`opencode-patch/README.md`](./opencode-patch/README.md#download--run-windows-x64-linux-x64-linux-arm64)
for the URLs, checksums, and steps.

### 5. Run the tests

From `plugins/subagent-sidebar-tree/` (the `.mjs` suites are portable):

```bash
node --experimental-strip-types test/subagent-sidebar-tree.test.mjs
node --experimental-strip-types test/subagent-server-safe.test.mjs
node test/tui-jsx-sanity.mjs tui.tsx
```

`subagent-abort` has its own portable suite. From `plugins/subagent-abort/`:

```bash
node --experimental-strip-types test/subagent-abort.test.mjs
```

`subagent-abort-tui` has its own portable suites. From `plugins/subagent-abort-tui/`:

```bash
node --experimental-strip-types test/subagent-abort-tui.test.mjs
node --experimental-strip-types test/subagent-server-safe.test.mjs
```

`subagent-message` has its own portable suite. From this repo root:

```bash
node --experimental-strip-types plugins/subagent-message/test/subagent-message.test.mjs
node --experimental-strip-types plugins/subagent-message/test/subagent-message-server-safe.test.mjs
```

`subagent-status` has a portable suite. From this repo root:

```bash
node --experimental-strip-types plugins/subagent-status/test/subagent-status.test.mjs
```

`subagent-steer` has its own portable suite. From `plugins/subagent-steer/`:

```bash
node --experimental-strip-types test/subagent-steer.test.mjs
OPENTUI_NODE_MODULES=<path-to-node_modules> node test/run-hint-test.mjs
```

The bun harness runners copy sources into a temp dir, link OpenTUI
`node_modules`, run `bun test`, and clean up. Point `OPENTUI_NODE_MODULES` at a
`node_modules` containing `@opentui/core`, `@opentui/solid`, and `solid-js` if
the default is wrong. From `plugins/subagent-sidebar-tree/`:

```bash
node test/run-visibility-test.mjs
node test/run-diagnose-overlay.mjs
node test/run-unified-test.mjs
node test/run-panel-test.mjs
```

`keep-awake` has its own portable suite. From this repo root:

```bash
node plugins/keep-awake/test/keep-awake.test.mjs
```

### 6. Behavior notes

- `subagent-sidebar-tree` adapts to the host: on patched/ungated builds it contributes to `sidebar.content` in the 42-col core sidebar; on stock v2.6.7 (which still gates the core sidebar off for `parentID` sessions) it auto-opens a right-pane `session.panel` fallback. Its `latestTaskDescription` title lookup recognizes both the legacy `task` and the v2.6.7 `subagent` tool names so resumed-child titles stay current.
- `subagent-abort` registers the `abort_subagent` tool, which interrupts the caller's own descendant subagent sessions (one by `sessionID`, or all running/waiting with `all: true`) and returns the aborted sessionIDs. It sends `{ sessionID, resume: false, cancelBackground: true }` with defensive fallbacks; on stock v2.6.7 `cancelBackground` is ignored (use native `opencode_session_interrupt`), while the patched build restores it so waiting sessions and their durable background work actually stop.
- `subagent-abort-tui` adds `ctrl+d` / `/abort` to abort the child subagent session currently in view **and all of its descendant subagents, recursively** (descendants first, then the viewed session). Child-only: on a main session (no `parentID`) both do nothing. A `keybinds` override (`"app.exit": "ctrl+c,<leader>q"`) is what makes `ctrl+d` stop exiting the app. The abort terminates them cleanly: the aborted sessions do not resume, so there is no follow-up activity. On the patched build the interrupt also passes `cancelBackground: true` so the subtree's background work is cancelled; on stock v2.6.7 the native TUI `composer.subagent.interrupt` covers interrupting only the viewed subagent.
- `subagent-message` registers the `message_agent` tool, which sends a message along a single direct lineage edge only — to the caller's parent or one of its direct children. Siblings, non-descendants, grandchildren, and level-skips to a root are rejected. A running/waiting target is steered; an idle target is queued. Recipients treat inter-agent content as untrusted. Stock v2.6.7 also offers native `opencode_session_prompt` and `subagent` follow-ups; this plugin remains for its explicit one-hop lineage tool with provenance framing and `steer`/`queue` selection.
- `subagent-status` defaults to `state` mode (a cheap `running`/`idle`/`waiting`/`finished` check with no LLM call). Pass `mode: "summary"` for state plus an LLM-generated 2-4 sentence summary; `summary` generation tries session-scoped `ctx.session.generate` first, then stateless `ctx.experimental.generate.text` on v2.6.7 (falling back to legacy `ctx.generate.text` on older hosts), and an explicit `model` override uses the stateless API first. `mode: "all"` lists every active (`running`/`waiting`) subagent in the caller's descendant subtree as `name (state) [sessionID]` with no LLM call.
- `subagent-steer` adds a `subagent.steer` command (`ctrl+shift+s`, `/steer`) that opens a prompt dialog and sends a steer to the viewed child subagent, plus a hint above the composer. It is still needed on stock v2.6.7, whose TUI still hides the child `<Prompt>`; on the patched build patch `0003` already provides the inline child steer composer (the plugin still works there as a redundant hint/alternative shortcut). For non-TUI/agent use, stock v2.6.7 provides `opencode_session_prompt`.
- `always-background` forces `background: true` on every tool call except those in its `exclude` list (default `["shell", "subagent"]`, which keep their own user-controlled `background` input). On v2.6.7 it is a harmless no-op because subagents always run in the background and only `shell`/`execute` expose a `background` input — do not install it on v2.6.7; keep it only for older hosts.
- `keep-awake` keeps the machine awake but lets the display sleep (`keepDisplayOn`/`mode: "display"` to keep it on). It is still needed for Windows CLI/headless hosts on v2.6.7; Desktop has native system-only keep-awake (`keep-awake.rs`) but no display-on mode or battery `EXECTIME` detection/apply flow, so the plugin remains useful there for those features.
- `prefill` is still required on v2.6.7 (no upstream equivalent).
- `opencode-patch` is a PATH shim, not a plugin: it launches the patched build (standalone binary first, with a `bun run` source fallback). Its patch set — canonical combined `patches/v2.6.7.patch` on an upstream v2.6.7 base (tag `v2.6.7`, commit `e78283a2217c8c7501c5b45a4687ab1781f8e8c2`), 54 files changed +1555/−224, patched tree `d0e940834d48ceb4046eea5a4cb28a7935cd165e`, with the per-fix `0001`–`0005` breakdown — adds the waiting/tick fix (with `hasOutstandingBackground` and parked child reports via `SubagentReport.parkWaiting`), removes the subagent sidebar gate, adds the child inline steer composer, makes a default interrupt foreground-only (`Esc Esc` stops only the foreground turn and leaves background tasks alone; `cancelBackground: true` restores the full stop and is used by `Session.remove` plus the TUI `/undo` and prompt take-back revert paths), and makes a cancelled job's notice non-reviving so aborting a subagent terminates it cleanly instead of restarting it. When that cancellation clears a waiting owner's last background marker, `settleWaitingIfIdle` publishes its interrupted terminal and releases the claim, so the owner returns to idle instead of staying stuck in `waiting`. Upstream v2.6.0 removed `packages/app` (so there are no app patch files and the old app model/status/revert hunks are gone), upstream v2.3.0 made subagents always background (so the old blocking-subagent teardown hunk in `tool/plugin/subagent.ts` is removed), and upstream's `location-activity.ts` inactivity reaper (PR #57416) retains locations with active executions/running background jobs, so that old reaper hunk remains intentionally unported. Older releases `patched-v2.1.4`, `patched-v2.0.27`, and `patched-v2.0.23` remain available for rollback but are built on older bases and are not patch-compatible with v2.6.7. See [`opencode-patch/PATCHES.md`](./opencode-patch/PATCHES.md) for the exact diffs, code changes, and verification results.

### 7. Plugin status vs upstream v2.6.7

Summary of the v2.6.7 audit; each plugin README is the source of truth for details.

| Plugin | Status on v2.6.7 | Notes |
| --- | --- | --- |
| [`always-background`](./plugins/always-background) | **Obsolete — do not install** | Subagents always run in the background, and only `shell`/`execute` expose `background`; the plugin is a harmless no-op on v2.6.7. Kept for older hosts. |
| [`keep-awake`](./plugins/keep-awake) | **Required for Windows CLI/headless** | Desktop has native system-only keep-awake; display-on mode and battery `EXECTIME` detection/apply still need this plugin. |
| [`prefill`](./plugins/prefill) | **Required** | No upstream equivalent. |
| [`subagent-abort`](./plugins/subagent-abort) | **Required on stock; patched restores full stop** | Stock v2.6.7 `session.interrupt` drops `cancelBackground`; native alternative is `opencode_session_interrupt` (and `opencode_session_prompt` + `subagent` to continue). The patched build restores `cancelBackground`; the plugin still adds descendant-scoped single/bulk abort with lineage/root guards. |
| [`subagent-abort-tui`](./plugins/subagent-abort-tui) | **Required for recursive subtree abort** | Stock TUI's native `composer.subagent.interrupt` interrupts the viewed subagent; this plugin adds recursive descendants-first subtree abort via `/abort` and `ctrl+d`, and passes `cancelBackground: true` (effective on the patched build). |
| [`subagent-message`](./plugins/subagent-message) | **Works unchanged (optional)** | Native `opencode_session_prompt` and `subagent` follow-ups exist; the plugin's unique offering is the strict one-hop `message_agent` lineage guard with provenance framing and `steer`/`queue` selection. |
| [`subagent-sidebar-tree`](./plugins/subagent-sidebar-tree) | **Required** | Stock v2.6.7 still gates the core sidebar off for `parentID` sessions; the plugin uses `sidebar.content` where rendered and its right-pane `session.panel` fallback on stock hosts. `latestTaskDescription` recognizes both `task` and `subagent` tool names. |
| [`subagent-status`](./plugins/subagent-status) | **Required on v2.6.7** | Compatible; default mode is `state` (no LLM call). Summary generation prefers `ctx.experimental.generate.text` for stateless calls, falling back to `ctx.generate.text` on older hosts, with session-scoped `ctx.session.generate` as the default path. |
| [`subagent-steer`](./plugins/subagent-steer) | **Required on stock TUI; redundant on patched build** | Stock v2.6.7 TUI still hides its child `<Prompt>`; patch `0003` provides the inline child steer composer on the patched build. Non-TUI/agent alternative: `opencode_session_prompt`. |

## License

MIT. See [LICENSE](./LICENSE). `subagent-sidebar-tree` is a derivative work based on `@madsoftwaredev/opencode-subagent-sidebar` (MIT); see [`plugins/subagent-sidebar-tree/LICENSE`](./plugins/subagent-sidebar-tree/LICENSE).
