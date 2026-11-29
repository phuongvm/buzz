# Mobile App (`mobile/` — Flutter) Reference

Extracted verbatim from root [AGENTS.md](../../AGENTS.md) for progressive disclosure.

---

## Mobile App (Flutter)

The mobile app lives in `mobile/` — a Flutter app using Riverpod + Hooks.

The mobile app is current. Do not use the legacy `desktop/` app as an
implementation or design reference for it: `desktop/` will soon be superseded
by [block/buzz-app](https://github.com/block/buzz-app). This does not relax
cross-client wire compatibility: mobile must keep reading and writing the same
event payloads as other clients (for example the `channel-sort` NIP-78 payload,
which buzz-app also uses), even where a payload is documented only in code.

### Architecture

- **State management:** Riverpod + `flutter_hooks` (`HookConsumerWidget`)
- **Theme:** Catppuccin Latte (light) / Macchiato (dark)
- **Features:** Isolated under `lib/features/`, shared code in `lib/shared/`
- **Nostr models:** `lib/shared/relay/nostr_models.dart` — event kinds must
  stay in sync with `crates/buzz-core/src/kind.rs`

### Rules

- **NEVER use `StatefulWidget`** — favor Riverpod for state and always use
  `HookConsumerWidget` or `ConsumerWidget` with `flutter_hooks` for local state.
- Agents may build and run the Flutter app when it materially helps implement,
  debug, or validate mobile changes. Prefer the smallest relevant command and
  reuse an already-running simulator/emulator and the app's configured staging
  or production community when that is sufficient. Do not start or rebuild
  local relay services unless the task specifically requires relay-side or
  isolated integration behavior.
- For iOS runtime validation, prefer `just mobile-dev`; it applies the
  worktree-specific debug identity and runs `flutter run`. Direct `flutter run`
  or IDE workflows are also allowed. Use `just mobile-build-android` only when
  an APK build is relevant to the task.
- Do not rebuild, reinstall, or relaunch merely for ceremony. Preserve Flutter's
  incremental build cache and use hot reload/restart where appropriate. Use
  `flutter clean` only when stale build artifacts are a credible cause. Run
  `flutter upgrade` only when the task explicitly requires a toolchain change.
- For user-visible or integration changes, exercise the affected workflow in a
  real app when practical and report the device/simulator, connected community,
  and workflow actually tested.
- **Do NOT use `print()`** — use `debugPrint()` or structured logging.
- Prefer `context.colors` and `context.textTheme` (via theme extensions)
  over raw `Theme.of(context)` calls.
- **Keep widgets small and composable.** One public widget per file; push
  private sub-widgets (`_Foo`) into sibling `part` files under a
  `<page>/` folder rather than growing the page file. Mobile's hard ceiling is
  **1200 lines/file**, enforced with the other surface-specific limits by the
  repository-level `just file-size-check` gate (`just check`, CI, and every
  pre-push). If an individual file trips the guard, **split the file — never
  bump a surface limit or add an override merely to admit that file.**
  Deliberate repository-wide policy revisions must update the enforced rules,
  tests, and guidance together.
- Feature modules must not import from other feature modules — only from
  `shared/`.
- Use `Grid` tokens for spacing, `Radii` for border radius.

### Quality Checks

```bash
cd mobile
dart format --output=none --set-exit-if-changed .
flutter analyze
flutter test
```

Or from repo root: `just mobile-fmt` (auto-fix), `just mobile-check` (lint + fmt check), `just mobile-test` (tests).

To run the app locally with a worktree-specific debug identity and a
started or reused iOS Simulator:

```bash
just mobile-dev
```

This runs `flutter run` against the app's configured community; it does not
start Docker or local relay services.

When run from a git worktree, `just mobile-dev` (and `just
mobile-build-android`) give the debug build a per-worktree app identifier
(keyed to the worktree directory name) and a branch-labelled app name via
`scripts/mobile-worktree-overrides.sh`, so builds from multiple worktrees
install side by side. Release builds are unaffected. `just mobile-clean`
removes stale worktree-suffixed installs from simulators/emulators. See
[mobile/README.md](../../mobile/README.md) for direct Xcode / Android Studio
usage.

### Testing Conventions

Favor a few functional tests over many small ones. Every test is code we
maintain, so each one must protect a distinct user outcome or invariant.

- **Start with journeys.** For each user-visible flow, write one widget test
  that drives it through real widgets, notifiers and coordinators. Assert what
  the user sees and what is durably saved, not internal stages or call counts.
  Where Flutter can observe it, include semantics and non-primary input in the
  journey: screen-reader labels and actions, keyboard, alternate gestures, text
  scale and reduced motion.
- **Put failure paths inside the journey.** Retry, cancel, resume and a second
  request arriving midway are steps of a journey, not separate tests.
- **Fake only external boundaries:** network, relay, OS, browser and storage.
  Keep the flow's own notifiers and coordinators real. Override boundary
  providers with `ProviderScope(overrides: [...])`, using
  `WidgetHelpers.testable()` or a custom `ProviderScope` + `MaterialApp`.
- **Use focused tests only for what a journey can't enumerate or observe.**
  That means security and data-loss invariants, protocol or crypto vectors,
  pure functions with many input combinations, and accessibility or platform
  behavior owned by native code that a widget journey can't observe, such as
  VoiceOver stops and traits, Dynamic Type layout and reduced motion in native
  views. Make them table-driven where cases repeat.
- **Extend before adding.** When a review finds a defect, add a step to an
  existing journey or a row to an existing table. Don't add a new test per
  finding. When a Review-Proven Rule says to test each path, cover the paths
  as journey steps or table rows.
- **Delete what a journey covers.** Remove a lower-level test once a journey
  demonstrably catches the same failures; passing through the same path is not
  enough. Keep distinct safety, interop, accessibility and native-platform
  invariants.
- **Prove it can fail.** Break the production code a test guards once and
  confirm the test fails. A test that only exercises a fake protects nothing.
