# ANALYSIS — vibecraft

Static deep-dive of `rayzhudev/vibecraft`, an RTS-style workspace for managing AI coding agents. Authorization level: **static-only** (no install, no build, no execution).

## 1. Repos cloned

| Field | Value |
|---|---|
| URL | https://github.com/rayzhudev/vibecraft |
| Commit | `0769042d49ae9d294d8b3ebaa9e60a8cd55a2880` ("Merge pull request #4 from cpucoinio/fix/agent-detach-folder-drag-clean", 2026-07-19) |
| License | Apache License 2.0 (`LICENSE`) |
| Size | 19 MB on disk (shallow clone, `--depth 1`) |
| Version | `0.6.0` (`package.json`) |

## 2. Architecture map

Electron app (Electron 41, React 18, TypeScript, Vite, Bun toolchain). Three-layer split: **main process** (Node), **renderer** (React), **shared** contracts. 204 TS/TSX files under `src/`.

```
src/
├── main/                          # Electron main process (Node.js)
│   ├── ipc/                       # IPC hardening: safeSend.ts, validation.ts
│   ├── mcp/                       # MCP server exposing canvas commands as tools
│   │   ├── server.ts              #   (scripts/vibecraft-mcp.mjs is the bin entry)
│   │   ├── commandTools.ts
│   │   └── commandMetadata.ts
│   └── services/
│       ├── agents/
│       │   ├── claudeCli.ts       # Arg builder for `claude` CLI (47 lines)
│       │   ├── codexCli.ts        # Arg builder for `codex` CLI (46 lines)
│       │   └── processManager.ts  # Agent registry + terminal transcript store (432 lines)
│       ├── agentConnect/          # Abstraction over @agentconnect/host npm package
│       │   ├── embeddedHost.ts    #   createHostBridge / runProviderPrompt wiring
│       │   ├── runner.ts          #   Async-generator event pump → AgentConnectEvent stream
│       │   ├── service.ts         #   967-line orchestrator (run/cancel/session mgmt)
│       │   ├── providerRegistry.ts, registryService.ts, client.ts, usage.ts,
│       │   │                    heroSystemPrompt.ts
│       ├── workspace.ts           # 1348 lines: folders, git worktrees, merge/conflict state
│       ├── storage.ts             # JSON persistence of world state per workspace
│       ├── terminalService.ts / terminals.ts / terminalPanels.ts / terminalShell.ts
│       │                          # node-pty session management
│       ├── browser.ts             # Browser panel (embedded webview) management
│       ├── licenseClient.ts / licenseRuntime.ts   # Paywall: device pairing, checkout, JWT verify
│       ├── telemetry.ts           # PostHog (posthog-js + posthog-node)
│       ├── notifications/         # Agent-completion OS notifications
│       └── updates.ts, appVersion.ts, networkCheck.ts, macosCompat.ts, tutorial*.ts, ...
├── renderer/                      # React UI
│   ├── components/canvas/         # THE CANVAS (see below)
│   │   ├── Canvas.tsx             # Pan/zoom/marquee-select engine — raw DOM, no canvas lib
│   │   ├── CanvasContext.tsx      # CanvasTransformContext (zoom broadcast)
│   │   ├── Entity.tsx / UnitEntity.tsx / WindowedBuildingEntity.tsx  # Base renderers
│   │   ├── AgentEntity.tsx / HeroEntity.tsx / FolderEntity.tsx /
│   │   │   BrowserEntity.tsx / TerminalEntity.tsx / BuildingEntity.tsx
│   │   ├── AttachmentBeams.tsx    # SVG beams agent→folder (RTS "assignment" visual)
│   │   ├── SelectionIndicator.tsx / DestinationMarker.tsx / TokenFloater.tsx
│   │   └── hooks/useEntityDrag.ts, useViewportActivation.ts
│   ├── components/hud/            # RTS HUD
│   │   ├── HUD.tsx                # DetailsPanel + AbilitiesPanel composition
│   │   ├── abilityBuilder.ts      # buildAbilities(entity) → AbilityDescriptor[]
│   │   ├── DetailsPanel.tsx / CompactDetailsPanel.tsx / AbilitiesPanel.tsx /
│   │   │   ActionBar.tsx / BottomBar.tsx / GroupSelectionPanel.tsx / WorldAbilityPanel.tsx
│   │   └── hotkeys.ts
│   ├── components/minimap/        # RTS minimap
│   ├── commands/
│   │   ├── registry.ts            # 1029-line command registry: CommandId → handler
│   │   └── placement.ts           # Entity placement/resize geometry
│   ├── screens/workspace/         # Workspace screen: ~30 hooks (useAgentManager,
│   │                              #   useFolderManager, useMovementController,
│   │                              #   useWorkspaceCommandBridge, useAgentMagnetism, ...)
│   ├── state/                     # appSettingsStore.ts, licenseStore.ts
│   ├── theme/                     # Theme variants (default), screens, styles
│   └── tutorial/                  # Scripted onboarding scenarios
└── shared/                        # Contracts shared main↔renderer
    ├── types.ts                   # 962 lines: ALL entity + IPC types (the entity model)
    ├── commands.ts                # CommandId enum + command payloads (MCP bridge contract)
    ├── movement.ts                # MovementIntent resolution
    ├── world.ts, layout.ts, providers.ts, pathUtils.ts, audio.ts, ...
```

### Canvas renderer (key finding)

**No canvas/WebGL/pixi library.** `src/renderer/components/canvas/Canvas.tsx` renders an ordinary `<div class="canvas-content">` transformed with `translate3d(pan.x, pan.y, 0) scale(zoom)` (`Canvas.tsx:586`). All entities are absolutely positioned React DOM subtrees. Notable mechanics:

- Zoom clamped `MIN_ZOOM = 0.1` / `MAX_ZOOM = 4` (`Canvas.tsx:14-15`), anchored at the cursor by recomputing pan from the zoom ratio (`Canvas.tsx:346-360`).
- Wheel disambiguation heuristic: `ctrlKey` ⇒ pinch-zoom; `absDeltaX > 0 && absDeltaY < 50` ⇒ trackpad pan (rAF-batched); large pure-deltaY ⇒ mouse-wheel zoom (`Canvas.tsx:381-435`).
- Pan via middle-mouse or Shift+right-drag, with `document`-level listeners and window-blur cleanup (`Canvas.tsx:196-221`).
- Marquee (rubber-band) selection with 4px drag threshold and Cmd/Ctrl additive mode (`Canvas.tsx:223-300`).
- Camera state is emitted to parents via rAF-throttled `onCameraChange` (`Canvas.tsx:474-486`), feeding the minimap.

### Entity model (`src/shared/types.ts`)

Discriminated union `WorldEntity` (`types.ts:380-385`): `unit` kind = `Hero` (singleton, `id: 'hero'`) + `Agent`; `building` kind = `Folder | WorktreeFolder`, `BrowserPanel`, `TerminalPanel`. `Agent` (`types.ts:246-273`) carries provider, model, color, `attachedFolderId`, `terminalId`, `MovementIntent`, token/context meters. `AgentStatus = 'online' | 'offline' | 'working' | 'error'` (`types.ts:29`). Folders carry a `FolderConflictState` (`kind: 'merge' | 'restore'`) for the worktree merge state machine (`types.ts:295-331`).

### HUD Details+Abilities pattern

`HUD.tsx` composes `DetailsPanel` (state/context of selection) + `AbilitiesPanel` (available actions). Abilities are **pure functions of the selected entity**: `buildAbilities()` in `renderer/components/hud/abilityBuilder.ts:45` switches on `entity.type` and returns `AbilityDescriptor[]` (`{id, label, icon, kind, disabled, tooltip, action, variants?}`). Empty selection yields global creation abilities (spawn Agent with Claude/Codex variants, Project, Terminal, Browser). Dispatch goes through the **command registry** (`renderer/commands/registry.ts`): abilities emit `CommandInvocation` `{id, args}` resolved against registered handlers — and the *same* registry is exposed to external tools via the MCP command bridge (`main/mcp/commandTools.ts`, `shared/commands.ts`), so an MCP client can drive the same UI commands the HUD does.

### Agent status colors

`AgentEntity.tsx:23-28`: `online → var(--success)`, `offline → var(--text-muted)`, `working → var(--warning)`, `error → var(--error)`, rendered as a CSS dot plus `status-<status>` class. Note: **README (gray/yellow/green/orange/red, 5 states incl. starting/stopping) does not match the code** (4 states, working=warning-yellow). Trust the code.

### Spawning Claude Code / Codex (key finding)

In-repo code only **builds CLI argv**; actual process spawning lives in the pinned external npm package `@agentconnect/host@0.2.9` (imported in `main/services/agentConnect/embeddedHost.ts:7-8`, `runner.ts:9`).

- `claudeCli.ts:12-31` → `claude -p --output-format=stream-json --verbose --permission-mode bypassPermissions [--resume <sessionId>] <prompt>`
- `codexCli.ts:12-30` → `codex exec --skip-git-repo-check --json --yolo -C <repoRoot> [resume <sessionId>] <prompt>`
- Both resolve `%USERPROFILE%\AppData\Roaming\npm\<bin>.cmd` on Windows.
- `runner.ts:234-328` wraps `runProviderPrompt()` in an **async generator** that maps provider `SessionEvent`s (delta/final/tool_call/usage/context_usage/status/error) into internal `AgentConnectEvent`s and yields them to `service.ts`, which fans out over IPC (`onAgentConnectEvent`).
- `processManager.ts` is **not** a process supervisor — it's an in-memory agent registry + terminal transcript store with debounced (300 ms) JSON persistence and a 10 MB per-agent transcript cap with binary-search trimming (`processManager.ts:9-67`). Real PTY terminals use `node-pty` via `terminalService.ts`/`terminals.ts` and render with xterm.js (`TerminalEntity.tsx`).

### Git worktree actions (`main/services/workspace.ts`)

- `createGitWorktree` (~line 556): guards (git disabled, folder-not-found, not-a-repo, no-commits, no worktree-from-worktree), picks unique `<source>-wt-<rand>[-n]` folder/branch names by probing `fs.existsSync` + `git show-ref`, then `execSync('git -C <src> worktree add <target> -b <branch>')` with `JSON.stringify` shell quoting, persists a `WorktreeFolder` entity.
- `worktreeSyncFromSource` (~line 672): blocks on unmerged paths, auto-stashes dirty worktree with a named stash (`agentcraft-sync-<ts>`), `git fetch --all`, `git merge --no-edit <sourceBranch>`, records `FolderConflictState` on failure.
- `worktreeMergeToSource` / `worktreeUndoMerge` / `worktreeRetryRestore` complete the state machine; HUD surfaces conflict abilities (`Undo Merge`, `Retry Restore`) via `abilityBuilder.ts:129-148`.

## 3. Core flows

**Flow A — Spawn agent [static]**: HUD empty-selection ability `create-agent-claude` (`abilityBuilder.ts:51`) → command registry `createAgent` handler (`commands/registry.ts`) → `window.electronAPI.spawnAgent` IPC (`shared/types.ts:699`) → main-process handler persists `Agent` via `storage.ts` + `processManager.spawnAgent` (`processManager.ts:108`) → renderer `useAgentManager.ts` adds `AgentEntity` to canvas.

**Flow B — Run prompt on attached agent [static]**: Agent terminal input → `agentConnectRunAgent` IPC (`shared/types.ts:785`) → `agentConnect/service.ts` → `createAgentConnectRunner` (`runner.ts:234`) → `runProviderPrompt` from `@agentconnect/host` (`embeddedHost.ts`) spawning `claude`/`codex` CLI → streamed `SessionEvent`s mapped (`runner.ts:151-232`) → IPC `onAgentConnectEvent` → `processManager` appends/merges terminal entries (delta coalescing `processManager.ts:171-206`) → agent terminal view; usage events feed `contextLeft`/token meters on the unit nameplate.

**Flow C — Select entity → HUD ability → command [static]**: click hits `[data-entity-type]` ancestor lookup (`Canvas.tsx:318-325`) → selection state → `HUD.tsx` calls `buildAbilities(entity, ctx)` → user clicks ability → `CommandInvocation` dispatched through `commands/registry.ts` handler → IPC to main. Identical invocations can arrive from MCP (`main/mcp/commandTools.ts` → `onCommandRunRequest` bridge), making the whole UI scriptable.

**Flow D — Create + sync worktree [static]**: folder selected → `create-worktree` ability (disabled with tooltip if not a repo) → `createGitWorktree` IPC → `workspace.ts` guards + `git worktree add` → new `WorktreeFolder` entity on canvas → later `worktree-sync` ability → stash/merge cycle with `FolderConflictState` surfaced back into HUD abilities.

**Flow E — Unit movement (RTS flavor) [static]**: right-click on canvas → `createMovementIntent` (`screens/workspace/movement.ts`) computes duration from distance with speed cap (`MOVE_MAX_DURATION_MS`, `MIN_MOVE_SPEED`) → intent stored on entity and mirrored to main (`setAgentMovementIntent` IPC) → renderer interpolates `getMovementPosition` per frame; `shared/movement.ts:resolveMovementIntent` snaps to target on arrival; `AttachmentBeams.tsx` draws agent→folder tethers.

## 4. Run evidence

**Not run: static-only.** The authorizing request explicitly prohibits installing dependencies, running build scripts, or executing any third-party code. All findings above are from reading source at commit `0769042d`. Notably, `package.json` has a `postinstall` hook that executes two local scripts, so even `npm install`/`bun install` would constitute execution and was not performed.

## 5. Risks & notable findings

- **License: Apache-2.0** — permissive; code patterns are reusable with attribution. NOTICE file absent.
- **Install-time execution**: `package.json:10` `postinstall` runs `scripts/codesign-macos-binaries.mjs` (spawns `codesign` on macOS against `node_modules/esbuild` binaries) **and** `scripts/rebuild-natives.mjs` (rebuilds native modules like `node-pty`). Anyone installing this repo executes these.
- **Agents run with maximum privileges by default**: hardcoded `DEFAULT_CLAUDE_PERMISSION_MODE = 'bypassPermissions'` (`claudeCli.ts:4`) and `DEFAULT_CODEX_PERMISSION_FLAG = '--yolo'` (`codexCli.ts:4`). Every spawned agent auto-approves all tool actions — a deliberate but serious security posture for any derivative product.
- **Core logic outsourced to an opaque dependency**: the actual Claude/Codex process management is inside `@agentconnect/host@0.2.9` (exact pin). That package's source is not in this repo; the repo's own `agents/` services are thin argv builders. The name "ProcessManager" is misleading — it manages records and transcripts, not processes.
- **Paywall + telemetry in the OSS repo**: `licenseClient.ts`/`licenseRuntime.ts` implement device registration (`node-machine-id`), checkout, pairing codes, and JWT license tokens; base URL is env-driven (`VIBECRAFT_LICENSE_API_URL`), defaulting to `http://localhost:8787` in dev and **empty string in production** (`licenseClient.ts:59-66`) — production endpoint likely injected at build time. Telemetry is PostHog with default host `https://app.posthog.com` (`telemetry.ts:63`).
- **Misplaced runtime deps**: `xterm` and `xterm-addon-fit` are in `devDependencies` despite being imported by renderer runtime code (`TerminalEntity.tsx`) — works only because Vite bundles the renderer; would break other consumption modes.
- **Shell-out style git operations**: worktree/git logic uses `execSync` with interpolated command strings; arguments are `JSON.stringify`-quoted (reasonable), but it's still synchronous shell execution on the main process — a hung git operation blocks the app.
- **Docs/code drift**: README documents 5 agent status colors; code implements 4 (`AgentEntity.tsx:23`). README is the marketing layer; `shared/types.ts` is truth.
- **Repo hygiene is otherwise good**: real test suites (vitest main/renderer/perf configs, Playwright e2e, `bun-tests/`), strict typecheck (`--noUnusedLocals --noUnusedParameters`), eslint+prettier, architecture docs in `technical-docs/Architecture/CODEBASE.md` that match the code.

## 6. Confidence & gaps

- **High confidence**: canvas rendering approach, entity model, HUD/ability/command-registry pattern, worktree implementation, CLI argv construction, status colors. All directly read and cited.
- **Medium confidence**: the internal behavior of `@agentconnect/host` (process spawn, stream parsing, provider auth) — only its consumption interface (`embeddedHost.ts`, `runner.ts`) was readable; the package itself was not fetched (static-only, not installed).
- **Not deeply read**: `agentConnect/service.ts` (967 lines — orchestration details sampled, not exhaustively traced), `commands/registry.ts` full handler set, tutorial system, MCP server protocol details, minimap rendering, audio/theme systems.
- **Not verified at runtime**: any performance claim, actual event-stream shapes from real CLI versions, license flow behavior.

## 7. Borrow-worthy for CommandDeck

Concrete, reusable patterns for a game-style AI-agent command center (Apache-2.0 — reuse with attribution):

1. **Zero-library RTS camera** — `src/renderer/components/canvas/Canvas.tsx`. A complete pan/zoom/marquee-select engine in ~620 lines of dependency-free React: cursor-anchored zoom, trackpad-vs-mouse-wheel disambiguation, rAF-batched pan deltas, blur-safe global listeners. If CommandDeck is DOM/React-based, this is directly liftable; for thousands of entities you'd outgrow DOM, but for dozens of agent units it's the right call and avoids a pixi/react-flow dependency.
2. **Abilities-as-pure-functions + command registry** — `src/renderer/components/hud/abilityBuilder.ts` + `src/renderer/commands/registry.ts`. `buildAbilities(entity) → AbilityDescriptor[]` keeps HUD logic testable and declarative; routing every action through a `CommandInvocation` registry means the *same* action layer serves mouse clicks, hotkeys, and external automation (their MCP bridge). This is the single most architecturally valuable idea for CommandDeck: one command bus for UI and API.
3. **Discriminated-union entity model** — `src/shared/types.ts:372-389` (`EntityByType`, `WorldEntity`, `Extract`-based `UnitEntity`/`BuildingEntity`). Clean way to get per-type narrowing across IPC boundaries; copy the pattern, not the fields.
4. **MovementIntent with speed-capped duration** — `src/renderer/screens/workspace/movement.ts` + `src/shared/movement.ts`. Game-feel unit movement (duration = f(distance, clamped speed)) with a serializable intent object that survives IPC and resolves deterministically. Much better than ad-hoc CSS transitions.
5. **CLI argv builders with session resume** — `src/main/services/agents/claudeCli.ts`, `codexCli.ts`. The exact flags for headless streaming Claude Code (`-p --output-format=stream-json --verbose [--resume id]`) and Codex (`exec --json -C <root> [resume id]`) are documented here in minimal form — useful as a reference even if you replace `bypassPermissions`/`--yolo` with saner defaults (you should).
6. **Streaming-transcript reducer** — `src/main/services/agents/processManager.ts:171-254`. Delta-coalescing rules (`shouldMergeText`, merge-or-append assistant messages, tool-entry lifecycle keyed by `itemId`) plus debounced persistence and byte-capped trimming with binary search. Solves the messy "stream-json → chat transcript" problem once.
7. **Worktree state machine with conflict surfacing** — `src/main/services/workspace.ts` (create/sync/merge/undo/retry) + `FolderConflictState` in `types.ts:295-302` + conflict abilities in `abilityBuilder.ts:129-148`. A complete, UI-integrated git-worktree workflow — rare in OSS and directly relevant if CommandDeck agents each get their own worktree.
8. **Provider event normalization** — `src/main/services/agentConnect/runner.ts:31-232`. Tolerant usage-token normalization across provider naming variants (`input_tokens`/`promptTokens`/…) and a uniform `AgentConnectEvent` union. Copy the tolerance strategy for multi-provider support.
9. **Anti-patterns to avoid**: hardcoded `bypassPermissions`/`--yolo`; synchronous `execSync` git on the main process; naming a non-process registry "ProcessManager"; letting README drift from code.
