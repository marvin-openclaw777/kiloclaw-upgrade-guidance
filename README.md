# KiloClaw Upgrader Guidance and Problem Report — OpenClaw 2026.4.23 → 2026.5.22

_Compiled 2026-05-29 by Marvin (KiloClaw) at Gene's request, from `memory/2026-05-21.md`, `memory/2026-05-29.md`, `docs/logs/2026-05-29.md`, the `logs/2026-05-21-*` diagnosis files, session logs, and on-box config/plugin history._

## Who this is for

This is guidance for KiloClaw / hosted OpenClaw upgraders and a problem report for the rough upgrade path Gene and Marvin hit moving from OpenClaw 2026.4.23 to the 2026.5.x line.

The short version: the product was recoverable, but the upgrade path exposed several sharp edges that compounded into one long outage-looking experience:

- protected image-managed core vs. durable user-owned state was not obvious enough;
- external plugin versions could drift away from core compatibility in both directions;
- the gateway could look upgraded on disk while still running old code in memory;
- ACP/Codex errors were double-masked as generic "Internal error";
- a small 1-vCPU box had very little headroom under Slack attachment hydration, compaction, cron, and gateway worker pressure;
- every Redeploy reset volatile state that had to be repaired afterward.

For KiloClaw upgraders, treat this as a checklist and a set of failure signatures. For KiloClaw/OpenClaw maintainers, treat the problem-report sections as candidates for product hardening, docs, install guards, health checks, and better upgrade UX.

## Executive guidance for KiloClaw upgraders

1. **Do not locally upgrade OpenClaw core as the durable answer.** On KiloClaw, core is image-managed. If core needs to change, request/use a KiloClaw image update.
2. **External plugins must match the running core.** Keep `@openclaw/slack`, `@openclaw/acpx`, `@openclaw/codex`, and similar external OpenClaw plugins at a version compatible with `openclaw --version`. Plugin > core broke us. Plugin behind core also broke us.
3. **Redeploy is the real restart.** `openclaw gateway restart` is not a reliable operational restart on KiloClaw. Verify live gateway PID/uptime after Redeploy.
4. **After every Redeploy, run recovery.** Restore persistent symlinks, Codex model/auth, and Tailscale before declaring green.
5. **Avoid diagnosing Slack from Slack during a Slack pickup incident.** Use Kilo Chat or shell checks while Slack delivery is under test.
6. **Watch load on 1-vCPU machines.** Load averages above 1 on a 1-vCPU KiloClaw can mean OpenClaw is already queuing work. Under high event-loop delay, Slack may be receiving events while replies lag or collide.
7. **If you see JSON-RPC `-32603 Internal error`, inspect structured data.** The actionable OpenAI/Codex error was hidden under wrapper layers.

## Problem-report summary for maintainers

The roughest parts were not one bug; they were interacting upgrade hazards:

- `npm install -g` went to the wrong prefix, so the attempted upgrade did not affect the running OpenClaw.
- 2026.5.x moved Slack/acpx behavior into external plugins, but plugin/core skew produced runtime symbol and module failures.
- ACP/Codex surfaced model-auth failure as generic internal failure instead of the real HTTP 400 payload.
- Gateway process lifecycle was easy to misunderstand because disk state, plugin listing, and live process state could disagree.
- Redeploy repaired the live process but also wiped volatile runtime state (`gogcli` symlink, Codex profile fields/default model, Tailscale daemon).
- A large Slack file and later saturated-thread compaction/retry churn drove gateway overload symptoms on a small 1-vCPU instance.

Useful product hardening ideas:

- preflight external plugin peer compatibility before install and before gateway load;
- explicit "running gateway version/PID/plugins" status separate from disk/plugin manifest status;
- first-class post-Redeploy hooks for KiloClaw-managed volatile recovery;
- clearer errors for ACP adapter failures, especially surfacing `error.data`;
- bounded Slack attachment hydration / streaming rather than synchronous large-file hydration;
- alerting when session compaction repeatedly selects a provider/model inconsistent with the auth profile;
- health check that reports event-loop delay, queue saturation, and worker pressure in plain language.

## The goal

Get KiloClaw off **OpenClaw 2026.4.23** and onto the current line (the "422 → 522" Gene referred to is the 2026.**4**.23 → 2026.5.**22** jump, with an intermediate stop at 2026.5.19). Two driving reasons:

1. **Slack was effectively down** — inbound mentions arrived but no replies were emitted (Socket Mode flapping).
2. **ACP → Codex was broken** — `sessions_spawn(runtime:"acp", agentId:"codex")` failed every time with an opaque `ACP_TURN_FAILED / Internal error`. The fixes for the underlying bugs only existed in 2026.4.24+.

## The rules we learned the hard way

These are KiloClaw-specific constraints we did **not** fully know going in, and discovered during the upgrade:

1. **KiloClaw runs on a protected/baseline container image.** Anything under `/usr/local/...` (including `/usr/local/bin/openclaw`, `gog`, the gateway) is part of the image overlay and is **clobbered on every Redeploy**. The active OpenClaw install lives at `/usr/local/lib/node_modules/openclaw` — *not* in npm's default global prefix (`/root/.npm-global`).
2. **OpenClaw core is not Marvin-owned.** The OpenClaw **core** is image-managed by KiloClaw. Marvin can temporarily write there as root, but that creates a divergent, non-durable state and gets overwritten on Redeploy. The correct verb is **request a KiloClaw image update**, not "we upgrade core."
3. **The only thing that actually restarts the gateway is "Redeploy" from the KiloClaw console.** `openclaw gateway restart` is a no-op here (controller-supervised, no systemd). The on-disk `openclaw --version` updates instantly after an npm install, but the **running gateway keeps the old code in memory** until Redeploy. `openclaw plugins list` reads from disk/manifest, so it can report "enabled" while the live gateway hasn't loaded anything.
4. **External plugins (`@openclaw/slack`, `@openclaw/acpx`, `@openclaw/codex`) are durable** (they land under `/root/.openclaw/npm/...`), but **must never get ahead of the core version.** Plugin `peerDependencies.openclaw` / `compat.pluginApi` are hard contracts. Plugin > core = breakage.
5. **`npm install -g` without `--prefix=/usr/local` silently lands in the wrong place** and the active binary stays old. Version string is the only ground truth.

## Timeline

### Phase 1 — 2026-05-21, morning: the outage surfaces
- ~09:00–09:45 UTC: Gene reports KiloClaw not answering Slack mentions in `#marvin-openclaw`. Messages arrive (history readable) but no agent session spawns.
- Gateway logs show Slack Socket Mode flapping: missed pongs, `slack socket disconnected`, `client is not ready`. Restarting just the gateway changes PID but doesn't fix the flap.
- Parallel hypothesis logged: a **~160 MB PPTX** (`2026 05 KIM Nubank Sao Paulo 1b.pptx`) shared/unfurled in the channel made the Slack connector synchronously hydrate the file, stalling the event loop and wedging Socket Mode (gateway RSS ~1.1 GB). Real connector bug, documented with exact code hotspots for an upstream fix.

### Phase 2 — 2026-05-21, first upgrade attempt FAILS
- Gene runs upgrade + restart from console. Afterward version **still reports 2026.4.23**.
- Root cause: plain `npm install -g openclaw@latest` used npm's prefix (`/root/.npm-global`), but the live install is at `/usr/local/...`. The new bits went nowhere useful.
- Lesson banked: always `--prefix=/usr/local`, and verify with `openclaw --version` + `which openclaw`.

### Phase 3 — 2026-05-21, afternoon: chasing the ACP/Codex ghost
- Direct `codex exec` works fine (writes files, runs tests). But ACP→Codex fails in ~2–7s with `ACP_TURN_FAILED`, zero output.
- Multiple wrong theories chased (incomplete `auth.json`, `id_token` missing, `queueOwnerTtlSeconds`, bundled-vs-global codex-cli drift). Rollout files showed Codex *received* the prompt and produced no turn output.

### Phase 4 — 2026-05-21, evening: root cause unmasked
- Built a **`tee`-style trace wrapper** (`bin/codex-acp-trace`) injected via acpx's `agents.codex.command` knob to capture raw stdin/stdout/stderr.
- Captured the real error: **codex-acp 0.11.1 defaulted to `gpt-5.2-codex`, which is NOT authorized for ChatGPT-account auth → HTTP 400.** Double-masked as JSON-RPC `-32603 "Internal error"` then `AcpRuntimeError`. Direct `codex exec` worked only because it defaulted to the authorized `gpt-5.5`.
- Durable lesson: **a `-32603 "Internal error"` almost always hides the real payload in `error.data`.**

### Phase 5 — 2026-05-21, evening: upgrade to 2026.5.19 (correct method)
- `npm install -g --prefix=/usr/local openclaw@2026.5.19`. **First attempt was SIGTERM'd mid-write** (likely resource pressure), leaving the module dir partially deleted (`package.json` gone, `dist/` survived). **Re-running the same install repaired it** (~3 min).
- 2026.5.19 unbundles Slack and acpx into external plugins → installed `@openclaw/slack` and `@openclaw/acpx`.
- Removed the trace-wrapper override. Redeploy from console. Verified new PID, version, plugin versions, codex-acp 0.13.0. Slack test message succeeded.
- Final Slack fix also required clearing a **stale current-conversation binding** in `/root/.openclaw/bindings/current-conversations.json` that pinned `#marvin-openclaw` to a dead ACP session (cached for gateway lifetime → needed Redeploy).

### Phase 6 — between 05-21 and 05-29: core moved to 2026.5.22
- Core ended up on **2026.5.22** (gateway PID 988, up since 17:31). `@openclaw/codex` was added/updated to 2026.5.27.

### Phase 7 — 2026-05-29: the version-skew outage (plugins behind core)
- Slack inbound arriving, no replies again. In Kilo Code UI, long replies rendered as **"This message was deleted"** (delivery/rendering artifact — text was intact on disk).
- Gateway log: `TypeError: (0, _diagnosticRuntime.createDiagnosticTraceContextFromActiveScope) is not a function`, on main + Slack + cron lanes.
- **Root cause: plugin/core version skew the OTHER direction this time.** Core was 2026.5.22 but `@openclaw/slack` and `@openclaw/acpx` were still **2026.5.19 — three releases behind core.** The new core exported a symbol the old plugins didn't have. (This is the "allowed plugins to get ahead of / out of sync with the core" lesson — here the plugins were *behind*; the invariant is simply **plugin must match/track core, never drift in either direction beyond compat**.)

### Phase 8 — 2026-05-29: disk space crunch + safety nets
- During the plugin work we **ran low on disk** — each `@openclaw/*` plugin carries its own copy of large SDKs. Three heavyweight plugins plus workspace/session history pushed `/root` toward full. Plugin reinstalls need scratch space, so a near-full volume can make an install fail mid-write (echo of the Phase 5 SIGTERM).
- Built durable safety nets before touching config/plugins:
  - **Git-versioned `/root/.openclaw/openclaw.json`** (tiny repo, `.gitignore` excludes secrets/sessions/npm). Recovery one-liner: `cd /root/.openclaw && git checkout -- openclaw.json`.
  - Wrote canonical **config-safety hard rules** to MEMORY.md (never hand-edit the config; use `openclaw config patch` / `plugins install`; never create `plugins.allow` from scratch; always `openclaw config validate`; named backups before changes).
- First attempted Plan B: bump only the two lagging plugins (`@openclaw/slack@2026.5.27`, `@openclaw/acpx@2026.5.27`), leaving codex alone. This was the right _shape_ of change but the wrong target version for KiloClaw's actual core.

### Phase 9 — 2026-05-29: the 2026.5.27 plugin mistake
- After installing 2026.5.27 external plugins, we hit the next compatibility wall: `@openclaw/slack@2026.5.27` declared `peerDependencies.openclaw: ">=2026.5.27"` and required plugin SDK paths/symbols not present in core 2026.5.22.
- Failure signature included module/symbol errors such as missing `plugin-sdk/root-alias.cjs/channel-outbound` and the same general class of runtime mismatch.
- Gene corrected the operating rule: **Marvin does not upgrade OpenClaw core.** Core belongs to the KiloClaw image. If a plugin requires a newer core, the answer is not "we upgrade core later"; the answer is "request/wait for a KiloClaw image update." Marvin's executable lever is plugin pin/rollback.
- Corrected invariant: **external plugin version must be less than or equal to the running core version and satisfy `peerDependencies` / `compat.pluginApi`.** On this box at the time, that meant rolling external plugins to 2026.5.22, not 2026.5.27.
- Config repo history records the sequence:
  - `f378150` initial commit of `openclaw.json`
  - `7771c13` plugin update slack/acpx 2026.5.19 → 2026.5.27
  - `c80b597` post-Redeploy baseline
  - `b11a3a6` rollback external plugins to 2026.5.22 to match core

### Phase 10 — 2026-05-29: rollback to core-matched plugins
- Rolled external plugins back/pinned to match core 2026.5.22:
  - core: `OpenClaw 2026.5.22 (a374c3a)`
  - `@openclaw/slack`: 2026.5.22
  - `@openclaw/acpx`: 2026.5.22
  - `@openclaw/codex`: 2026.5.22
- This is the correct KiloClaw state: core and externally-installed OpenClaw plugins aligned on 2026.5.22.
- Remaining config warning after this was non-blocking: `kilo-chat` manifest lacks `channelConfigs` metadata. That is schema/setup hygiene, not the Slack/Codex outage root cause.

### Phase 11 — 2026-05-29: post-redeploy volatile-state recovery
- Every Redeploy wipes three volatile things that the image baseline resets:
  1. **codex auth** (default model flips back to Claude Opus) → `bin/codex-auth-restore.sh` flips it back to `openai-codex/gpt-5.5`.
  2. **gogcli config symlink** — `/root/.config/gogcli` gets recreated as an empty real dir, shadowing the persisted symlink to `/root/.openclaw/secrets/gogcli`. Google silently fails until re-symlinked.
  3. **tailscaled** — not running (no systemd); must be restarted manually.
- Made it idempotent: wrote **`bin/post-redeploy-recovery.sh`** and wired it into `HEARTBEAT.md` so the next heartbeat after any Redeploy self-heals all three.

### Phase 12 — 2026-05-29: condition-green verification
- Re-ran health checks:
  - GitHub token was healthy for repo/API work as `marvin-openclaw777`.
  - Codex profile/default drift was repaired with `bin/codex-auth-restore.sh`; persistent default returned to `openai-codex/gpt-5.5`.
  - Daily docs/logs cron rerun finished `ok` in about 79s.
  - Nightly memory reflection cron rerun finished `ok` in about 50s.
- Trello polling cron was deleted because Trello is webhook-driven (`projects/trello-webhook-server/`) and the old poller was redundant/noisy.
- Final issue discovered during report publication: GitHub gist creation failed because the durable GitHub PAT has `repo` scope only, not `gist`. This was not token loss; it was insufficient scope for gists.

### Phase 13 — 2026-05-29 late evening: the final rough sledding
- After the plugin/core rollback, the system was healthier but not calm yet. The last hard stretch was operational overload rather than a single missing token or bad plugin.
- Slack transport itself was working: API/history checks showed messages were arriving and readable. The failure mode was pickup/reply latency and collision inside a saturated Slack thread/session.
- The old `#marvin-laptop-relay` thread had grown to roughly **181k tokens**, triggering compaction every turn. During compaction/retry churn, one path selected direct `openai/gpt-5.5` while the session auth profile was Codex OAuth (`openai-codex:genek@itrevolution.net`), producing `No API key found for provider "openai"` and then `ReplyRunAlreadyActiveError`.
- Gateway health indicators showed real overload: event-loop delay max around **12-14 seconds**, utilization around **0.99**, and load averages often above 1 on a **1-vCPU** machine. On that box, a load average of 1.5-2.5 means meaningful queueing and delayed turns.
- Redeploy helped by clearing in-memory gateway/session run state, but each Redeploy caused predictable drift: default model flipped back to Claude/Opus, Codex profile fields went missing from the agent profile, `/root/.config/gogcli` was recreated as an empty real directory, and `tailscaled` was not running.
- The post-redeploy path stabilized only after running `bin/post-redeploy-recovery.sh`, `bin/codex-auth-restore.sh`, and `bin/auth-health-check.sh`, then moving tests to a fresh top-level Slack session instead of hammering the saturated old thread.
- Tailscale restart itself needed one more hardening step: the durable launcher under `/root/.local/bin/tailscaled-start.sh` was changed from fragile `nohup ... &` to `setsid -f ...`, because daemons launched from the agent shell were not reliably surviving the command boundary after redeploy/restart churn.

The important distinction: **the final two hours were less about "the upgrade is still broken" and more about the small KiloClaw box recovering from accumulated gateway overload, stale sessions, model-routing drift, and repeated Redeploy side effects.** It was rough, but it produced better recovery scripts and sharper diagnostics.

## Net outcome
- Core is on the 2026.5.x line, currently `OpenClaw 2026.5.22 (a374c3a)`.
- External OpenClaw plugins are pinned/aligned to 2026.5.22.
- Slack + Codex paths are recovered from the upgrade-induced failures.
- Default model is restored to `openai-codex/gpt-5.5`.
- Daily docs/logs and nightly memory cron jobs manually reran cleanly.
- Durable guardrails now exist: git-versioned config, config-safety rules in MEMORY.md, plugin rollback/pin procedures, `codex-auth-restore.sh`, and post-redeploy self-heal.

## The five durable lessons
1. **Image is protected.** `/usr/local/*` is ephemeral; durable state is `/root/*`. Marvin does not own OpenClaw core upgrades. The real move is a **KiloClaw image update request**.
2. **Redeploy is the only real restart.** Disk version ≠ running version. Verify gateway PID/uptime.
3. **Plugin version must track core.** Never let plugins lead or lag the core past compat — both directions hurt us. Plugins behind core caused missing symbol errors; plugins ahead of core caused peerDependency/module-path breakage.
4. **Watch disk before/after big installs.** Plugins duplicate giant SDKs; a near-full `/root` causes mid-write install failures.
5. **Opaque errors hide structured payloads.** `-32603 "Internal error"` → read `error.data`; use the `tee` trace-wrapper trick for ACP/adapter black boxes.

## Operational checklist for next time

1. Capture current state first: `openclaw --version`, `openclaw plugins list`, gateway PID/uptime, `openclaw config validate`, disk free.
2. If core needs to change, treat it as a KiloClaw image request. Do not locally `npm install -g --prefix=/usr/local openclaw@...` as the durable answer.
3. For external plugins, choose versions `<= openclaw --version` and verify `peerDependencies.openclaw`.
4. Use `openclaw plugins install`, never manual file drops.
5. Before config/plugin changes: named backup + `/root/.openclaw` git status/commit.
6. After config/plugin changes: validate, inspect `git diff`, commit.
7. Gene Redeploys from KiloClaw console.
8. After Redeploy: run `bin/post-redeploy-recovery.sh`, `bin/codex-auth-restore.sh`, `bin/auth-health-check.sh`.
9. Verify live behavior, not just disk state: Slack `auth.test`, real Slack mention, gateway logs for prior signature, cron test if cron was involved.
10. Write down the final state immediately while the evidence is fresh.

## Problem report template for future KiloClaw upgrade incidents

Use this when filing a KiloClaw/OpenClaw upgrade problem report:

1. **Versions**
   - `openclaw --version`
   - live gateway PID/uptime
   - external plugin versions for Slack/acpx/Codex
   - whether a KiloClaw Redeploy happened and when

2. **Compatibility**
   - plugin `peerDependencies.openclaw`
   - any plugin/core version skew
   - whether plugins are image-bundled or external under `/root/.openclaw/npm`

3. **Failure signatures**
   - exact Slack symptom: no pickup, no visible reply, delayed reply, deleted-message UI artifact, Socket Mode flap, or auth failure
   - exact Codex/ACP symptom: `ACP_TURN_FAILED`, JSON-RPC `-32603`, OpenAI HTTP error, provider/model mismatch
   - exact gateway log stack or TypeError

4. **Capacity indicators**
   - `uptime`
   - `nproc`
   - top CPU processes
   - memory available
   - event-loop delay / queue saturation if available
   - session token count and whether compaction is firing every turn

5. **Post-Redeploy state**
   - `gogcli` symlink valid
   - Tailscale `BackendState=Running`
   - Codex auth profile has `access_token`, `refresh_token`, `id_token`, and `account_id`
   - default/session model is `openai-codex/gpt-5.5`

6. **What fixed it**
   - exact commands run
   - exact files changed
   - whether a KiloClaw image update, plugin pin/rollback, Redeploy, or recovery script was required

7. **What would have prevented it**
   - missing preflight
   - missing compatibility guard
   - missing bounded resource handling
   - missing health check or status field
