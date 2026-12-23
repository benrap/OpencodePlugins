# opencode-patched

Runnable **Windows x64**, **Linux x64**, and **Linux arm64** builds of OpenCode based on upstream **v2.6.7** (tag `v2.6.7`, commit `e78283a2217c8c7501c5b45a4687ab1781f8e8c2`), plus a five-patch set that adds a session **waiting** status, removes the subagent sidebar gate, adds an inline steer composer for child sessions, makes the default interrupt **foreground-only**, and makes abort terminate cleanly (a cancelled job no longer revives its owner, and a parked `waiting` owner settles instead of staying stuck).

---

## How to run it (TL;DR)

1. **Prebuilt binary (simplest)** — download the `patched-v2.6.7` asset for your platform below: the Windows zip (`opencode.exe`) or a Linux tarball (`tar -xzf` → `chmod +x ./opencode`), then run it from that folder.
2. **PATH shim (Windows)** — if you already use the `%USERPROFILE%\.opencode-patched\opencode.cmd` shim, **quit every running `opencode` process and relaunch**; `opencode` then resolves to the patched build. If the shim directory is missing from your `PATH`, re-run `scripts\switch-patched.ps1` (see [Install into PATH](#install-into-path-optional-windows)).
3. **Build from source** — see [Build from source](#build-from-source-optional).

**Confirm which build you are on:** `opencode --version` → `opencode v2.6.7-patched`.

**Roll back:** the previous **`patched-v2.1.4`** release (and the older **`patched-v2.0.27`** / **`patched-v2.0.23`** releases) remain available for rollback; those were built on older upstream bases and are **not patch-compatible with v2.6.7**. Alternatively run `scripts\revert-patched.ps1` to remove the shim from `PATH` and return to stock `opencode`.

---

## Download & run (Windows x64, Linux x64, Linux arm64)

No `bun`, no `node`, and no source tree are required — every asset contains a
self-contained binary.

### Windows x64

**Direct download:**

<https://github.com/benrap/OpencodePlugins/releases/download/patched-v2.6.7/opencode-patched-windows-x64.zip>

**Steps:**

1. Download `opencode-patched-windows-x64.zip` from the link above (110,805,852 B; SHA-256 `699E1C71A858D436EA23C3AAA08949A7B4959C4AE384AB82829EBC0F958DECDB`).
2. Unzip it to a folder of your choice. The zip contains a single self-contained `opencode.exe` at its root (252,923,904 B).
3. Run `opencode.exe` from that folder.
   - Optionally, add the folder to your `PATH` so you can run `opencode` from anywhere (see [Install into PATH](#install-into-path-optional-windows)).

### Linux x64 / arm64

**Direct downloads:**

- x64: <https://github.com/benrap/OpencodePlugins/releases/download/patched-v2.6.7/opencode-patched-linux-x64.tar.gz>
- arm64: <https://github.com/benrap/OpencodePlugins/releases/download/patched-v2.6.7/opencode-patched-linux-arm64.tar.gz>

**Requirements:** a glibc-based `x86_64` (ELF `e_machine` `0x3E`) or `aarch64`
(ELF `e_machine` `0xB7`) Linux host. The **x64** build is runtime-tested on
Ubuntu 24.04 LTS under WSL2 (`--version` prints `opencode v2.6.7-patched` and
`--help` exits 0; `serve`/API endpoints were not exercised). The **arm64** build
is cross-compiled and statically verified only (it was not executed on the
x86_64 build host; no arm64 runtime was available). The binaries are
dynamically linked against glibc — **no musl or baseline builds are
published** — and need nothing beyond glibc at runtime.

**Steps:**

1. Download the tarball matching your architecture from the links above.
2. Extract it: `tar -xzf opencode-patched-linux-x64.tar.gz` (arm64: `tar -xzf opencode-patched-linux-arm64.tar.gz`). Each archive holds a single root entry, `opencode`.
3. `chmod +x opencode` — GNU tar already restores mode 755, so this is only needed if your extractor dropped the executable bit.
4. Confirm the build: `./opencode --version` → `opencode v2.6.7-patched`.

**Linux assets:**

| Artifact | Size | SHA-256 |
|---|---:|---|
| `opencode-patched-linux-x64.tar.gz` | 110,731,696 B | `FE81E8674870CB95EA1DE08FBC1B0E68CF6F1EC2973D1B3D4AA6CD51B962143B` |
| `opencode-patched-linux-arm64.tar.gz` | 109,701,675 B | `C85BAC405569A491F54115006CAD7D5CF9711311516A9F3F1559C6BE002EDADB` |

Verify the download against the table (digests are shown uppercase; `sha256sum`
prints lowercase, and hex case is ignored):

```bash
sha256sum opencode-patched-linux-*.tar.gz
```

The extracted `opencode` binary is 250,861,744 B on x64 and 244,370,424 B on
arm64 (mode 755 inside each tarball).

> **Note:** the prebuilt assets above — the Windows zip, and the Linux x64 and
> Linux arm64 tarballs — are all the **`patched-v2.6.7`** release, built from
> the upstream v2.6.7 base. The older **`patched-v2.1.4`**, **`patched-v2.0.27`**,
> and **`patched-v2.0.23`** releases remain available for rollback; they were
> built on older upstream bases and are not patch-compatible with v2.6.7. To
> reproduce the current build from source, apply
> [`patches/v2.6.7.patch`](./patches/v2.6.7.patch) to a clean v2.6.7 checkout (or
> build from source, below).

**Notes:**

- On first use of `grep`/`glob`, OpenCode may download `ripgrep` automatically. This is standard OpenCode behavior; everything else in the bundle is self-contained.
- The Windows binary is **unsigned**, so Windows SmartScreen may show a warning. Choose "More info" → "Run anyway" if you trust this build.
- The Linux binaries are **unsigned** too: no distro packages, no signing or notarization step. Some browsers may warn on download; check the SHA-256 above.

---

## What this is

This is patched OpenCode built from upstream **v2.6.7** with the changes documented in [PATCHES.md](./PATCHES.md). In short:

- A **waiting** session status: while a turn's durable background work is still outstanding, `Execution.Succeeded` is withheld and the session reports `waiting` instead of flashing a spurious "done" tick. Outstanding work is computed by `hasOutstandingBackground` via `SessionBackground.blocking` (unacknowledged background jobs owned by the session or a descendant, pending promotable inbox items, and draining descendants; persistent shell jobs are skipped). Subagent reports are parked via `SubagentReport.parkWaiting`, keeping the child's held report/Job alive until the background work settles. The execution claim is kept while waiting — the turn is still in flight.
- The TUI treats `waiting` as busy (running), shows a "waiting for background work…" indicator, and does not render the completion tick until the work truly finishes. Session tabs treat any non-idle status as busy; a subagent tool part stays "running" while its child is waiting; the client `DataSessionStatus` and `session.status` event projection, schema status types, plugin TUI context types, and generated Rust client types all include `waiting`.
- The **subagent sidebar gate** is removed in `packages/tui/src/component/session-frame.tsx`, so child/subagent sessions render in the sidebar tree regardless of their `parentID`.
- **Inline steer composer for child/subagent sessions.** Viewing a child session now renders the normal host message composer; typing in it submits the text to the viewed child as a **steer** prompt (the host `Prompt` defaults `delivery` to `"steer"` and targets its `sessionID`). The composer's **agent type** reflects that subagent's own agent (not the main agent's), and only that agent is selectable while viewing the child, so submitting a steer does not switch the child's agent. The whole composer box uses a distinct **blue palette** and the placeholder **"Steer this subagent…"**, so it is obvious who is being spoken to. The subagent picker is no longer force-opened for children — it stays reachable via the "Toggle subagent picker" command (`session.child.first`, default `down`). Main-session behavior is unchanged.
- **`session.interrupt` takes `cancelBackground` (default `false`).** The default interrupt is **foreground-only**: it stops the live foreground turn but leaves the session's durable background jobs alone, and interrupting a `waiting` session (which has no active foreground execution) is a **no-op**. Passing `cancelBackground: true` restores the full-stop behavior — cancel outstanding background jobs in the session's subtree, interrupt active descendant executions, acknowledge their markers, and settle a parked `waiting` session with its interrupted terminal. `Session.remove` explicitly passes `true` (`yield* execution.interrupt(sessionID, { cancelBackground: true })`), so removing a session still tears down its durable work. The TUI `/undo` command (`session.undo`) and the prompt take-back interrupt also pass `true` when reverting (`cancelBackground: takeBack` in `component/prompt/index.tsx`, `cancelBackground: true` in `routes/session/index.tsx`). This is what `Esc Esc` needs: stop the agent in front of you without touching background tasks.
  > **Upstream changes / dropped hunks:** upstream v2.6.0 removed `packages/app` (Desktop moved to Rune), so there are no app patch files and the old app model/status/revert hunks are gone. Upstream v2.3.0 made subagents always run in the background, so the old blocking-subagent teardown hunk in `tool/plugin/subagent.ts` no longer exists and is not ported; cancellation now flows through the `Job`/`SubagentReport` paths (including `cancelIdle` settlement). Upstream's inactivity reaper (PR #57416) retains locations with active executions or running background jobs (`location-activity.ts`), so the old v2.0.27 reaper hunk remains **intentionally not ported**. `SubagentCompletion.finalText` from the old architecture no longer exists in v2.6.7; parked/held reports replace it.
- **Aborting a subagent stops it cleanly — no new turn.** A cancelled background job or subagent still admits its terminal notice into the owner's context, but the notice now carries `resume: false` when cancelled (in `tool/plugin/shell.ts` `notifyWhenDone` and `session/subagent-completion.ts` `deliver`), and cancelled subagent reports are admitted without waking or poking the parent (`SubagentReport.deliverReport`). Previously a cancelled notice was delivered with the default `resume: true`, so aborting a subagent woke the aborted session into a brand-new model turn and revived the parent too. Now only `succeeded`/`failed`/`error` completions resume the owner, so an abort terminates the subagent cleanly — no follow-up turn, no focus change, no parent revival — and restart recovery for a cancelled subagent is closed as well (a cancelled recovery notice settles its owner instead of waking it). When that cancelled notice clears the owner's **last** durable background marker, `SessionExecution.settleWaitingIfIdle` publishes exactly one interrupted terminal (`reason: "user"`) and releases the owner's claim, so a parent parked in `waiting` returns to idle instead of staying stuck. The same settle runs from `SubagentReport`'s cancelled delivery/suppressed-cancel/`cancelIdle` paths, from a cancelled background shell job, from the parked interrupt branch with no pending markers, and from the `jobs.onSettled` sweep of the waiting set for quiet/teardown cancellations. `settleWaitingIfIdle` is guarded by `settlingWaiting` so concurrent callers publish at most one terminal.

For the exact per-file diff, see **[PATCHES.md](./PATCHES.md)**: the canonical combined diff [`patches/v2.6.7.patch`](./patches/v2.6.7.patch) of the current build, plus the per-fix breakdown across `0001`–`0005` — before/after hunks, grouping, and how to apply them to a clean checkout.

**Diffstat:** 54 files changed, +1555/−224 (`patches/v2.6.7.patch`); verified patched tree `d0e940834d48ceb4046eea5a4cb28a7935cd165e` (`d0e94083`).

---

## Patch files

The **combined** diff is the canonical way to reproduce the current build; the
five numbered files are the per-fix breakdown of the same changes.

| Patch | Contents |
|-------|----------|
| `patches/v2.6.7.patch` | **Canonical combined diff** — the complete change set of the current patched tree. Apply to a clean **v2.6.7** checkout to reproduce the build. |
| `patches/0001-remove-parentid-sidebar-gate.patch` | Removes the `parentID` sidebar gate in `packages/tui/src/component/session-frame.tsx` (and drops the now-unused `useData` import). |
| `patches/0002-session-waiting-status-tick-fix.patch` | The waiting-status feature and completion-tick fix across schema, protocol/OpenAPI, client, plugin TUI context types, generated Rust client types, core execution/`SubagentReport` (`hasOutstandingBackground`, `waiting` set, `parkWaiting`), and TUI (footer indicator, session tabs busy, subagent tool part running), plus tests. No `packages/app` files. |
| `patches/0003-child-composer-steer.patch` | Makes a child session's host composer the inline steer composer (render the host `Prompt` instead of force-opening the subagent picker), makes the composer's agent type follow the viewed child's own agent, and gives the composer a distinct blue palette while viewing a subagent. Touches `packages/tui/src/routes/session/index.tsx`, `packages/tui/src/context/local.tsx`, `packages/tui/src/app.tsx`, `packages/tui/src/component/prompt/index.tsx`, and tests (`child-composer-steer.test.tsx`, `session-subagent-navigation.test.tsx`). |
| `patches/0004-cancel-background-interrupt.patch` | Adds `cancelBackground` (default `false`) to `session.interrupt`, making the default interrupt **foreground-only**, and folds in abort of a `waiting` session: with `cancelBackground: true`, outstanding durable background work in the session subtree is cancelled (`cancelBackgroundWork`), and a parked `waiting` session is settled with `settleWaitingIfIdle`. Interrupting a waiting session without the flag is a no-op. `Session.remove` passes `true`. Touches `packages/protocol`, `packages/server`, `packages/core` (`session.ts`, `session/execution.ts`, `session/session.ts`, `execution/subagent-report.ts` dependency), generated client files, generated `cli-rs` files and API skill docs, and core tests. The old `location-activity.ts` reaper hunk is obsolete upstream and intentionally omitted. |
| `patches/0005-abort-does-not-resume.patch` | Keeps a **cancelled** job's/subagent's notice non-reviving (`resume: false` when cancelled in `packages/core/src/tool/plugin/shell.ts` and `packages/core/src/session/subagent-completion.ts`; cancelled reports admitted without wake/poke in `packages/core/src/session/execution/subagent-report.ts`), and calls `settleWaitingIfIdle` when that notice clears the owner's last durable background marker (also in restart recovery and `cancelIdle`). Updates TUI `/undo` to pass `cancelBackground: true` and prompt take-back to pass `cancelBackground: takeBack` (true only when the prompt is empty and no prompts are pending). Touches `packages/core` (`execution/restart.ts`, `execution/subagent-report.ts`, `subagent-completion.ts`, `tool/plugin/shell.ts`), `packages/tui` (`component/prompt/index.tsx`, `routes/session/index.tsx`), and tests. No `packages/app` or blocking-subagent teardown hunks. |

The combined `patches/v2.6.7.patch` is canonical and applies to a clean upstream
**v2.6.7** checkout (commit `e78283a2217c8c7501c5b45a4687ab1781f8e8c2`). The five
numbered patches are the per-fix breakdown of the same changes and apply **in
order**; use plain `git apply` (not `--3way`) in a checkout with
`core.autocrlf=true`. See [PATCHES.md](./PATCHES.md) for the exact `git apply`
commands and the current patch contents.

---

## Install into PATH (optional, Windows)

On Windows, the `scripts/` folder contains helpers that point a command on your `PATH` at the patched standalone binary:

| Script | Purpose |
|--------|---------|
| `scripts/install-shim.ps1` | Fresh install: creates `%USERPROFILE%\.opencode-patched\opencode.cmd` that launches the patched binary. |
| `scripts/switch-patched.ps1` | Prepends the shim directory to your User `PATH` so `opencode` resolves to the patched binary. |
| `scripts/revert-patched.ps1` | Removes the shim directory from your User `PATH`, restoring the stock `opencode`. |

Run them with:

```powershell
powershell -ExecutionPolicy Bypass -File scripts\install-shim.ps1
powershell -ExecutionPolicy Bypass -File scripts\switch-patched.ps1
# ... later, to go back to stock:
powershell -ExecutionPolicy Bypass -File scripts\revert-patched.ps1
```

The generated `%USERPROFILE%\.opencode-patched\opencode.cmd` launches the patched binary from this artifact.

**Linux:** the PowerShell helpers above and the generated `opencode.cmd` do not
apply. Move or link the extracted binary somewhere on your `PATH` instead:

```bash
install -m 755 opencode ~/.local/bin/opencode
```

`~/.local/bin` is on `PATH` by default on most distributions; otherwise add it to
your shell profile, or install to `/usr/local/bin` with `sudo install -m 755 opencode /usr/local/bin/opencode`.

---

## Build from source (optional)

If you would rather build the binaries yourself from the patched source tree:

**Windows x64:**

```powershell
cd packages/cli
$env:OPENCODE_VERSION="2.6.7-patched"; $env:OPENCODE_CHANNEL="prod"
bun --bun ./script/build.ts --target=opencode-windows-x64 --skip-install
# => packages/cli/dist/cli-windows-x64/bin/opencode.exe
```

**Linux x64 / arm64:**

```bash
cd packages/cli
export OPENCODE_VERSION="2.6.7-patched" OPENCODE_CHANNEL="prod"

bun --bun ./script/build.ts --target=opencode-linux-x64
# => packages/cli/dist/cli-linux-x64/bin/opencode

bun --bun ./script/build.ts --target=opencode-linux-arm64
# => packages/cli/dist/cli-linux-arm64/bin/opencode
```

Both Linux binaries are glibc (gnu) builds; the `linux-arm64` target cross-compiles
on an x86_64 host.

**Native dependencies.** The `--skip-install` flag in the Windows recipe is only
safe once the target's native packages are present. A fresh clone needs them, so
either omit `--skip-install` for the first build of a target (the script then
runs `bun install --os="*" --cpu="*" --libc="*"` so the target native packages
are installed) or run `bun install` first. After that, `--skip-install` is fine.

The build requires **bun 1.4.4** (the version pinned by the root
`packageManager` field).

---

## Verification (summary)

- **Windows smoke test:** `opencode.exe --version` prints `opencode v2.6.7-patched` (exit 0); `--help` exits 0.
- **Linux x64 runtime:** verified on Ubuntu 24.04 LTS under WSL2 (x86_64): the extracted tarball binary (mode 755) and the raw binary both print `opencode v2.6.7-patched` for `--version` (exit 0), and `--help` exits 0. `serve` / `api/info` endpoints were not exercised.
- **Linux arm64:** cross-compiled and statically verified only; not executed on an arm64 host.
- **Focused tests / typechecks:** **752 pass / 25 skip / 0 fail** across 17 focused core files (777 tests; skips environment-gated); TUI **41 pass / 0 fail** (4 files); client **92 pass / 0 fail**; protocol **2 pass / 0 fail**; server **2 pass / 0 fail**; scoped typechecks clean for core, TUI, client, server, protocol, schema, and plugin — see [PATCHES.md](./PATCHES.md#verification) for the details.
