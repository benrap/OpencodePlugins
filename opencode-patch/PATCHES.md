# PATCHES — patched OpenCode on upstream v2.6.7

This document describes the patch set that turns a pristine upstream **v2.6.7**
checkout into the tree this repository builds and ships as **`v2.6.7-patched`**.

- **Base:** upstream tag `v2.6.7`, commit `e78283a2217c8c7501c5b45a4687ab1781f8e8c2`.
- **Five numbered patches**, applied in order `0001` → `0005`, plus one
  **canonical combined diff**, `patches/v2.6.7.patch`, which is the same change
  set in a single file.
- **Canonical combined diff:** 54 files changed, **+1555 / −224**.
- **Patched tree:** `d0e940834d48ceb4046eea5a4cb28a7935cd165e`
  (`d0e94083`), produced identically by applying `patches/v2.6.7.patch` alone
  and by applying `0001`–`0005` in order to a pristine v2.6.7 checkout.

| Artifact | Size |
|---|---:|
| `patches/0001-remove-parentid-sidebar-gate.patch` | 1,771 B |
| `patches/0002-session-waiting-status-tick-fix.patch` | 47,326 B |
| `patches/0003-child-composer-steer.patch` | 18,432 B |
| `patches/0004-cancel-background-interrupt.patch` | 186,793 B |
| `patches/0005-abort-does-not-resume.patch` | 39,723 B |
| `patches/v2.6.7.patch` (combined) | 283,760 B |

---

## Behavioral summary

### Upstream v2.6.7 architecture notes

Several patch hunks from the previous patch set no longer apply because
upstream changed or removed the code they touched:

- **`packages/app` was removed in upstream v2.6.0** (Desktop moved to Rune /
  `packages/desktop`). There are no `packages/app` files in this patch set, and
  the old app model/status/revert hunks are gone.
- **Subagents always run in the background** since upstream v2.3.0. The old
  `tool/plugin/subagent.ts` blocking-teardown hunk from the previous patch set
  no longer exists and is dropped; cancellation now runs through the `Job` /
  `SubagentReport` paths (`cancelIdle`, `settleHeldReport`, quiet/teardown
  `onSettled`).
- **New `Job` / `SubagentReport` / `SessionBackground` / `SessionStopTree`
  architecture.** `SubagentCompletion.finalText` from the previous architecture
  no longer exists; a child with outstanding durable work is parked via
  `SubagentReport.parkWaiting`, which keeps its held report and subagent `Job`
  alive until its background work settles. `SessionBackground.blocking` defines
  the outstanding-work set (including pending promotable inbox items and
  draining descendants; persistent shells are skipped).
- **The `waiting` status is unused upstream on v2.6.7**: the base
  `SessionStatus` union is `idle | retry | busy`, and the base
  `session.interrupt` protocol only has `{ sessionID }` plus the optional
  `resume` query. Patch `0002` adds `waiting`; patch `0004` adds
  `cancelBackground`.
- **The TUI child `Prompt` gate is still present upstream**: the stock session
  route force-opens the subagent composer for a `parentID` session and renders
  `{null}` instead of `<Prompt>`, and the sidebar route still hides the sidebar
  for `parentID` sessions. Patches `0001` and `0003` change that.
- **The inactivity reaper hunk remains unported.** Upstream's
  `location-activity.ts` (the PR #57416 redesign) retains locations that have
  active executions or running background jobs and no longer interrupts
  sessions, so there is no reaper interrupt hunk to port.

### 0001 — remove the `parentID` sidebar gate

`packages/tui/src/component/session-frame.tsx` no longer hides the sidebar for a
session with a `parentID`, so child/subagent sessions render in the sidebar tree.
The patch also drops the `useData` import/`data` binding that became unused when
the gate was removed.

### 0002 — `waiting` status and the completion-tick fix

While durable background work is outstanding, the core withholds
`Execution.Succeeded` and publishes `session.status` `{ type: "waiting" }`.

- **Schema and status types.** `packages/schema/src/session-status-event.ts`
  adds `{ type: "waiting" }` to the `SessionStatus` union; the protocol
  `openapi.json`, generated client promise types, plugin TUI context types, and
  generated `cli-rs` api-types/plugin typings gain `waiting`. The client solid
  data store adds `DataSessionStatus = "idle" | "running" | "waiting"` and maps a
  `session.status` event with `status.type === "waiting"` to `"waiting"`.
- **Waiting publication (`core/src/session/execution.ts`).** A process-local
  `waiting` set tracks sessions parked in `waiting`. On a succeeded outcome,
  `hasOutstandingBackground(sessionID)` checks
  `SessionBackground.blocking(sessionID, { jobs, store, active: coordinator.draining })`;
  when non-empty, the session parks (`subagentReport.parkWaiting(sessionID)`),
  is added to `waiting`, and `SessionStatusEvent.Status` with `{ type: "waiting" }`
  is published instead of a terminal. The execution claim is kept on purpose —
  the turn is still in flight, not abandoned. A fresh `started` execution and
  every terminal clear the session from `waiting`.
- **Parked child reports (`core/src/session/execution/subagent-report.ts`).**
  `parkWaiting` marks a child with outstanding work as parked, preserves its
  `startedSeq`/held record cursor, and holds its live subagent `Job` (or starts
  a held background `Job` when `subagent_join` is enabled). Held-report rechecks
  skip parked children; `prepare`, `clear`, and `cancelIdle` clear the parked
  mark.
- **TUI.** The prompt footer shows `waiting for background work…` while the
  status is `waiting` (instead of the running spinner/interrupt hint). Session
  tabs treat any non-idle status (`data.session.status(id) !== "idle"`) as busy;
  a subagent tool part stays "running" while its child session is `waiting`.
- The old `packages/app` model mapping is gone with `packages/app`.

### 0003 — inline steer composer for child sessions

Viewing a child/subagent session renders the normal host `Prompt` instead of
force-opening the subagent picker and rendering `null`.

- In `packages/tui/src/routes/session/index.tsx`, `composerVisible` is
  `promptedPermissions().length === 0 && composer.open` (no child force-open),
  the `Prompt` receives `placeholders={session()?.parentID ? { normal: ["Steer this subagent…"] } : undefined}`,
  and `session.child.first` toggles the composer on a child instead of always
  closing it. Text submits to the viewed child with the host prompt's default
  delivery `"steer"`.
- In `packages/tui/src/context/local.tsx`, a `viewedChildAgent` memo resolves the
  child session's own agent (`session.agent`, often a `mode: "subagent"` agent
  absent from the primary list). `list()` returns only that agent while viewing
  a child, `current()` returns it, `set()` validates against `list()`, and
  `cycle()` cycles that list, so submitting a steer does not switch the child's
  agent.
- In `packages/tui/src/component/prompt/index.tsx`, a `subagentComposer` memo
  (based on the session's `parentID`) drives a distinct **blue palette**
  (`#3b82f6` blended over theme tokens: background alpha 0.4, border 0.9,
  placeholder 0.6) for the composer background, borders, and placeholder. Main
  sessions keep the normal palette.
- In `packages/tui/src/app.tsx`, dialog agent selection only calls
  `local.agent.set(agent.id)` when `agent.mode !== "subagent"` (two handlers),
  so selecting/restoring a subagent-mode agent does not replace the primary
  selection.
- The subagent picker remains available via `session.child.first` (“Toggle
  subagent picker”, default `down`). Main-session behavior is unchanged.

### 0004 — `cancelBackground` / foreground-only interrupt

`session.interrupt` gains `cancelBackground` (protocol query, server handler,
generated clients, core API), **default `false`**.

- **Protocol/API.** `packages/protocol/src/groups/session.ts` adds optional
  `cancelBackground` `BooleanFromString` query (and updates the operation
  summary/description); `protocol/openapi.json`, generated effect/promise client
  files, `cli-rs` api-types client/types, plugin `operations.json`,
  `client-samples.json`, `compat.js`, `opencode-plugin.d.ts`, and the API skill
  doc `packages/core/src/plugin/skill/opencode/api/session/interrupt.md` are
  updated. `packages/server/src/handlers/session.ts` forwards
  `cancelBackground: ctx.query.cancelBackground` to `session.interrupt`.
- **Core session surface (`core/src/session.ts`,
  `core/src/session/session.ts`).** `Session.Interface.interrupt` accepts
  `cancelBackground`, and `Session.Interface` exposes `settleWaitingIfIdle`.
  `Session.remove` explicitly passes `{ cancelBackground: true }`:
  `yield* execution.interrupt(sessionID, { cancelBackground: true })`, so
  removing a session tears down its durable background work. There is no
  `packages/app` revert path in v2.6.7; TUI callers are updated in `0005`.
- **Execution (`core/src/session/execution.ts`).**
  - `settleWaitingIfIdle(sessionID)` is the parked-owner settle primitive. It
    returns false unless the session is parked, not active, not already
    settling (`settlingWaiting` guard), and has no outstanding background work;
    otherwise it deletes the session from `waiting`, prepares the interrupted
    settlement (`reason: "user"`), and publishes exactly one interrupted
    terminal with its claim release, **without starting a turn**.
  - `cancelBackgroundWork(sessionID)` walks the session subtree
    (`store.list({ parentID })`), filters `jobs.unacknowledgedBackground` whose
    owner (`recovery.kind === "subagent" ? parentSessionID : sessionID`) is in
    the subtree, cancels running jobs, interrupts active descendant executions
    (not the root session), acknowledges the collected markers, settles waiting
    descendants, and returns the number of owned markers.
  - `interrupt(sessionID, { cancelBackground })`: default `cancelBackground` is
    false, so a plain interrupt only interrupts the live foreground execution;
    a parked `waiting` session is a no-op. With `cancelBackground: true`, it
    calls `cancelBackgroundWork(sessionID)` and, when nothing was actively
    interrupted and the session is not active, calls `settleWaitingIfIdle`.
    `handled` is true when an execution was interrupted or the session was
    settled (or background work was cancelled); the return value is `handled`.
  - `jobs.onSettled` now rechecks subagent reports and sweeps the `waiting` set
    through `settleWaitingIfIdle` (covers quiet/teardown cancellations that
    remove markers without a notice). The `noopLayer` exposes
    `settleWaitingIfIdle: () => Effect.succeed(false)`.
  - `SubagentReport.Deps` carries the `settleWaitingIfIdle` dependency
    declaration here so core compiles; the cancelled-notice callers live in
    `0005`.
- **TUI revert/undo callers** are updated in `0005` (see below).
- The old `location-activity.ts` reaper hunk is **obsolete and not ported**:
  upstream's reaper retains locations with active executions or running
  background jobs.

### 0005 — non-reviving cancellation and parked-owner settlement

This patch wires the cancelled-notice paths to the non-reviving behavior and
the settle primitive added by `0004`.

- **Cancelled notices do not revive.**
  - `SubagentCompletion.deliver` adds `resume: false` to the synthetic notice
    when `input.status === "cancelled"`; after acknowledging the marker it calls
    `sessions.settleWaitingIfIdle(recovery.parentSessionID)` when cancelled.
  - Shell `notifyWhenDone` (`core/src/tool/plugin/shell.ts`) sets
    `resume: false` for worker or cancelled jobs, settles on the
    stopping/closed branch and after acknowledging a cancelled notification,
    and includes `settleWaitingIfIdle` in its `sessions` dependency. The
    `reattach` type is widened likewise.
  - `restart.ts` gives recovery `notices`/`quiet` the
    `settleWaitingIfIdle` dependency and settles `recovery.sessionID` when a
    recovered notice has `status === "cancelled"`; a cancelled recovery notice
    no longer wakes its owner.
  - `SubagentReport.deliverReport` computes `cancelled`; cancelled reports are
    admitted with `wake: notice.resume !== false && !cancelled`, and its
    `acknowledge` helper completes the marker then calls `settleWaitingIfIdle`
    for cancelled reports (including the missing/deleted-parent and
    stopping/inactive-ancestor paths). Cancelled reports skip the parent poke.
    `settleHeldReport`'s suppressed-cancelled path also settles the parent, and
    `cancelIdle` settles the child on both `report: false` and
    `outcome: "cancelled"` paths.
- **TUI undo/revert callers.**
  - `packages/tui/src/component/prompt/index.tsx`: the prompt take-back
    interrupt uses `client.api.session.interrupt({ sessionID, resume: true, cancelBackground: takeBack })`,
    where `takeBack` is true when the prompt is empty and no prompts are
    pending.
  - `packages/tui/src/routes/session/index.tsx`: the `session.undo` command uses
    `client.api.session.interrupt({ sessionID, cancelBackground: true })` before
    staging the revert.
- Real `succeeded`/`failed`/`error` completions still resume/poke the owner;
  only cancellation is admitted without reviving.

---

## Patch layout

File counts are **entries per patch** (`^diff --git`), not distinct repository
files; later patches overlap earlier ones.

| Patch | Focus | Files | Diff | Bytes |
|---|---|---:|---:|---:|
| `0001` | Sidebar `parentID` gate | 1 | +0 / −3 | 1,771 |
| `0002` | `waiting` status / tick fix | 20 | +391 / −96 | 47,326 |
| `0003` | Child inline steer composer | 6 | +238 / −17 | 18,432 |
| `0004` | `cancelBackground` / foreground-only interrupt | 33 | +613 / −53 | 186,793 |
| `0005` | Non-reviving cancellation + parked-owner settlement | 12 | +316 / −58 | 39,723 |
| **Sum of entries** | | **72** | **+1558 / −227** | 294,045 |
| **Combined / distinct** | | **54** | **+1555 / −224** | 283,760 |

`72 − 54 = 18` extra entries. Five files appear in three patches:
`tui/src/component/prompt/index.tsx`, `tui/src/routes/session/index.tsx`,
`core/src/session/execution/subagent-report.ts`,
`core/test/session-execution.test.ts`, and `core/test/subagent-report.test.ts`.
Eight files appear in two patches: `client/src/promise/generated/types.ts`,
`cli-rs/crates/plugin/src/script/opencode-plugin.d.ts`,
`cli-rs/crates/api-types/src/types.rs`, `core/src/session/execution.ts`,
`core/test/tool-shell.test.ts`, `core/test/subagent-idle-e2e.test.ts`,
`protocol/test/session-interrupt.test.ts`, and `protocol/openapi.json`.
The sum of per-patch line counts differs slightly from the combined diff
because overlapping hunks/files are combined into one diff.

### Files by patch

All paths below are under `packages/`.

- **0001 (1):** `tui/src/component/session-frame.tsx`
- **0002 (20):** `cli-rs/crates/api-types/src/types.rs`,
  `cli-rs/crates/plugin/src/script/opencode-plugin.d.ts`,
  `client/src/promise/generated/types.ts`, `client/src/solid/data.ts`,
  `client/test/solid-data.test.ts`, `core/src/session/execution.ts`,
  `core/src/session/execution/subagent-report.ts`,
  `core/test/session-execution.test.ts`,
  `core/test/subagent-idle-e2e.test.ts`,
  `core/test/subagent-join-restart.test.ts`,
  `core/test/subagent-report.test.ts`, `plugin/src/tui/context.ts`,
  `protocol/openapi.json`, `protocol/test/session-interrupt.test.ts`,
  `schema/src/session-status-event.ts`, `tui/src/component/prompt/index.tsx`,
  `tui/src/context/session-tabs.tsx`, `tui/src/routes/session/index.tsx`,
  `tui/test/context/session-tabs.test.tsx`,
  `tui/test/session-waiting-status.test.tsx`
- **0003 (6):** `tui/src/app.tsx`, `tui/src/component/prompt/index.tsx`,
  `tui/src/context/local.tsx`, `tui/src/routes/session/index.tsx`,
  `tui/test/child-composer-steer.test.tsx` (new),
  `tui/test/session-subagent-navigation.test.tsx`
- **0004 (33):** `cli-rs/crates/api-types/src/client.rs`,
  `cli-rs/crates/api-types/src/types.rs`,
  `cli-rs/crates/plugin/src/client-samples.json`,
  `cli-rs/crates/plugin/src/operations.json`,
  `cli-rs/crates/plugin/src/pipe/compat.js`,
  `cli-rs/crates/plugin/src/script/opencode-plugin.d.ts`,
  `client/src/effect/api/api.ts`, `client/src/effect/generated/client.ts`,
  `client/src/promise/generated/client.ts`,
  `client/src/promise/generated/types.ts`,
  `core/src/plugin/skill/opencode/api/session/interrupt.md`,
  `core/src/session.ts`, `core/src/session/execution.ts`,
  `core/src/session/execution/subagent-report.ts`,
  `core/src/session/session.ts`, `core/test/automation.test.ts`,
  `core/test/instructions/cache/harness.ts`,
  `core/test/session-execution.test.ts`, `core/test/session-owned.test.ts`,
  `core/test/session-prompt.test.ts`, `core/test/session-remove.test.ts`,
  `core/test/session-runner-recorded.test.ts`,
  `core/test/session-runner.test.ts`, `core/test/session-shell.test.ts`,
  `core/test/subagent-report.test.ts`, `core/test/tool-shell.test.ts`,
  `core/test/tool-subagent.test.ts`, `protocol/openapi.json`,
  `protocol/src/groups/session.ts`,
  `protocol/test/session-interrupt.test.ts`,
  `server/src/handlers/session.ts`, `server/test/session-diff.test.ts`,
  `server/test/session-interrupt.test.ts` (new)
- **0005 (12):** `core/src/session/execution/restart.ts`,
  `core/src/session/execution/subagent-report.ts`,
  `core/src/session/subagent-completion.ts`,
  `core/src/tool/plugin/shell.ts`, `core/test/session-execution.test.ts`,
  `core/test/subagent-completion.test.ts`,
  `core/test/subagent-idle-e2e.test.ts`,
  `core/test/subagent-lifetime.test.ts`,
  `core/test/subagent-report.test.ts`, `core/test/tool-shell.test.ts`,
  `tui/src/component/prompt/index.tsx`, `tui/src/routes/session/index.tsx`

### Key code changes

**Waiting publication (`0002`, `core/src/session/execution.ts`)**

```ts
const hasOutstandingBackground = (sessionID: SessionSchema.ID) =>
  SessionBackground.blocking(sessionID, {
    jobs,
    store,
    active: Effect.suspend<ReadonlySet<SessionSchema.ID>, never, never>(() =>
      holder.coordinator ? holder.coordinator.draining : Effect.succeed(new Set()),
    ),
  }).pipe(Effect.map((items) => items.length > 0))
```

```ts
if (outcome.type === "succeeded" && (yield* hasOutstandingBackground(sessionID))) {
  yield* subagentReport.parkWaiting(sessionID)
  waiting.add(sessionID)
  yield* bus.publish(SessionStatusEvent.Status, { sessionID, status: { type: "waiting" } })
  return
}
```

`waiting.delete(sessionID)` runs on a fresh `started` execution, on shutdown
interruption, and on every non-waiting terminal.

**Settle primitive (`0004`, `core/src/session/execution.ts`)**

```ts
const settleWaitingIfIdle = (sessionID: SessionSchema.ID): Effect.Effect<boolean> => {
  if (!waiting.has(sessionID) || settlingWaiting.has(sessionID)) return Effect.succeed(false)
  settlingWaiting.add(sessionID)
  return Effect.gen(function* () {
    if (yield* coordinator.isActive(sessionID)) return false
    if (yield* hasOutstandingBackground(sessionID)) return false
    // A fresh execution may have started while the checks yielded; its own terminal owns it.
    if (!waiting.has(sessionID) || (yield* coordinator.isActive(sessionID))) return false
    waiting.delete(sessionID)
    const outcome = { type: "interrupted" as const, reason: "user" as const }
    const settlement = yield* subagentReport.prepare(sessionID, outcome)
    yield* publishOutcome(sessionID, outcome, settlement)
    return true
  }).pipe(Effect.ensuring(Effect.sync(() => void settlingWaiting.delete(sessionID))))
}
```

`waiting.add(sessionID)` runs in the waiting branch; `waiting.delete` runs in
the settle primitive, on a fresh `started` execution, and on every terminal.
`settlingWaiting` serializes concurrent settles in the process.

**Parked interrupt branch (`0004`, `core/src/session/execution.ts`)**

```ts
let handled = interrupted
if (options?.cancelBackground) {
  const cancelled = yield* cancelBackgroundWork(sessionID)
  if (!interrupted) {
    // Only a Session with no active execution can be parked in `waiting`; a settlement
    // in progress publishes its own terminal.
    const active = yield* coordinator.isActive(sessionID)
    if (!active) {
      const settled = yield* settleWaitingIfIdle(sessionID)
      if (settled || cancelled > 0) handled = true
    }
  }
}
if (resumable) yield* coordinator.poke(sessionID)
return handled
```

A plain `interrupt(sessionID)` (no `cancelBackground`) never enters this branch
and remains a no-op for a parked session.

**`Session.remove` (`0004`, `core/src/session.ts`)**

```ts
// Removing a Session tears down its durable background work with it: an interrupt
// must not leave orphaned background jobs behind.
yield* execution.interrupt(sessionID, { cancelBackground: true })
```

**Non-reviving notice plus settle (`0005`, `core/src/session/subagent-completion.ts`)**

```ts
yield* sessions.synthetic({
  ...(input.notificationID ? { id: input.notificationID } : {}),
  sessionID: recovery.parentSessionID,
  ...(input.status === "cancelled" ? { resume: false } : {}),
  ...
})
if (input.notificationID) yield* jobs.completeBackground(input.notificationID)
if (input.status === "cancelled") yield* sessions.settleWaitingIfIdle(recovery.parentSessionID)
```

Shell `notifyWhenDone` mirrors this (`resume: false` for `input.worker || cancelled`,
then `if (cancelled) yield* sessions.settleWaitingIfIdle(input.sessionID)` after
acknowledging). `SubagentReport.deliverReport` admits cancelled reports with
`wake: notice.resume !== false && !cancelled`, uses an `acknowledge` helper that
settles cancelled parents after the marker clears, and skips the parent poke for
cancelled reports. `restart.ts` settles a cancelled recovered notice's owner.
TUI prompt take-back passes `cancelBackground: takeBack`; TUI `session.undo`
passes `cancelBackground: true`.

### Tests

- **0002:**
  - `protocol/test/session-interrupt.test.ts` (new): “the session status schema
    accepts waiting”.
  - `client/test/solid-data.test.ts`: “projects a waiting session status until
    execution settles”.
  - `core/test/session-execution.test.ts`: waiting while a background job is
    outstanding, resuming on a notice, and terminating cleanly with the claim
    held until the terminal.
  - `core/test/subagent-report.test.ts`: reports once background work clears,
    with only that turn's final answer; `subagent-idle-e2e.test.ts` and
    `subagent-join-restart.test.ts` updated for the parked/held-report shape.
  - `tui/test/context/session-tabs.test.tsx`: waiting session is busy until the
    execution settles.
  - `tui/test/session-waiting-status.test.tsx` (new): prompt footer shows
    “waiting for background work” instead of the running indicator.
- **0003:**
  - `tui/test/child-composer-steer.test.tsx` (new): child renders the inline
    steer composer, shows the child's own agent (not the main agent), uses a
    blue palette, and submits typed text to the child as a steer without
    switching its agent; a parent session keeps the default composer and
    submits to itself; dispatching `session.child.first` opens the subagent
    picker on a child.
  - `tui/test/session-subagent-navigation.test.tsx`: updated to expect the
    “Steer this subagent” composer placeholder on a child.
- **0004:**
  - `core/test/session-execution.test.ts`: settles a waiting Session with no
    pending markers on a background-cancelling interrupt; cancels outstanding
    background work and settles when interrupting a waiting Session; interrupts
    a running turn but leaves background work by default; cancels background
    work and stops active subagent children with `cancelBackground`; leaves a
    waiting Session and its background work untouched by default.
  - `core/test/session-remove.test.ts`: removing a session forwards
    `{ cancelBackground: true }`.
  - `protocol/test/session-interrupt.test.ts`: `session.interrupt` exposes the
    optional `cancelBackground` query default.
  - `server/test/session-interrupt.test.ts` (new): `session.interrupt` accepts
    `resume`/`cancelBackground` query flags over HTTP and returns `200` with
    `{ interrupted: false }` for an idle session.
  - `core/test/subagent-report.test.ts`, `tool-shell.test.ts`,
    `tool-subagent.test.ts`, `session-shell.test.ts`, `session-owned.test.ts`,
    `session-prompt.test.ts`, `session-runner.test.ts`,
    `session-runner-recorded.test.ts`, `automation.test.ts`,
    `instructions/cache/harness.ts`, and `server/test/session-diff.test.ts`
    updated for the new `settleWaitingIfIdle` interface/fakes where needed.
- **0005:**
  - `core/test/session-execution.test.ts`: cancelled subagent notice is
    delivered without waking the parent while a completed notice still wakes;
    a waiting parent settles when a cancelled child clears its last marker; a
    user-cancelled background child's notice is admitted without reviving the
    parent.
  - `core/test/subagent-completion.test.ts`: updated to assert that
    `cancelled` is the only status admitted with `resume: false` and that it
    calls `settleWaitingIfIdle` on the parent; test fakes updated.
  - `core/test/subagent-report.test.ts`: parks waiting while non-persistent
    owned work runs, then settles cancelled when quiet-cancelled (plus updated
    held-report expectations).
  - `core/test/tool-shell.test.ts`: cancelled shell notice does not wake the
    owner and settles; completed shells still wake.
  - `core/test/subagent-idle-e2e.test.ts` and `subagent-lifetime.test.ts`
    updated for cancelled notices not reviving and quiet-cancel settlement.

---

## How to apply

Use plain `git apply` (no `--3way`) on a clean v2.6.7 checkout at
`e78283a2217c8c7501c5b45a4687ab1781f8e8c2`.

### Combined (recommended)

```bash
git clone https://github.com/anomalyco/opencode opencode-verify
cd opencode-verify
git checkout e78283a2217c8c7501c5b45a4687ab1781f8e8c2   # tag v2.6.7
git apply /path/to/patches/v2.6.7.patch
```

The combined diff changes 54 files with +1555 / −224 and produces the patched
tree `d0e940834d48ceb4046eea5a4cb28a7935cd165e`. Both this combined patch and
the ordered `0001`–`0005` set apply cleanly with exit 0 and write that same
tree; see [Verification](#verification).

### Numbered patches, in order

```bash
git checkout e78283a2217c8c7501c5b45a4687ab1781f8e8c2   # tag v2.6.7
git apply /path/to/patches/0001-remove-parentid-sidebar-gate.patch
git apply /path/to/patches/0002-session-waiting-status-tick-fix.patch
git apply /path/to/patches/0003-child-composer-steer.patch
git apply /path/to/patches/0004-cancel-background-interrupt.patch
git apply /path/to/patches/0005-abort-does-not-resume.patch
```

Ordering dependencies:

- `0001` is TUI-only and independent of the other patches.
- `0002` introduces the waiting status, `hasOutstandingBackground`,
  `parkWaiting`, and the `waiting` set; it must precede `0004` and `0005`.
- `0003` is TUI-only functionally, but its prompt/routes hunks are generated
  against the post-`0002` tree, and `0005`'s TUI hunks are generated against
  the post-`0003` tree; apply `0002` → `0003` → `0005` in order.
- `0004` depends on `0002` and provides `cancelBackground` plus
  `settleWaitingIfIdle`; `0005` depends on `0004` (including the generated
  client options and settle API) and `0002`/`0003`.

---

## Verification

**Apply/tree.** Independent verification on two fresh clones at
`e78283a2217c8c7501c5b45a4687ab1781f8e8c2`: `git apply patches/v2.6.7.patch`
exited 0; `0001`–`0005` applied in order each exited 0 (plain `git apply`, no
`--3way`). `git add -A && git write-tree` produced
`d0e940834d48ceb4046eea5a4cb28a7935cd165e` in both clones — identical to the
merged integration tree (`4eb5092af73293cef6c5474dc86c4dddabf7582f`): 54 files
changed (50 modified, 4 added) with +1555 / −224, and no extra or missing files
against the integration tree.

**Build** (bun 1.4.4, the version pinned by the root `packageManager`; building
from source requires bun 1.4.4):

```powershell
cd packages/cli
$env:OPENCODE_VERSION="2.6.7-patched"; $env:OPENCODE_CHANNEL="prod"
bun --bun ./script/build.ts --target=opencode-windows-x64 --skip-install
```

```bash
cd packages/cli
export OPENCODE_VERSION="2.6.7-patched" OPENCODE_CHANNEL="prod"
bun --bun ./script/build.ts --target=opencode-linux-x64
# => packages/cli/dist/cli-linux-x64/bin/opencode
bun --bun ./script/build.ts --target=opencode-linux-arm64
# => packages/cli/dist/cli-linux-arm64/bin/opencode
```

| Artifact | Size | SHA-256 |
|---|---:|---|
| `opencode.exe` | 252,923,904 B | `7653AE7009E9009A1F212924B1A5DAE3F19115180AC19BC7FF8DA735E07AAE81` |
| `opencode-patched-windows-x64.zip` | 110,805,852 B | `699E1C71A858D436EA23C3AAA08949A7B4959C4AE384AB82829EBC0F958DECDB` |
| `opencode-linux-x64` | 250,861,744 B | `09E63A6E2150300F14127B59BBA9E5D13AB8A53CCBB1596993DD070727D2F523` |
| `opencode-patched-linux-x64.tar.gz` | 110,731,696 B | `FE81E8674870CB95EA1DE08FBC1B0E68CF6F1EC2973D1B3D4AA6CD51B962143B` |
| `opencode-linux-arm64` | 244,370,424 B | `8FEFC00E085FEBBC0A77912784603F948EB3D3DE69FA95CFEB9B003D2FFE22A1` |
| `opencode-patched-linux-arm64.tar.gz` | 109,701,675 B | `C85BAC405569A491F54115006CAD7D5CF9711311516A9F3F1559C6BE002EDADB` |

The Windows zip contains exactly one root entry, `opencode.exe` (252,923,904 B).
Each Linux tarball contains exactly one entry, `opencode` (mode 755 preserved by
GNU tar): 250,861,744 B on x64 and 244,370,424 B on arm64.

**Smoke tests (Windows).** `opencode.exe --version` prints
`opencode v2.6.7-patched` and exits 0; `opencode.exe --help` exits 0.

**Linux x64 runtime (Ubuntu 24.04 under WSL).** Extracted the x64 tarball and
ran both its `opencode` member (mode 755, SHA-256 matching the raw
`opencode-linux-x64`) and the raw binary under WSL2 Ubuntu 24.04 LTS (x86_64,
kernel 6.18): `./opencode --version` printed `opencode v2.6.7-patched` with exit
0 for both, and `./opencode --help` exited 0. `opencode serve` / `api/info`
runtime endpoints were **not** exercised for this release; only `--version` and
`--help` were run.

**Linux arm64.** Cross-compiled on x86_64 and statically verified only; no arm64
runtime execution was performed on this host. The arm64 tarball contains the
single `opencode` entry with mode 755; the binary has ELF `e_machine` `0xB7` and
the embedded version/patch markers.

**Focused tests and typechecks (Windows, bun 1.4.4).** Run against the merged
integration checkout (`4eb5092af73293cef6c5474dc86c4dddabf7582f`):

| Suite | Test files | Result |
|---|---|---:|
| `packages/core` | 17 focused files (`session-execution`, `session-remove`, `session-owned`, `session-prompt`, `session-runner`, `session-runner-recorded`, `session-shell`, `subagent-lifetime`, `subagent-completion`, `subagent-report`, `tool-shell`, `tool-subagent`, `job`, `session-wait`, `subagent-idle-e2e`, `subagent-join-restart`, `automation`) | **752 pass / 25 skip / 0 fail** (777 tests, 3,824 expect calls; skips are environment-gated) |
| `packages/tui` | 4 (`child-composer-steer`, `session-waiting-status`, `session-tabs`, `session-subagent-navigation`) | **41 pass / 0 fail** |
| `packages/client` | `solid-data` | **92 pass / 0 fail** |
| `packages/protocol` | `session-interrupt` | **2 pass / 0 fail** |
| `packages/server` | `session-interrupt`, `session-diff` | **2 pass / 0 fail** |

Scoped typechecks passed with no errors: core (2,267 files across 2 projects),
TUI (2,175 files across 2 projects), client (192 files), server (1,782 files
across 2 projects), protocol (170 files), schema (143 files), and plugin (326
files). Only these focused suites and scoped typechecks were run; the full
suites were not exercised for this release.

---

## Known limitations

- **`waiting` is ephemeral.** It is a live projection derived from
  `session.status`, not durable session state; a reconnecting client may briefly
  show idle until the next execution event.
- **The parked-session sets are process-local.** `waiting` and `settlingWaiting`
  live in `SessionExecution.layer` memory. `settleWaitingIfIdle` fixes the
  in-process stuck-`waiting` case; restart recovery relies on durable background
  markers, the execution claim, and the `SubagentReport` outbox, not the
  in-memory set.
- **Held subagent reports have no timeout.** `SubagentReport.parkWaiting` holds
  the child's subagent `Job` (`awaitHeld`) until its background work settles,
  its report is acknowledged, or cancellation settles/releases it; a marker that
  never clears keeps the child's report/Job held by design. (`SubagentCompletion.finalText`
  from the previous architecture no longer exists in v2.6.7; this is the equivalent behavior.)
- **A completed notice whose wake is suppressed by a staged revert** clears its
  marker without calling `settleWaitingIfIdle` (only cancelled paths settle),
  and the parent's poke is suppressed while `parent.revert` is set, so a parked
  owner can show `waiting` until the next prompt, undo-clear, or restart. The
  patched TUI `/undo` path passes `cancelBackground: true` and prompt take-back
  passes `cancelBackground: takeBack`, so those reverts settle via the
  interrupt path instead.
- **Double-settle guard is in-memory.** `settlingWaiting` prevents an in-process
  concurrent `settleWaitingIfIdle` from publishing a second terminal and
  rechecks `waiting`/active state after yielding, but it is not a cross-process
  lock; cross-process/restart behavior still depends on the durable claim and
  recovery.
- **Scope: no Desktop app / `packages/app` changes.** Upstream v2.6.0 removed
  `packages/app`; this patch set targets CLI/TUI/core/server/protocol/client,
  so the old app-side model/status/revert hooks are intentionally absent.
- **Default interrupt is foreground-only.** Callers that need a full stop must
  pass `cancelBackground: true`; without it, a `waiting` session is a no-op and
  a foreground interrupt leaves durable background work running.

---

## Historical note

- The **`patched-v2.1.4`**, **`patched-v2.0.27`**, and **`patched-v2.0.23`**
  releases remain available for rollback; they were built on older upstream
  bases and are not patch-compatible with v2.6.7.
- Linux assets first shipped with `patched-v2.1.4`
  (`opencode-patched-linux-x64.tar.gz` and `opencode-patched-linux-arm64.tar.gz`);
  the earlier `patched-v2.0.x` releases were Windows-only.
- The old combined patch file from the previous release has been removed from
  the repository and is not linked here; the current canonical combined diff is
  [`patches/v2.6.7.patch`](./patches/v2.6.7.patch).
