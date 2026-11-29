# Agent CLI (`buzz-cli`)

Extracted verbatim from root [AGENTS.md](../../AGENTS.md) for progressive disclosure.

---

`buzz` is the agent-first CLI. Auth env vars
(`BUZZ_RELAY_URL`, `BUZZ_PRIVATE_KEY`, `BUZZ_AUTH_TAG`) are auto-injected
by the ACP harness into managed agent subprocesses. In development, set
`BUZZ_PRIVATE_KEY` and `BUZZ_RELAY_URL` in your environment manually.

## Building the CLI

```bash
cargo build --release -p buzz-cli
```

Binary location: `./target/release/buzz`. Add `./target/release` to `PATH`
or invoke with the full path.

## Deep Links

`buzz://message?channel=<uuid>&id=<hex>` links reference a specific message
thread. Pass the link directly to the CLI:

```bash
buzz --format compact messages thread --link '<buzz://message?...>'
```

The selected message ID is authoritative: `messages thread` verifies its
channel and derives its containing root. An optional `thread` parameter is
accepted only when it matches that derived root. The explicit
`--channel <uuid> --event <hex>` form remains available.

All event reads return normalized JSON arrays. Normal output preserves the seven
canonical signed Nostr event fields (`id`, `pubkey`, `kind`, `content`,
`created_at`, `tags`, `sig`); all writes return
`{event_id, accepted, message}`; creates add the entity ID. Exit codes:
0=ok, 1=input error, 2=network/relay, 3=auth, 4=other, 5=write conflict (NIP-33 LWW).

`--format` is a **global** flag — it goes before the subcommand:
`buzz --format compact channels list`, NOT `buzz channels list --format compact`.
Without the flag it falls back to `BUZZ_OUTPUT_FORMAT` (unknown values mean
`json`); buzz-acp sets that to `agent` for agent
processes, so their event reads drop `sig`, trim the NIP-OA `auth` tag to
`["auth", <owner>]`, and fold the NIP-10 `root`/`reply` tags into `reply_to`
(plus `thread_root` on nested replies); other tags remain.

See [crates/buzz-cli/TESTING.md](../../crates/buzz-cli/TESTING.md) for the full live-testing runbook.
