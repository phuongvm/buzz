# AGENTS.md — AI Agent Contributor Guide

This guide is for AI agents contributing to the Buzz codebase. It covers
agent-specific context and conventions. For general contributor info (setup,
code style, PR process, architecture), see [CONTRIBUTING.md](CONTRIBUTING.md).

---

## Product Contract

Before planning or reviewing a non-trivial change:

1. Read [VISION.md](VISION.md).
2. Read the `VISION_*.md` documents relevant to the affected product surface.
3. Read the applicable guidance in [TESTING.md](TESTING.md) and any
   package-local `TESTING.md`.
4. For any change to `migrations/`, `schema/`, or schema-dependent `buzz-db`
   queries, read [docs/database.md](docs/database.md): no new triggers,
   functions, or foreign keys; no data backfills in migrations; update every
   schema location; keep every migration compatible with the relay that
   is currently deployed; and never make a migration refuse a populated
   table.
5. Check that the proposed design advances, or at least does not contradict,
   that product intent. Call out any intentional tension explicitly.

Implementation describes the product today; the vision documents describe the
product it is becoming. A locally correct change can still be wrong if it works
against that direction. Scale validation to the change's risk and exercise the
real workflow for user-visible or integration behavior when practical; green CI
and runtime evidence answer different questions.

---

## Before opening a PR

Open work in progress as a draft PR; mark ready only when this checklist holds (scale to what changed — docs-only changes need content, link, and diff checks plus human confirmation, not app runs):

1. **Agent review ran** under [Reviewing](#reviewing), and recommended blockers were fixed or explicitly declined by the human author (optional notes do not gate).
2. **An agent exercised the changed behavior** (client: native app/device flow when needed; relay: local relay events/endpoints; CLI/tooling: changed command/workflow; human may skip for small/iterative work).
3. **A human then tested it themselves** (agent provides exact steps and expected behavior, then waits for explicit human confirmation — never mark this done yourself).
4. **Add `buzz-review-completed` to the PR description** once steps 1–3 hold; if later edits change behavior, remove it and return the PR to draft until redone.

Full checklist prose: [docs/agent-reference/quality-gates-and-gotchas.md](docs/agent-reference/quality-gates-and-gotchas.md#before-opening-a-pr).

## Reviewing

- Before reviewing, read [VISION.md](VISION.md), the `VISION_*.md` docs for the affected surface, and the PR's stated goal and linked
  issue. Review the change against what it is trying to do.
- Check the change against the [Review-Proven Rules](#review-proven-rules): the defects reviewers and load tests here find most often.
- For mobile changes, and relay or push-gateway behavior the mobile app relies
  on, also review against [mobile/REVIEWING.md](mobile/REVIEWING.md).
- Judge minimalism, elegance, and correctness, aiming for 9/10 on each. A score
  below 9 names the concrete defect and the fix.
- Recommend blocking only for concrete correctness, security, or agreed-contract
  defects with a realistic failure scenario: state the defect, how it fails, and
  the fix. Label everything else (nits, wording, speculative hardening,
  out-of-scope improvements) as optional.
- Put all findings in the first review. Later reviews check prior blockers and
  defects the fixes introduced; reopen other areas only on new evidence of a
  material defect.
- Agents post reviews as comments, never Request Changes. Humans decide which
  findings must be fixed.

## Open-source boundary

This repository is public (`block/buzz`). Never commit Block-internal values or functionality: `bb-block` hosts (`block.builderlab.xyz`, `buzz.block.builderlab.xyz`, `*.communities.block.xyz`), private GitHub orgs/repos, org SSH users, internal hosts, cloud accounts/IAM roles/buckets, internal ticket keys, `go/` links, internal Slack channels, or real employees' names/personal setups (public Builderlab `app.builderlab.xyz` / `*.communities.builderlab.xyz` is fine; use `example.org` / `example-org` / fictional names in tests and docs). Every feature and extension point here must be generic across operators/distributors — distributor-specific settings or Block-only features belong in external release/deployment config or private plugins without naming or special-casing any organization. Violations are blocking review findings. Full boundary guidance: [docs/agent-reference/quality-gates-and-gotchas.md](docs/agent-reference/quality-gates-and-gotchas.md#open-source-boundary).

## Ecosystem

This repository (`block/buzz`) is the OSS source for the relay, mobile, CLI, and the deprecated Buzz 0.X desktop app. [block/buzz-app](https://github.com/block/buzz-app) is the OSS source for the Buzz 1.0 desktop and web app. Block's internal builds and deployments live in private repositories.

| Repo | Purpose |
|------|---------|
| [block/buzz](https://github.com/block/buzz) | OSS source — relay, mobile app, CLI, agent harness, deprecated Buzz 0.X desktop app |
| [block/buzz-app](https://github.com/block/buzz-app) | OSS source — Buzz 1.0 desktop and web app; all new desktop feature work |

See [RELEASING.md](RELEASING.md) for the desktop release flow and
[CONTRIBUTING.md § Ecosystem](CONTRIBUTING.md#ecosystem) for contributor
access information.

---

## Repo Structure

```
crates/
  # Relay + core
  buzz-relay          # WebSocket relay server — main entry point; also hosts git + huddle audio
  buzz-core           # Core types, event verification, filter matching, kind registry
  buzz-db             # Postgres event store and data access layer
  buzz-auth           # Authentication and authorization
  buzz-pubsub         # Redis pub/sub fan-out, presence, typing indicators
  buzz-search         # Postgres FTS full-text search
  buzz-audit          # Hash-chain audit log
  buzz-media          # Blossom/S3 media storage
  # Agent surface
  buzz-acp            # ACP harness bridging Buzz events to AI agents
  buzz-agent          # Minimal ACP-compliant agent (non-streaming, tool-calls-as-output)
  buzz-dev-mcp        # Developer MCP server — shell + file-edit tools
  buzz-persona        # Agent persona packs
  buzz-workflow       # YAML-as-code workflow engine (evalexpr conditions)
  # Clients + interop
  buzz-pair-relay     # Ephemeral sidecar relay for NIP-AB device pairing
  buzz-pairing-cli    # CLI for NIP-AB device pairing interop testing
  git-sign-nostr      # Sign git objects with a Nostr key
  git-credential-nostr # Git credential helper for Nostr-authed push/fetch
  # Tooling + shared
  buzz-cli            # Agent-first CLI
  buzz-sdk            # Typed Nostr event builders
  buzz-admin          # Operator CLI for relay administration
  buzz-ws-client      # Shared NIP-42 WebSocket client (connect, auth, publish)
  buzz-test-client    # Integration test client and E2E test suite
  sprig               # All-in-one harness bundling ACP, agent, and dev MCP

desktop/              # Buzz 0.X Tauri desktop app (deprecated: new desktop work goes to block/buzz-app)
web/                  # Browser web client (repo browser, served by the relay)
mobile/               # Flutter mobile app
migrations/           # SQL migrations (run at relay startup when BUZZ_AUTO_MIGRATE is on: binary default off, Helm default on; deployments at scale apply them out of band — see docs/database.md)
schema/               # Desired-state schema (schema/tables/public/ is the declarative schema source)
scripts/              # Dev tooling
.env.example          # Config template — copy to .env before running
```

---

## Getting Started

```bash
. ./bin/activate-hermit   # activate hermit toolchain (Rust, Node, etc.)
cp .env.example .env      # configure local environment
just setup                # install deps, run migrations
just relay                # start relay at ws://localhost:3000
just ci                   # run before any PR
```

See CONTRIBUTING.md for full setup details and dependency requirements.

---

## Quality Gates

- Run `just ci` before every PR (formatting, lint, static checks, Rust/Tauri/desktop/mobile tests, desktop/web builds; clippy does not cover fmt). For changes limited to `mobile/`, run `just mobile-install mobile-check mobile-test` (plus native checks if native/build files changed).
- Run `just test` (requires Postgres + Redis) when touching `buzz-relay`, `buzz-db`, or `buzz-auth`.
- Activate Hermit (`. ./bin/activate-hermit`) before running Git, hooks, or toolchains so `./bin` leads `PATH`; never rewrite hook commands to compensate for shell `PATH`. `just setup` / `just hooks` installs `lefthook` pre-commit (`stage_fixed` auto-format; `just fix-all` runs all formatters manually) and `origin/main...HEAD` path-scoped pre-push lanes.
- **Commit with `git commit -s`.** Required DCO `Signed-off-by` trailer on every commit (`git rebase --signoff` / `git cherry-pick --signoff` included).
- Rust rules: no `unsafe` code; no new `unwrap()` or `expect()` in production paths (use `?` and typed errors); doc comments on all new public API.
- Full hook/lefthook lane mechanics: [docs/agent-reference/quality-gates-and-gotchas.md](docs/agent-reference/quality-gates-and-gotchas.md).

---

## Review-Proven Rules

Apply these rules **before writing code**, and check every PR against them during review (full PR case studies and load-test evidence: [docs/agent-reference/review-proven-rules.md](docs/agent-reference/review-proven-rules.md)):

1. **Every caught failure must leave a durable retry record or propagate.** Never catch-log-and-return-success, never turn a terminal error into an authoritative empty/success result, never delete a retry journal before the retry succeeds, and durably schedule cleanup/renewal whenever partial failure can orphan committed state.
2. **Fence async results by generation; clear derived metadata on every removal path.** Verify an in-flight probe/fetch is still the newest before writing its result; clear or refresh synthetic-state metadata across *all* removal/refresh paths and test each; overlap finite history REQs with live subscriptions and clear retired scope fences.
3. **Regression tests must bind the production seam and be falsifiable.** Bind tests to the production code path rather than test-only helpers, and verify removing the guard makes the test fail (see "Review-Proven Test Standards" in [TESTING.md](TESTING.md)).
4. **Bound every resource, loop, and process tree.** Cap captured output, treat process-containment failures (`Job Object`, `setsid`) as errors rather than warnings, and give every retry/re-subscribe loop bounded backoff, a terminal state, and tested `0`-delay edge cases.
5. **One user action = one atomic persist.** Persist a single snapshot, or order multi-step writes so every prefix is consistent and any remainder is durably retried per rule 1.
6. **A guard that hides the only recovery affordance is a functional failure.** Ensure visibility predicates and state fences leave the user a way back if the assumed state fails (never permanently suppress recovery actions like "jump to latest").
7. **Audit assistive semantics on every new visual component.** Enforce one owner per actionable label, zero duplicate screen-reader/VoiceOver stops, and explicit semantics on every interactive element.
8. **Every input modality is a first-class seam.** Keep keyboard, pointer, and hotkey paths aligned (modifier keys, focus/blur ownership) and explicitly test non-primary modalities.
9. **Design every client-driven path for the whole fleet running it at once.** On connect, reconnect, renewal, poll, or catch-up paths: keep reconnects to cursor deltas (count relay reads per client), jitter starts/drains with capped backoff, prefer event-driven refresh with a long backstop over short polls, and on relay connect/auth caches assume a `0%` hit rate (singleflight concurrent misses with bounded wait + fallback, dating cache entries at DB connection checkout rather than before pool wait or at insert).

---

## Key Patterns

- **Nostr-first over new HTTP endpoints**: Buzz's primary API is NIP-29 over WebSocket; HTTP is limited to NIP-11/NIP-05 metadata, generic Nostr bridges (`POST /events`, `POST /query` with automatic NIP-50 `buzz-search` FTS, `POST /count`), `/hooks/{id}` webhooks, Blossom media, git smart HTTP/policy hooks, and health probes (preserving the host-derived community boundary). Model new features as Nostr event kinds in `buzz-core/src/kind.rs` + `buzz-relay` handlers rather than custom JSON endpoints (https://github.com/nostr-protocol/nips).
- **Channel scoping (`h` vs `d` tags)**: Events *inside* a channel scope with `h` tags (not `e`). Addressable channel descriptors (`kind:39000` metadata, `kind:39001`, `kind:39002` membership) carry the channel ID in `d` (`get_channels` reads `d` on `kind:39002`, excluding system channels unless requested; see [docs/nips/NIP-CL.md](docs/nips/NIP-CL.md)).
- **Agent operations, workflows & thread counters**: Put agent-facing operations in `buzz-cli` (`client.rs`), separate from `buzz-dev-mcp`. Keep `buzz-workflow` `evalexpr` conditions simple/testable. Update materialized `reply_count` and `descendant_count` on thread root events whenever inserting replies.
- Full pattern details: [docs/agent-reference/quality-gates-and-gotchas.md](docs/agent-reference/quality-gates-and-gotchas.md#key-patterns).

---

## Agent CLI (`buzz-cli`)

Build with `cargo build --release -p buzz-cli` (`./target/release/buzz`). Auth env vars (`BUZZ_RELAY_URL`, `BUZZ_PRIVATE_KEY`, `BUZZ_AUTH_TAG`) are auto-injected by `buzz-acp` into managed agents. `--format` is a **global** flag placed before the subcommand (`buzz --format compact channels list`, fallback `BUZZ_OUTPUT_FORMAT`). Exit codes: `0`=ok, `1`=input, `2`=network/relay, `3`=auth, `4`=other, `5`=NIP-33 LWW conflict. When working on `buzz-cli`, deep links (`buzz://message?...`), or `agent` output folding, read [docs/agent-reference/buzz-cli.md](docs/agent-reference/buzz-cli.md) and [crates/buzz-cli/TESTING.md](crates/buzz-cli/TESTING.md).

---

## Testing

- `just test-unit` (no infra) and `just test` (Postgres + Redis integration suite; E2E in `crates/buzz-test-client/tests/`).
- Desktop E2E: `cd desktop && pnpm test:e2e:smoke` (mock bridge) or `pnpm test:e2e:integration` (relay-backed). Always build E2E with `pnpm build:e2e`, never plain `pnpm run build`. See [TESTING.md](TESTING.md).

### PR Screenshots

Never use `buzz upload`, relay media URLs, or third-party image hosts for PR screenshots — always use `scripts/post-screenshots.sh` (and `scripts/check-pr-image-urls.sh` for hand-edited PR markdown). When capturing desktop/mobile screenshots or authoring Playwright screenshot specs (`just desktop-screenshot`, `waitForAnimations`, mock message injection, SHA distinctness gates), read [docs/agent-reference/testing-and-screenshots.md](docs/agent-reference/testing-and-screenshots.md).

---

## Common Gotchas

1. **Kind `39000` for channel metadata, not `41`** — all kinds live in `buzz-core/src/kind.rs`.
2. **Relay queries must specify `kinds`** — omitting `kinds` triggers the p-gate (`403`).
3. **`messages search` chooses its own supported kinds** — do not add `--kinds` to it.
4. **Worktrees: `cd` in the same command** — shell CWD does not persist across tool calls.
5. **Desktop crate excluded from root workspace** — run `cargo test --manifest-path desktop/src-tauri/Cargo.toml`.
6. **React render perf: `React.memo` requires all props reference-stable** — depend on `mutation.mutateAsync` (not `useMutation` result objects), cache derived collections via `useStableReference.ts`, and measure lag with DevTools closed.
7. **`pgschema` omits seed DML and some storage parameters** — `schema/tables/public/<table>.sql` holds only `CREATE TABLE`/`CREATE INDEX`; put unsupported invariants in `scripts/reconcile-schema-after-pgschema.sql` with a live assertion, and always run `./bin/pgschema apply` from repo root so `.pgschemaignore` protects runtime partitions.

Full gotcha details: [docs/agent-reference/quality-gates-and-gotchas.md](docs/agent-reference/quality-gates-and-gotchas.md).

---

## Desktop App

> **`desktop/` is deprecated (Buzz 0.X).** New desktop features belong in [block/buzz-app](https://github.com/block/buzz-app); edit `desktop/` here only for 0.X bugfixes or shared-crate compatibility, and never use it as a reference for `mobile/`.

Use rem-based Tailwind tokens (`text-base`, `text-sm`, `text-xs`, `text-message`, `text-2xs`, `text-3xs`), never hardcoded `px` or arbitrary `text-[...]` literals (`pnpm check:px-text` enforces this). When touching `desktop/`, read [docs/agent-reference/desktop-app.md](docs/agent-reference/desktop-app.md).

### Community Switching

`<AppReady key={communityKey} />` remounts React state on community switch, so every module-level singleton holding community-scoped data must register a reset in `resetCommunityState()` (`desktop/src/features/communities/useCommunityInit.ts`). Full contract: [docs/agent-reference/desktop-app.md](docs/agent-reference/desktop-app.md#community-switching).

---

## Mobile App (Flutter)

`mobile/` is current (Flutter + Riverpod + `flutter_hooks`, `lib/features/` isolated with imports only from `shared/`, `lib/shared/relay/nostr_models.dart` synced with `crates/buzz-core/src/kind.rs`). Never use `StatefulWidget` (use `HookConsumerWidget`/`ConsumerWidget`) or `print()` (`debugPrint()`/structured logging); use `context.colors`, `context.textTheme`, `Grid`, and `Radii`; enforce the **1200 lines/file** ceiling (`just file-size-check`) by splitting into `part` files rather than bumping limits. Run `just mobile-check`, `just mobile-test`, and `just mobile-dev` (worktree-isolated iOS debug identity). When working in `mobile/`, read [docs/agent-reference/mobile-app.md](docs/agent-reference/mobile-app.md).

### Testing Conventions

Write journey-first widget tests driving real widgets, notifiers, and coordinators (including failure/retry steps, semantics, and non-primary inputs), faking only external boundaries (`ProviderScope` overrides), extending existing journeys/tables before adding new tests, and proving every test fails when the guarded code breaks. Full conventions: [docs/agent-reference/mobile-app.md](docs/agent-reference/mobile-app.md#testing-conventions).

---

## See Also

- [CONTRIBUTING.md](CONTRIBUTING.md) — setup, code style, PR process, how to add event kinds / CLI subcommands / HTTP endpoints
- [TESTING.md](TESTING.md) — multi-agent E2E test guide
- [ARCHITECTURE.md](ARCHITECTURE.md) — system design and component relationships
- [RELEASING.md](RELEASING.md) — release process: `release-desktop`, `release-relay`, `scripts/mobile-release.sh`, candidate tags, internal builds
- [README.md](README.md) — project overview and quick start
- Surface & workflow references: [review-proven-rules.md](docs/agent-reference/review-proven-rules.md), [quality-gates-and-gotchas.md](docs/agent-reference/quality-gates-and-gotchas.md), [buzz-cli.md](docs/agent-reference/buzz-cli.md), [testing-and-screenshots.md](docs/agent-reference/testing-and-screenshots.md), [desktop-app.md](docs/agent-reference/desktop-app.md), [mobile-app.md](docs/agent-reference/mobile-app.md)

### Mention editor contract

Autocomplete inserts the registered full label + separator (only settlement advances the caret; respect internal spaces and `ArrowLeft`/click). Selected labels bind exact identity keys; ambiguous manual names must fail visibly without clearing drafts or fanning out across shared names ([docs/mention-editor.md](docs/mention-editor.md), [quality-gates-and-gotchas.md](docs/agent-reference/quality-gates-and-gotchas.md#mention-editor-contract)).
