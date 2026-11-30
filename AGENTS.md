# Flick — Agent Guide

A minimal macOS menu-bar translator. Select text anywhere, a translate button
appears next to the cursor, click it to see the result. All translation runs
through an OpenAI-compatible API; the manual panel (Translate…) adds a
target-language picker.

Target: **macOS 26+**, Swift 5 language mode (forced via `Package.swift`'s
`swift-tools-version: 6.2` + `swiftLanguageMode(.v5)`), SwiftPM only — no Xcode
project.
License: **GPL-3.0**. Repo: `https://github.com/cheriL/flick`.

## Build & run

- **Always use `./scripts/build-app.sh`** to produce `.build/Flick.app`. It
  copies the binary into `Contents/MacOS/`, drops `Resources/Info.plist`,
  and uses the Homebrew Swift toolchain (`/opt/homebrew/opt/swift/bin`) —
  the CommandLineTools-only `/usr/bin/swift` produces `SWBBuildService`
  dyld errors. Bare `swift build` does **not** produce a working app.
- `./scripts/build-dmg.sh` packages the `.app` into `.build/Flick-<version>.dmg`
  via `create-dmg` (`brew install create-dmg`). Tag-driven version comes
  from `git describe --tags --always --dirty`, falling back to `dev`.
- Do **not** run `swift test` with `/usr/bin/swift` — same `SWBBuildService`
  issue. Use the Homebrew toolchain on `PATH`.

## TCC restart workflow (Accessibility)

macOS caches TCC (Transparency, Consent, and Control) state per process. After
**any** rebuild that touches AX code paths (`Sources/Flick/Capture/*`,
`TextSelectionMonitor`, `AXUIElement+Selection`), the new binary will
inherit stale Accessibility state and behavior will look unchanged.

Before re-launching during debugging, **explicitly tell the user**:

> Please go to **System Settings → Privacy & Security → Accessibility**,
> remove Flick, then say "done." I won't start the app until then.

Do not auto-launch first. This is a recorded project constraint.

The Automation (Apple Events) grant for Chrome survives rebuilds (macOS 26.6), so
the first Chrome capture only prompts when the grant is missing; `tccutil reset
AppleEvents com.cheriL.flick` re-tests the prompt.

## Known pitfalls

These are real bugs / design constraints future work has hit. Refer to them
before chasing behaviour that has a known cause.

- **Base URL carries the version prefix (`…/v1`).** The endpoint builder
  appends only `/chat/completions` (see `Provider.endpoint(forBaseURL:)`),
  so a Base URL without `/v1` hits the host root and 404s. This is the
  OpenAI-SDK convention by design — don't reintroduce auto-appending `/v1`.

- **SwiftUI `.textSelection(.enabled)` is unreliable on macOS 26.** After the
  view is re-inserted or window focus moves, click hit-testing silently dies.
  Back read-only selectable text with `NSTextView` — see `SelectableText` in
  `UI/SelectableText.swift`.

- **Hover tooltips don't render inside `NSHostingView` on macOS 26.** Both
  SwiftUI `.help()` and AppKit `toolTip` silently no-op on hosted views.
  Don't add them; if a hint is genuinely needed, render it inline.

- **Multi-display anchoring.** Never use `NSScreen.main` to pick the
  panel's display rect. Flick is a menu-bar accessory and never becomes
  key, so `NSScreen.main` always resolves to the primary (built-in)
  display regardless of where the user is working. A panel anchored
  near a cursor on a secondary display will be **clamped onto the
  primary one** and rendered where the user isn't looking. Use
  `PanelPositioning.screenFrame(for:in:fallback:)` (it picks the screen
  containing the cursor and snaps to the nearest on dead zones).

- **WeChat, Feishu, and many Electron apps don't expose selection to
  Accessibility.** Their AX trees either skip text nodes entirely
  (Feishu has ~6 descendants, none text), or the focused element stays
  on the input box while the highlighted text lives in a sibling
  subtree AX never reaches (WeChat). No amount of tree walking fixes
  this — these apps don't follow macOS Accessibility conventions.
  **Flick does not translate inside these apps.** Selection-based
  translation requires an AX-visible frontmost app; if the user needs
  to translate WeChat/Feishu text, they should paste it into Chrome
  (which is AX-visible) or a different tool.

- **Chromium / Electron apps need `--force-renderer-accessibility` at startup.**
  Chromium only builds the AX tree for web content when the flag is set when the
  process launches. macOS's `AXManualAccessibility` attribute is honoured by
  WebKit (Safari) but ignored by Chromium at runtime — `AXUIElementSetAttributeValue`
  succeeds without error yet does not retroactively build the tree.
  `scripts/start-chrome.sh` and the settings "General → Chrome AX Mode" button
  launch Chrome with the flag.
  Chrome itself no longer needs the flag: when frontmost, `RoutedSelectionProvider`
  reads the active tab's selection via Chrome's `execute javascript` Apple Event,
  addressed to the frontmost Chrome pid (`ChromeSelectionReader.swift`,
  background-poll + cached). Don't switch back to `tell application "Google Chrome"`:
  that resolves by bundle id, so a second Chrome process (a headless instance with
  `--user-data-dir`, say) answers instead and reports `jsDisabled`. Needs Chrome's
  one-time "Allow JavaScript from Apple Events" setting plus the Automation prompt.
  The flag path stays as fallback (setting off / permission denied) and for other
  Chromium/Electron apps. Flick's own logs: `/usr/bin/log show --last 1h --predicate
  'subsystem == "com.cheriL.flick"'` (zsh's `log` is a builtin).

- **`for _ in 0..<maxDepth` around a queue pop is a bug, not a depth
  limit.** It caps the number of *iterations* (and so nodes examined),
  not the depth. A child layer with hundreds of nodes will only be
  sampled and the rest dropped. Use an explicit node/iteration budget;
  the capped BFS helpers in `AXUIElement+Selection.swift` (`findRole`,
  `selectedTextViaRange`) treat the loop bound as one.

- **NSComboBox's target/action races the value commit.** The action fires with
  the pre-pick `stringValue` (or not at all inside NSHostingView), so picking
  from the dropdown silently saves the old value. Sync via the
  `comboBoxSelectionDidChange` delegate + `indexOfSelectedItem` instead — see
  `PresetComboBox` in `AISettingsView.swift`.

- **Re-install event monitors on every show, not once at init.** Panel
  controllers tear down their ESC / outside-click monitors in `dismiss` /
  `hide`, so a controller that only installs at init loses its dismissal
  paths after the first close. Every `show` path calls `installMonitors()`
  (it stops existing monitors first, so it's idempotent) — see
  `FloatingPanelController`, `MenuPanelController`, `TranslatePanelController`.

- **NSPanel's default `canBecomeKey` is false.** Subclass and override to
  return `true` — `NSApp.activate` + `makeKeyAndOrderFront` alone isn't
  enough in an `LSUIElement` app. See `TranslatePanelController.KeyablePanel`.

- **NSTextView's field editor hides first-responder state.** AppKit
  inserts an `NSText` between window and view, so
  `window.firstResponder === textView` is always false. Subclass and
  override `becomeFirstResponder` / `resignFirstResponder` to observe
  focus reliably.

## Project layout

```
Sources/Flick/
  App.swift, AppDelegate.swift          # entry, lifecycle
  Capture/                              # text-selection via Accessibility API
    TextSelectionMonitor.swift
    AXUIElement+Selection.swift
    ChromeSelectionReader.swift         # Chrome selection via PID-addressed Apple Event (background poll)
    RoutedSelectionProvider.swift       # frontmost-app routing: Chrome → Apple Event, rest → AX
  UI/                                   # SwiftUI surfaces
    FloatingPanelController.swift       # near-cursor panel host
    SelectableText.swift                # NSTextView-backed selectable text (macOS 26 pitfall)
    TriggerButtonView.swift             # palette-style translate button
    PanelPositioning.swift              # cursor-to-screen anchoring
    PanelTransitions.swift              # shared panel fade/scale show-hide
    ResultWindowView.swift              # loading/success/failure content
    TranslatePanelController.swift      # menu-bar manual-translate panel host
    TranslatePanelContent.swift         # SwiftUI view for the manual panel
  Translation/
    Provider.swift                      # openai-only: endpoint, request, response parsing
    OpenAICompatibleService.swift       # OpenAI-compatible HTTP API
    TranslationService.swift            # protocol + TranslationResult / TranslationError
  Settings/                             # AISettingsView, AutoStart
  MenuBar/                              # MenuBarController, MenuBarContent,
                                         # MenuPanelController, SelectionToggleRow
                                         # MenuPanelController owns the NSStatusItem
                                         # popup panel (own NSPanel + frosted bg).
  Config/ConfigStore.swift              # UserDefaults-backed config
  Models/AIConfig.swift                 # API key, base URL, model name
Tests/FlickTests/                       # swift-testing (NOT XCTest)
Resources/Info.plist
scripts/build-app.sh, build-dmg.sh, start-chrome.sh
.github/workflows/release.yml
```

View hosting (view → host controller; the host often lives in a different
directory than the view, so don't grep only the view's own folder):

- `AISettingsView` → `AISettingsWindow` (`MenuBar/MenuBarContent.swift`) —
  standalone `NSWindow`, one instance reused across opens
- `MenuBarContent` → `MenuPanelController` (`MenuBar/MenuPanelController.swift`) —
  status-item popup `NSPanel`
- `TranslatePanelContent` → `TranslatePanelController` (`UI/TranslatePanelController.swift`)
- `TriggerButtonView` / `ResultWindowView` → `FloatingPanelController`
  (`UI/FloatingPanelController.swift`) — near-cursor panel

## Hard constraints (do not violate without an explicit ask)

- **OpenAI-compatible API only.** Claude/Anthropic was removed earlier and
  must not be reintroduced as a provider. Apple Translation was removed too —
  `Provider` is `openai`-only. `OpenAICompatibleService` is the single AI
  translation entry point.
- **UI copy is English-only.** The one exception is the manual panel's
  target-language picker, which lists endonyms (简体中文, 日本語, 한국어,
  Français) — don't translate those entries or re-localize the rest of the UI.

- **API key is stored in plain plist** (`AIConfig` via `ConfigStore`). The
  user has consciously accepted this trade-off; do not migrate to Keychain
  or add encryption unless asked.
- **ATS exception is intentional.** `NSAllowsArbitraryLoads = true` is in
  `Resources/Info.plist` so OpenAI-compatible endpoints over plain HTTP
  work. Don't tighten ATS without confirming the user is fine with breaking
  those endpoints.
- **Bundle ID is `com.cheriL.flick`.** Don't change it without coordinating
  with the user — it'll break the Accessibility TCC entry on existing
  installs.
- **No Xcode project.** `*.xcodeproj` is in `.gitignore` for a reason. The
  project is SwiftPM-only.
- **Bilingual README.** `README.md` (English) and `README.zh-CN.md` (Chinese)
  are kept structurally mirrored. Update both in the same commit. The
  Quick Start section was removed by user request — do not re-add it.

## Testing

- Test framework is **swift-testing** (`@Test`, `#expect`, `@Suite`), not
  XCTest. See `Tests/FlickTests/` for usage.
- For SwiftUI views, expose internal state via **computed-property test
  hooks** (e.g. `loadingIconName`, `failureIconName` on
  `ResultWindowView`) rather than walking the rendered view tree. The
  symbol name passed to `Image(systemName:)` is otherwise unobservable.
  Comment these hooks with `// MARK: - Test hooks` so their purpose is
  obvious to future readers.
- Tests run via `swift test` from the project root with the Homebrew
  toolchain on `PATH`.

## Release workflow

- `release.yml` triggers on `v*` tag push and `workflow_dispatch`. It runs
  `./scripts/build-app.sh`, `./scripts/build-dmg.sh`, then uploads the DMG
  to the GitHub release via `softprops/action-gh-release@v2`.
- DMG is **unsigned**. Gatekeeper reports quarantined downloads as
  "damaged"; users run `/usr/bin/xattr -cr /Applications/Flick.app`
  (full path — third-party `xattr` in PATH lacks `-r`). Both READMEs
  document this. Notarization is deferred until the project has a
  Developer ID. Don't add signing/notarization steps without the
  associated secrets.
- Branch protection on `master` does **not** block tag pushes — you can
  verify the workflow with a throwaway tag (`v0.1.2-test`) without merging.

## Git conventions

- Conventional commits: `feat:`, `fix:`, `docs:`, `refactor:`, `chore:`.
  Scope is optional but useful (e.g. `fix(ui): result panel — white bg`).
- Branch from `master`. Keep unrelated changes on separate branches.
- Before committing, read your diff. The user has trimmed README
  contents several times — don't silently re-add material they've removed.
- Before committing, audit `git diff` against the "Writing style" rule's
  reverse check (default no comment, no ghost comments, no "without X
  you'd get Y" failure modes).

## Writing style: short & current

The user wants both commit messages and source comments to stay terse and
focused on what the code is *now*.

- **Commit messages:** conventional-commits subject line + at most one short
  body line. Don't enumerate files, list every fix, or write a changelog —
  `git diff` carries that detail. Skip `Tests:` / `Behaviour:` breakdowns.
- **Code comments:** **default is no comment.** If reading the code tells
  you what it does, leave it alone — the compiler, type signature, and
  SDK docs already cover that. Add a comment only when the code itself
  *can't* say something the next reader needs:
  - *Why this branch / API / shape* over an obvious alternative
    (e.g. a non-obvious perf cliff, an SDK quirk, a hidden invariant)
  - *Why something that looks refactorable is left alone*
  - *A pointer* to an external spec, ticket, or commit when context is
    genuinely needed elsewhere (one line, max)

  Do **not** write:
  - Code-restating descriptions ("this does X", "X is required for Y")
  - "without X, you'd get Y" failure modes — git history has them
  - "ghost comments" narrating past failures or tombstones for
    deleted features

## When unsure

- If a change could affect TCC / Accessibility behavior, ask the user to
  re-grant permission and rebuild via the workflow above.
- If a change touches the OpenAI config storage, API surface, or the
  translation dispatch logic, mention it in the PR description (not the
  commit subject) so the user can review before merge.
- If a change adds a new build dependency, prefer keeping it to `brew`
  (which the script already uses) over adding a SwiftPM dependency.
