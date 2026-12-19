# Roadmap

One numbering: **OC-nnn**. The backlog is `OC-001`..`OC-100` (there is no OC-056). Phases P0-P6 and
the exit criteria below are the plan; this file is the status board and is updated by the PR that
changes a unit's state. Anything contradicting `main` here is a bug in this file.

What the code does today, feature by feature, with gaps verified against source:
[docs/FEATURES.md](docs/FEATURES.md). Rules and test matrix: [docs/determinism.md](docs/determinism.md).

**Scope (MVP):** one command, cheap routed workers, a sandbox per subtask with default-deny egress, an
approval gate, a cost ledger with a hard cap, on the owner's own machines. Not attempted: connectors,
hosted SaaS, a persistent memory product.

**Spend rule:** no premium model (Anthropic-class and similar) is a default anywhere. The price ceiling
is Grok 4.7 (about $1.60/$4.80 per Mtok); the orchestrator default is `particle-ai/particle-1`. Anything above
that needs an explicit owner decision. Enforced by `tests/unit/test_spend_rule.py`.

## Phases

| Phase | Theme | Status | Exit criterion |
|---|---|---|---|
| P0 | Truth, decisions, CI | Partial | docs match code; name/router/fsproto/model-list decisions recorded; hosted CI green |
| P1 | Deterministic test hardening | Partial | weak checks fixed (each row fails against a broken fake); zero skips in CI |
| P2 | Core features | Partial | cost-capped `oc run` replays 3 golden tasks; gate cannot be replayed or bypassed; placement table done |
| P3 | UX, brand | Partial | logo signed off; console v2 per the design; a11y gates |
| P5 | Marketplaces | Open | Skill, Claude Code plugin, MCP Registry, Codex, Cursor |
| P4 / P6 | Later / remote | Open | durability, browser worker, evals; remote MCP only with a threat model |

## Numbering map

Three earlier schemes are retired. Merged PR titles keep their old labels; this table is the translation.

| Backlog id | What | Status | PR #1 id | PR #6 id | Landed as |
|---|---|---|---|---|---|
| OC-006 | Conformance harness (R1-R7) | Merged | U0 | U3 | #3 |
| OC-007 | fs-protocol spec v0.1 | Merged | U1 (spec) | deferred (KTD5) | #4 |
| OC-008 | fsproto reference implementation | Merged | U1 | deferred (KTD5) | #5 (stacked; on main via #8) |
| OC-009 | Execplane, live CubeSandbox adapter | Merged | U2 | U6 (reduced) | #8 |
| OC-010 | Escalation gate (PII, audit, console) | Merged | U3 | U7 | #7 (stacked; on main via #8) |
| OC-011 | Router service | Merged | U4 | U9 (partly) | #10 |
| OC-012 | Ops view, passkey gate, workplace shell | Merged | n/a | n/a | #9, #11 (F-AUTH), #12 (F1), #17 (Silver Lining console) |
| OC-013 | Router bench | Merged | E2 | n/a | #2 |
| OC-014 | Program roadmap, design, logo proposal | Merged | n/a | U1 | #6 |
| OC-036 | Placement policy | Merged | U5 | U9 | #15 (commit label "OC-2") |
| OC-040 | Orchestrator glue (vertical slice, partial) | Merged | U6 | U8 | #16 (commit label "OC-3") |
| n/a | Agentflow audit fixes (fail-closed budget, forge-proof audit, lease) | Merged | n/a | n/a | #14 |

Commit labels "OC-2" and "OC-3" on #15 and #16 were local run labels, not backlog ids. PR #1's U7
(Khan adapter and Temporal) is OC-043/OC-044. PR #6's U10-U18 map to OC-032/033 (U10), OC-046 (U11),
OC-048 (U12), OC-045 (U13), OC-030 (U14), OC-042/043 (U15), none (U16 docketry front door), OC-047
(U17), OC-050 (U18).

## Unit status

| Id | Phase | Unit | Status |
|---|---|---|---|
| OC-001 | P0 | Reconcile docs with code: rebase PR #6, fix stale README/ROADMAP/ARCHITECTURE_MAP | done (#18); README and this board refreshed again on 2026-10-29 |
| OC-002 | P0 | Decide and record: name, router (keep/shrink/delete), fsproto (keep), Anthropic models in TIER_MODELS | open — options written: docs/decisions-options.md (owner decides) |
| OC-003 | P0 | Packaging: pyproject.toml, uv.lock, pinned Python, remove sys.path hacks | partial: pyproject.toml + uv.lock + pytest/ruff config (#22); sys.path hacks remain |
| OC-004 | P0 | CI: GitHub-hosted workflow (public repo, free runners) | done (#22): hosted ubuntu-latest, SHA-pinned actions, pull_request only; python and console-e2e jobs; mypy not configured, not added |
| OC-005 | P0 | Determinism guard: random order x20, frozen/foreign clock, matrix-vs-docs drift check | open |
| OC-006 | P0 | U0 conformance harness (R1-R7 executable) | done (#3) |
| OC-007 | P0 | U1 fs-protocol spec v0.1 | done (#4) |
| OC-008 | P0 | U1 fsproto reference implementation | done (#5, on main via #8); spec deviations resolved in #20 (OC-019) |
| OC-009 | P0 | U2 execplane CubeSandbox adapter | done (#8); lifecycle/creds/binding open |
| OC-010 | P0 | U3 escalation gate (PII prefilter, audit, console) | done (#7, on main via #8); real enforcement open (OC-020) |
| OC-011 | P0 | U4 router service (decider/jev/table, budget) | done (#10) |
| OC-012 | P0 | Ops view v1 (web, :8791) | done (#9, #11, #12, #17) |
| OC-013 | P0 | Router bench E2 (open PR #2) | done (#2) |
| OC-014 | P0 | Program roadmap, design, logo proposal (open PR #6) | done (#6) |
| OC-015 | P1 | R2 egress: positive control and refusal error class | partial: positive control + broken-network/open-egress mutants (#19); refusal exit class not pinned until a live cassette exists |
| OC-016 | P1 | Wire unused policy fixture into R6; resolve benign-egress contradiction | open |
| OC-017 | P1 | Router golden replay: 180-fixture corpus through Router, fallback matrix | open |
| OC-018 | P1 | Router/budget unit tests + negative controls | open |
| OC-019 | P1 | fsproto: close the 8 spec deviations, fix lease race, property + crash tests | partial: 8 deviations resolved with a test each (#20), lease race fixed; property and crash-point tests open |
| OC-020 | P1 | Gate: payload-hash-bound approval, single egress path, pending queue, decision table | partial: hash-bound, single-use, expiring approval and single send path with injected sender (#19); hash-chained audit is OC-021 |
| OC-021 | P1 | Audit log: hash chain, fsync, file mode, `oc audit verify` | open |
| OC-022 | P1 | PII corpus >= 300 rows + precision/recall gates | open |
| OC-023 | P1 | Execplane contract tests with recorded Cube cassettes (zero skips in CI) | partial: cassette record/replay layer, strict matching, schema + provenance, R1-R3 replayed against the real adapter in CI (#26); cassettes are SYNTHETIC until `scripts/record_cube.py` is run live |
| OC-024 | P1 | Chaos and timeout suite | open |
| OC-025 | P1 | Ops view: fix 12 defects + render/escape/no-mutation tests | open |
| OC-026 | P1 | Approval console v2 (show payload, keys, states, EOF=reject) + golden renders | open |
| OC-027 | P1 | Mutation testing gate on gate/policy/fsproto | open |
| OC-028 | P1 | Branch coverage gate >= 90% on safety paths | open |
| OC-029 | P1 | Live suite on self-hosted runner (marker live) | open |
| OC-030 | P2 | Execplane lifecycle: exec timeout, teardown, pause/resume, snapshot/clone/rollback | open |
| OC-031 | P2 | Cold-boot measurement and aarch64/Asahi verdict | open |
| OC-032 | P2 | Credential boundary v1: no secrets enter sandboxes | partial: placeholders in guest, host-side `substitute()`, R3 non-vacuous (#19); **no caller passes `secrets=`, so the substitution branch has never run.** Boundary state, line references and what would make it load-bearing: [docs/CREDENTIALS.md](docs/CREDENTIALS.md) |
| OC-033 | P2 | Credential boundary v2: substitution at egress proxy | open |
| OC-034 | P2 | Bind approved policy to sandbox creation + audit every apply | open |
| OC-035 | P2 | Worker cost ledger + hard per-task cap | partial: ledger, per-run cap that pauses (never cancels), resume, orchestrator wiring (#24); event emission is a plain-dict hook until the UI event-stream helper lands; no real worker reports usage yet |
| OC-036 | P2 | Placement policy: one pure function | partial: pure function with headroom input from the run cost ledger, 1,152-case invariant table with mutants (#25); the router's decider chain already supplies the tier at dispatch, no new decider call |
| OC-037 | P2 | Router cleanup: seconds-vs-ms, spend-rule models, local jev path, alpha-endpoint contract test | open |
| OC-038 | P2 | PII-Tracer model stage behind scan() | open |
| OC-039 | P2 | `oc` CLI: run, matrix, ledger, approve, audit verify, ops; exit-code contract | open |
| OC-040 | P2 | Vertical slice: goal -> subtasks -> sandboxes -> artifact, 3 golden tasks, replay mode | partial: decompose/dispatch/collect landed (#16); no CLI, no golden tasks. Long-horizon agent orchestrator (`services/agents`, plan `docs/plans/2026-10-29-001-feat-agent-orchestrator-plan.md`): parent loop, ACP workers, policy and trail landed (#77, hardened in #81); sandbox launcher landed in slice 2 (`docs/plans/2026-10-30-002-feat-orchestrator-sandbox-launcher-plan.md`): an ACP harness runs in a per-task microVM behind an in-VM relay, repo seeded from a per-job workspace, diff-back applied to that workspace only, deny-by-default egress with owner approval plus an execplane grant, process-group kill, redact-before-truncate; proven against a fake agent and fake sandbox only (not live: needs OC-033 credential substitution and a check that a process started through `commands.run` survives the exec). job resume and the console surface landed in slice 3 (`docs/plans/2026-10-30-1346-feat-orchestrator-resume-console-plan.md`): a job interrupted by a crash or restart continues from its trail (replay of spend, approvals and rounds; an in-flight round is charged its estimate once and re-planned; one driver per job by `flock`), sandbox rounds charge at least their estimate, and the React console (`/`, Agent jobs) submits jobs and decides plan and risky-action approvals through passkey-gated, CSRF-checked `/api/agent-jobs` POST routes bound to the exact payload; approving an egress host creates the execplane S5 grant; with no runner configured a submitted job stays `queued`; fakes only, not live. Still open: production planner and sandbox-launcher wiring (so a submitted job can actually run), finish-in-a-PR tooling, per-tool flag allowlist, in-flight spend cap, live acceptance run (console unification is tracked in OC-053) |
| OC-041 | P2 | fsproto sandbox mount isolation (agents see only their dir) | open |
| OC-042 | P2 | MCP server (stdio): route, place, gate_request, audit, ledger, matrix (no approve tool) | partial: stdio server (hand-rolled JSON-RPC), 8 tools, golden tools/list, human-only approval enforced by tests (#27); no `run` tool until OC-039, no registry packaging |
| OC-043 | P3 | Khan adapter plugin consuming the MCP server | open |
| OC-044 | P4 | Temporal durability | open |
| OC-045 | P4 | Browser/computer-use worker (browser-use in sandbox) | open |
| OC-046 | P4 | jev-compact for long runs | open |
| OC-047 | P4 | Enforcement wiring: numbat, bumblebee, OpenShell (audit mode first) | open |
| OC-048 | P4 | Evals: golden replicates (>=5) per arm + DRACO/WANDR subset via orch | open |
| OC-049 | P4 | Decision: browsesafe input screening keep or cut | open — **owner call.** Note added 2026-11-15: OC-083's injection story now has a landed substrate it can bind to (`services/threads/confirm.py` + the DATA fences already in the orchestrator), so this decision gates only whether browsesafe's *model-side* screening is also kept; the mechanical half no longer depends on it. Decide before U16 lands its page-content handling |
| OC-050 | P4 | Decision: knowledge index (pplx-embed) cut or keep kurultai | open |
| OC-051 | P3 | Logo v2: sketch 3 marks, 16px test, owner sign-off | open |
| OC-052 | P3 | Brand build script and rollout (README, ops view, favicon, social preview, plugin icons) | open |
| OC-053 | P3 | Ops view v2 on FD design: unify the console into the React app (one look, one nav; Python serves `/api/*` JSON plus the SPA shell; each server-rendered page is deleted in the PR that ports it). Plan: `docs/plans/2026-10-30-1400-feat-console-react-unification-plan.md`. Order: PR 1 shell + router + nav + Devices/Sandboxes/Router/Audit, 2 Skills + Overview, 3 Automations, 4 Approvals, 5 Runs, 6 Goals + Work, 7 Workspace, 8 palette/shortcuts/theme + final retirement (PRs 4-6 wait for the orchestrator resume-console merge) | partial: Silver Lining console landed (#17); PR 1 shipped (#85): client router, shared shell and nav, JSON API conventions, Devices, Sandboxes (+ detail), Router (ledger + tester), Audit in React with playwright + axe parity. The rest follows the full-move order in `docs/plans/2026-10-30-003-feat-react-full-move-plan.md`: Approvals (#92, card fields #96), Runs list, Goals, Overview, Skills and Automations (#93, CI fix #94) now render in React; `/fleet`, `/matrix`, `/gate`, `/ops` and `/work` redirect into it. Still server-rendered: `/runs/new` (matrix runner) and `/runs/<run_id>`, `/login`, `/enroll` and `/workspace` (by design). Open: port or keep-as-admin for the two run pages, then the cutover that deletes the old `page_*` renderers still in `views.py` (`page_work` already has no caller) and `console.css` |
| OC-054 | P3 | UI a11y and screenshot regression (pinned playwright + axe) | open |
| OC-055 | P3 | README and social card with generated numbers only | open |
| OC-057 | P5 | Agent Skill: skills/open-computer/SKILL.md | open |
| OC-058 | P5 | Claude Code plugin + repo marketplace.json | open |
| OC-059 | P5 | MCP Registry publication (PyPI + server.json + mcp-publisher via Actions OIDC) | open |
| OC-060 | P5 | Codex plugin (plugin.json, mcp.json, .agents/plugins/marketplace.json) | open |
| OC-061 | P5 | Cursor plugin + cursor.directory listing | open |
| OC-062 | P5 | Devin: docs page for adding open-computer as custom MCP server | open |
| OC-063 | P5 | Smithery listing (optional) | open |
| OC-064 | P6 | Remote HTTPS MCP with auth (prerequisite for public directories) | open |
| OC-065 | P6 | Anthropic directory submission (claude.ai/directory/manage) | open |
| OC-066 | P5 | Decision doc: Perplexity and Composio are not distribution targets | open — **owner call.** REA evidence for the decision (2026-11-15, `~/research/REA-REPORT.md` §3): Clicky wraps all 11 integration skills in Composio — a vendor dependency and an egress path, not a capability to inherit; the REA recommends declining it. Writing the decision doc closes the row |
| OC-067 | P3 | Effort composer: one goal box with a Low / Medium / High picker that chooses the model and a hard per-run budget (tier models from `TIER_MODELS`, budget clamped to `OC_DAILY_CAP`, no premium and never High by default), model and budget behind one Advanced disclosure, effort shown on the run page. Plan: `docs/plans/2026-10-31-001-feat-effort-composer-plan.md` | merged (#95): composer, `GET /api/effort`, per-run ledger cap, resume keeps model and cap, e2e + axe; open: a resume-after-budget-pause control, folding agent jobs and Automations into the same box (superseded by threads, OC-070+), folding `OC_TASK_CAP`/`OC_RUN_CAP` into the effort table |

Chat agent product (plan: `docs/plans/2026-10-31-003-feat-chat-agent-product-plan.md`). Ids follow the plan's units U1..U18.

| Id | Phase | Unit | Status |
|---|---|---|---|
| OC-068 | P3 | Routing truth: effort model for every step, no local models (every call via OpenRouter, removed 2026-11-09), PII held for approval, real model and cost per step, durable/automation effort | partial: the goal-run half landed with the runtime-truth work (served model, provider, tokens and cost per step, and the router decision with its fallback cause, are recorded in the audit rows and shown on the run page; the decider model is `OC_DECIDER_MODEL`); the thread half remains in daily-driver U5 |
| OC-069 | P3 | Run page truth: no false "private" label, show the served model | partial: the false "private" label is fixed (every step said it because an empty list is truthy); the goal-run half of the served model landed here (a model chip and a "routed by" chip per step, "no reasoning returned" when none came back); the thread half remains in daily-driver U5 |
| OC-070 | P3 | Thread store, `/api/threads` and SSE stream, legacy runs read-through | partial: file-per-thread store, `/api/threads` list, detail (with its runs inlined), create, message, delete, archive, clear (this PR); polling, not SSE; legacy runs read through `/api/runs` |
| OC-071 | P3 | OpenRouter client: tool calling and streaming | open |
| OC-072 | P3 | App shell: everyday chat-first sidebar (New, Chats/Recents, Agent jobs; operator pages under progressive disclosure), texture, mobile | partial: New chat, Agent jobs, Chats and Earlier runs in the rail, Operator collapsed; Perplexity-cloned primary nav (Computer/Automations/Artifacts/Plugins/Projects) superseded by `docs/plans/2026-11-06-1222-feat-everyday-chat-ui-plan.md` (no fake destinations) |
| OC-073 | P3 | Orchestrator turn loop: user-picked model, tools, budgets, approvals, steer, interrupt | partial: one model call per turn over the whole thread, decides reply, ask or run, sees each run's real output and can run again (max 3 runs per message), stops on approval or budget pause (this PR); no tool calling, steer or interrupt yet |
| OC-074 | P3 | Built-in tools: sandbox, files, artifacts, ask the owner | open |
| OC-075 | P3 | Web search and fetch tools | shipped: `services/orchestrator/tools/web.py` (worker steps marked `needs_web` run a host-side search/fetch loop; providers injected — BrowserOS MCP, Scrapling MCP, hosted JSON API, or opt-in Sonar via `OC_SEARCH_PROVIDER=sonar`; fetch honors the egress allowlist, refuses private/loopback hosts, re-checks redirects, caps page text; results return inside a data-only block, 31 tests). Landed in #131, extended by #146, #147, #153; decompose emits `needs_web` and `engines.work_fn` routes it. Remaining: the thread orchestrator's native `web.search` tool call (KTD15's Search mode still uses this worker path) |
| OC-076 | P3 | Subagents with carved budgets | open |
| OC-077 | P4 | Context compaction for long threads | open |
| OC-078 | P4 | Durable thread workflow on Temporal | open |
| OC-079 | P3 | Thread view: streaming chat, step and tool cards, inline approvals | partial: thread view with inline run cards, working state, one box, optimistic send (this PR); no streaming, no inline approval card, no tool cards |
| OC-080 | P3 | Settings and the Developer area | open |
| OC-081 | P3 | Artifacts page | open |
| OC-082 | P4 | MCP client and the Plugins page (connectors and skills) | open |
| OC-083 | P4 | Browser tool (builds on OC-045) | partial: the confirm-class layer the tool will bind to is built and tested — `services/threads/confirm.py` classifies every action from the tool and its arg (run / ask / handoff), ask-class approval details hash-bind to the exact arg via `services.gate.gate.payload_hash`, and an always-human state (CAPTCHA, paywall, security warning, forced identity check) named in the permission input is refused as a handoff in `services/agents/worker.py` `on_permission` before any approval path can ask. Known limit, in force until U16: the check reads `rawInput` (what the model named or is filling), not the rendered page — a page-state marker the input does not reflect is not detected; U16 adds the page-state check at the element layer. The browser tool itself stays open behind U16 (U7 + U15 + live sandbox acceptance) |
| OC-084 | P4 | Automations post to threads; retire the goal-run DAG | open |
| OC-085 | P2 | `oc` CLI chat and threads (absorbs OC-039) | open |
| OC-086 | P3 | Silver Lining neutral tokens as the one console theme (dark, light, system default plus toggle) | done (vendored from Tallyline main 43d2675; `oc-scale.css` holds the scale) |
| OC-087 | P3 | Curated model catalog: orchestrator and worker pickers, ceiling and spend-rule test | partial: catalog, loader, `GET /api/models`, `TIER_MODELS` and effort presets derived from it, worker default replaces the hard-coded id; open: the pickers (U21) and the subagent allow-list. Open owner call: Grok 4.7 publishes at $2.20/$6.60, above the $1.60/$4.80 ceiling, so it is `above_ceiling` and out of every level, as are Gemini 4 Hydrogen and Carbon. Each effort level owns three open-weight models (primary plus two fallbacks) and no level shares a model; High is `z-ai/glm-5.3` (table in README) |
| OC-088 | P3 | Home composer: effort + Advanced progressive disclosure, dictation, optional catalog pickers when ready; no Search/Computer mode toggle | open: pickers; Search/Computer toggle rejected — see `docs/plans/2026-11-06-1222-feat-everyday-chat-ui-plan.md` (KTD1) |
| OC-089 | P3 | Finish the React move: run pages ported, cutover, operator pages under Developer | open |
| OC-090 | P3 | Projects, pinned threads, notifications bell and thread search | open |
| OC-091 | P3 | Usage view from the cost ledger | open |
| OC-093 | P3 | Delete, archive and bulk-clear for runs and chats, so the rail never fills with junk | partial: runs: #109; chats: this PR |
| OC-095 | P3 | Dev telemetry spine: per-run event stream, events API and JSONL export (dev mode) | landed (#118) |
| OC-096 | P3 | Live run timeline (dev mode): per-step model, router, cost, waits, commands and errors from the run event stream; virtualized; JSONL export; dev-trace switch with a content-capture warning | partial: implemented in PR (this PR) |
| OC-092 | P3 | Cloudflare-hosted console frontend: Worker serves `ui/dist` and proxies `/api/*` (incl. SSE) to the tunnel, offline screen, Access policy | open — plan: docs/plans/2026-11-01-001-feat-cloudflare-hosted-frontend-plan.md (awaiting owner OK) |
| OC-097 | P3 | UI baseline and public demo: flat canvas (shader retired), original icon set, type scale, focus, keyboard, states, 390/1440; fixtures-only demo build behind Cloudflare Access (runbook, not deployed) | open — plan: docs/plans/2026-11-10-0109-feat-ui-baseline-public-demo-plan.md; PR open (draft). Production backend: owner decision pending |
| OC-098 | P2 | Skill catalog: loader, declared capability vocabulary, run-side resolution | partial: `services/skills/` (one directory per skill with a `SKILL.md`), a vocabulary that names each capability's enforcement site, `/api/skills` reporting the catalog with a `degraded` status, a refusal before a run's first dispatch when the build cannot provide a declared token, and `skills.ndjson` recording what each run resolved; two seed skills. A refusal writes no `plan.json` and marks its plan cancelled, so `recover` does not adopt it and `resume` cannot re-drive it after a restart. `sandbox` is answered by the SDK the selected backend boots with plus its control-plane URL, not by a constant; `cross-repo-read` is scoped `applies_to: device` because reading a local checkout is not a microVM job. **Gap:** a resolved body is not injected into the worker prompt, so nothing the catalog resolves changes what the model reads yet. Plan: `docs/plans/2026-11-13-2336-feat-oc-skill-catalog-and-provisioning-plan.md` |
| OC-099 | P2 | Provisioning integrity: the image installs only hash-verified packages | shipped: a generated `requirements.txt` (654 `--hash=sha256:` lines over the runtime extras) installed under `--require-hashes`, plus a separate `deploy/server-001/requirements-vcs.txt` for `jev-compact`, whose integrity guarantee is its full commit pin because pip cannot hash a git source. `temporalio` is a `durable` extra, so the optional-import contract in `services/opsview/goalruns.py` survives. Freshness, pin and a real round-trip install are tested; CI has a `provisioning` job registered in `deploy/approved_deploy.py` `REQUIRED_JOBS` |
| OC-100 | P2 | Workspace archive listing bounds | shipped: input size, entry count and accumulated listing are capped in `services/workspace/caps.py`, and a declared entry count is read from the end-of-central-directory record before `zipfile` opens the archive, because `ZipFile.__init__` materializes the whole directory on open. An over-bound archive is a 422 rather than an unbounded read. The declared count is attacker-controlled (measured: patching it to 1 in a 110,000-entry archive still costs ~60 MB inside `ZipFile()`), so the per-entry walk is the bound that holds and the header read is only an early exit. Deliberately not a decompression guard: nothing in this tree extracts an entry |

## v1: desktop app + Cloudflare core (2026-11-16)

v1 replaces the Python console with a Rust desktop app and a TypeScript core deployed to the user's own
Cloudflare account. The sections above describe the earlier stack and stay as history.

### Landed

| Area | What | Status | PRs |
|---|---|---|---|
| Plan and core | v1 plan; TypeScript agent core; Cloudflare deploy-as-code; live setup wizard and `oc doctor` | Merged | #165, #167, #169 |
| Runtime | Self-hosted daemon, local-only mode, real model prices, IT policy file, OpenTelemetry | Merged | #170 |
| Integrations | Harness choice (Built-in / Hermes / OpenCode), the official OpenRouter SDK with account data, Sign in with Cloudflare | Merged | #171 |
| AI Gateway | Model calls through the `open-computer` gateway via the Workers AI binding, with a direct fallback | Merged | #172 |
| Desktop UX | Sign-in feedback (#173); scroll and layout (#174); zero-typing onboarding (#175); chat-first workspace with a live Computer panel (#176); full Settings page (#177); Get started copy/wrap/cancel polish (#181); readable control states, quiet background, and sign-in account/browser display (#183); locked keyring banner/retry and mid-session 401 handling (#187) | Merged | #173–#177, #181, #183, #187 |
| CI/CD | Release builds (x86_64 and aarch64) with an installer; gated core deploy; `make lint-lessons` with 9 encoded checks; dependency bumps (`actions/setup-node` #191, `astral-sh/setup-uv` #192) | Merged | #178, #191, #192 |
| Live fixes & setup | Logging, keyring and auto-connect, task history, `--self-test`, harness model ids, stale-token re-adopt, 409 handling (#179); roadmap v1 doc (#180); Wrangler deploy error + repo Wrangler (#182); fast Worker cold start via lazy OpenRouter SDK (#184); preserve access token unless `--rotate-token` (#185); sandbox stop reason + clean teardown in Diagnostics (#186) | Merged | #179, #180, #182, #184–#186 |

### Next

| Unit | What | Status | Done when |
|---|---|---|---|
| OC-101 | **Diagnostics: full test suite.** The Diagnostics page runs every check the app knows, grouped by area, with the same live rows, timers and fix text as today's 18-row chain: core chain, harness, OpenRouter, MCP, plugins, APIs and memory. Each run is kept so you can compare it with the last one, and "Copy diagnostics" covers the whole suite. | Open | Every group has at least one live check and one failure-path check proven on a fake; `--self-test` runs the same suite headless |
| OC-102 | **Per-tab tests in Settings.** Each Settings tab gets a "Test this" button that runs only its group, inline:<br>• **Agent harness:** installed, version, model id understood (`openrouter/` mapping), provider configured, a dry run where the harness has one<br>• **OpenRouter:** key valid, limit and usage, model list, generation lookup, OAuth callback reachable<br>• **MCP:** each configured server reachable, tools listed, call timeouts<br>• **Plugins:** manifest valid, permissions granted, load and unload<br>• **APIs:** custom OpenAI-compatible endpoint, Cloudflare API scopes, AI Gateway route<br>• **Memory:** write, recall with a citation, delete, audit chain verifies | Open | Each tab's button shows PASS/FAIL rows with a reason and a fix; results feed OC-101 |
| OC-103 | **MCP tab** in Settings: add, edit and remove MCP servers; per-server tool list; enable per task | Open | Servers configured in the app are usable by the Built-in harness |
| OC-104 | **Plugins tab** in Settings (former U21): install, enable, permissions | Open | One first-party plugin installs and runs |
| OC-105 | **APIs tab** in Settings: custom endpoints, Cloudflare API and AI Gateway status in one place | Open | Replaces the scattered endpoint fields |
| OC-106 | Clear on/off control states and a subtle ambient background with a reduced-motion setting | Partial (#183) | Pixel tests per control type; idle CPU under 2% |
| OC-107 | Workspace gaps: Attach, inline model picker, live terminal streaming in the Computer panel, sign-in browser/profile chooser | Partial (#183 sign-in browser display) | Each one works against the live core |
| OC-108 | Cloudflare Access with service tokens for the desktop, `oc` and the wizard | Open | Access on, with no lockout |
| OC-109 | "Your own server" onboarding: self-host the core on one of your own servers over SSH and a private network | Open | Setup and the full suite pass against a self-hosted core |
| OC-110 | CI core deploy secret `CLOUDFLARE_API_TOKEN`, scoped | Open | The deploy-core job runs green on main |

Board: Tallyline project "Open Computer" (TLY-576 to TLY-581, plus a ticket for OC-101/OC-102).

## Landed since 2026-10-14

These merged to `main` after the unit table above was last reconciled. They are not all tracked as OC units;
the table rows keep their last verified state. Read [docs/FEATURES.md](docs/FEATURES.md) as of 2026-10-14.

| Area | What | Status | PRs |
|---|---|---|---|
| Device plane | Personal Computer device plane: registry, signed step envelopes, device placement target, remote pull relay, agent mode, device fleet view in the console | Merged | #52 (plan), #53, #54, #57, #59 |
| Sandbox backends | SPACE backend skeleton and adapter seam, live wiring, production path, egress binding, backend conformance suite, host decision runbook | Merged | #56, #60, #61, #66, #67, #69 |
| Placement | Blocked target when the local endpoint is dead, instead of crash-landing | Merged | #64 |
| Console | React front door modeled on Perplexity Computer, with voice | Merged | #62 |
| Telemetry | Optional fields omitted rather than sent as null | Merged | #65 |
| Observability | Stage 0: brainstorm and staged plan (#70). Stage 1: structured logging foundation, OpenRouter attribution and cost capture, real spend into the cost ledger (#72). Stage 2: structured logging in every service and the `python -m oc.obs tail` trace timeline (#73). Guide: [docs/runbooks/observability.md](docs/runbooks/observability.md) | Merged | #70, #72, #73 |
| Observability, Stage 3 plan | Replan around an optional Postgres or Supabase sink (off unless `OC_OBS_SINK_POSTGRES_URL` is set), shipped from the local NDJSON files so the database never affects a run. Docs only; the sink itself is not built | Merged (docs only) | #74 |
| Orchestrator | Live goal run fixes: one shared sandbox per run, dependency outputs in step prompts, nonzero exit reported as a real failure, code-running steps no longer demoted to a chat endpoint | Merged | #75 |
| Console | Per-step run times and, when the model returns it, a collapsible Thinking view | Merged | #76 |
| Agents | Long-horizon agent orchestrator, slice 1: planner loop with a budget and approvals, ACP worker (OpenCode first), read-only job trail API. Job trail rows are redacted and size-capped before the console serves them (#79) | Merged | #77, #79 |
| Agents | Review hardening (budget cap, risky-flag and build/test rules, cumulative cost, job_end on errors, console XSS) (#81); slice 2 sandbox launcher (#84); slice 3 job resume, console submit and approve, React agent-jobs view with trail, egress approval creates the S5 grant (#86). Fakes only; no live run yet | Merged | #81, #84, #86 |
| Console | Legible step output (#83); React shell and page ports (#85, #92, #93, #94); Approvals card fields (#96); one goal box with an effort picker (#95) | Merged | #83, #85, #92-#96 |
| Orchestrator | Run resilience R1+R2: transient retry and requeue on outage (#89); R3 step-script contract (#90) | Merged | #87, #89, #90 |
| Threads | Memory file that survives compaction, and mechanical confirm classes (#166) | Merged | #166 |
| Skills | Capability catalog, run-side resolution, and image install hash verification (#164) | Merged | #164 |
| Hygiene | Personal device names, domains and paths removed; hygiene test widened (#98) | Merged | #98 |

## Open work

As of 2026-10-31 the pull requests listed above are all merged. The review fixes for the run sandbox lifecycle and dependency outputs landed in [#80](https://github.com/duketopceo/open-computer/pull/80). #75, #76 and #77 landed on `main` together as
one squash commit (`4356ff5`). What is still to do:

- [ ] **Observability Stage 3:** build the optional Postgres or Supabase sink from the merged plan. Open questions are in the plan's "Needs the maintainer" section. Later stages: vendor-neutral export recipes and console cost views read from the store (see the [plan](docs/plans/2026-10-28-001-feat-observability-and-cost-telemetry-plan.md)).
- [ ] **Agent orchestrator, later slices:** production planner and launcher wiring (today nothing outside tests calls `configure_runner`, so a job submitted from the console stays `queued`), finish-in-a-PR tooling, front doors, data-engineering guardrails, release-binary pinning and a live acceptance run (the sandbox launcher, job resume, console submit and approve and the React trail view have merged: #84, #86). See [docs/plans/2026-10-29-001-feat-agent-orchestrator-plan.md](docs/plans/2026-10-29-001-feat-agent-orchestrator-plan.md).
- [ ] **Goal runs end to end:** the fixes in #75 have not yet been confirmed by a real live run.

## Program tracks (post-MVP, 2026-10-30)

Plans in `docs/plans/` mapped to one board. Status verified against main.

| Track | Plan | Status | Next |
|---|---|---|---|
| MVP backlog | this file, OC-001..066 | core shipped | open cells above |
| SPACE execplane backend | 2026-10-19-001 | done live — S0–S7 shipped + live-verified (R2[space] PASS, SPACE_EGRESS_ROUTED=1) | S4 credential-boundary v2 + routed gateway (parked) |
| ECW guest egress fix | (runbook PR #82) | done live — `accept_local` sysctl + two-layer masq in `oc-ecw-egress@` watchers on all 5 workers | upstream ECW patch |
| Device plane | 2026-10-16-001, 2026-10-19-002 | shipped — mailbox, parked steps, transports shipped | — |
| Observability + cost telemetry | 2026-10-28-001 | partial — stages 1–2 live (#72, #73; Glitchtip + tallyline) | stage 3 sink, 4–5 |
| Agent orchestrator | 2026-10-29-001, 2026-10-30-002 (sandbox launcher), 2026-10-30-1346 (resume + console) | partial — slices 1-3 merged (#77, #79, #80, #81, #84, #86); fakes only | roadmap item 2: wire the production planner and launcher so submitted jobs run; then finish-in-a-PR |
| Effort composer | 2026-10-31-001 | merged — OC-067 merged (#95) | folded into the chat product below |
| Chat agent product | 2026-10-31-003 | planned (OC-068..OC-091) | Phase 0: OC-068 routing truth, OC-069 run page truth; then tokens, catalog and React move (OC-086, 087, 089), the shell, home composer, then threads. Supersedes the nav and direction of 2026-10-31-002 (#97) |
| Unified UI shell | 2026-10-30-001, 2026-10-30-003 | partial — merged: legible output (#83), React shell + pages (#85, #92, #93, #94), Approvals card fields (#96); only `/runs/new` and `/runs/<run_id>` still server-rendered | finish the full move per 2026-10-30-003 and OC-089 (the two run pages, cutover deleting old `page_*` renderers and `console.css`), U2 step activity, U3 onboarding |
| Run resilience | 2026-10-30-002 | partial — R1 + R2 merged (#89), R3 merged (#90), R4 default egress allowlist + one up-front approval | R6 resume affordance ← **next**, then R5 planner determinism |

## Product direction (owner, 2026-10-11; reaffirmed 2026-10-31)

On 2026-10-31 the owner judged the one-prompt console a failure: it must be a chat of long-running agent threads with a user-picked orchestrator, tools and MCP, subagents where needed, and very long runs. That is `docs/plans/2026-10-31-003-feat-chat-agent-product-plan.md`.

open-computer should feel like Perplexity Computer: the user states a goal in a chat, work runs in sandboxes,
and a right sidebar shows steps, sources, artifacts and approvals live. The current console becomes the
admin/ops surface. The goal event-stream contract (schema, emitter helper, SSE `/goals/<id>/events`) is owned by the
UI workspace branch (`docs/design/event-stream.md`); the orchestrator units (OC-039, OC-040) emit through that helper
and schema and do not define a second one.

## Open decisions (OC-002)

- [ ] Package/registry name: other projects use "open-computer" (see FEATURES.md, conflicts section); the name is permanent once published to a registry. Decide before OC-058/OC-059.
- [ ] Router: keep and shrink (it is the engine layer behind the placement function) or delete. Default until decided: keep.
- [ ] fsproto: keep (code exists and is tested); fix the deviations (OC-019).
- [ ] Premium models: none as defaults (see Spend rule).

## Open questions carried from the original roadmap

- OpenShell v0.1.0 is fresh (2026-09-28): expect sharp edges; pin the version.
- CubeSandbox is Apache-2.0 (verified 2026-10-10); cold boot < 100 ms and byte-identical rollback are claims from its docs, not measurements here (OC-030, OC-031).
- Router choice was benched: hosted pplx-decider reached 86.7% route and tier accuracy at about $0.000004 per decision ([results](docs/router-bench-results.md)). The router kept as a thin chain.
