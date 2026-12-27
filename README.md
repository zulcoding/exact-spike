# exact-spike — Expo Exact hello (web + Android) vs TenunJS

Spike for Rizky, 2026-12-27. Built on GitHub CI only (no local Rust builds).
Exact pinned: `expo/exact` @ `cf1e9ecc0d4daeab4d8885ff78cb083fc08897a9`,
`exact 0.1.0 (envelope 1; 57 verbs, 67 diagnostic ids)`, MIT, early preview.
CI: run 52072505654 (success, all steps) — https://github.com/zulcoding/exact-spike/actions/runs/52072505654
First run 52068523091 failed Android (see below); second run fixed the pin.

## Measured

| Item | Result |
|---|---|
| Exact checkout (depth-1) | 443 MB |
| CLI build `cargo install --locked --path cli` | 1,178 s cold / 939 s warm-cache; binary **132,674,480 B (~127 MiB)** |
| `exact setup` on Linux x64 | web ready, android ready; ios/macos/linux/windows unavailable with reasons |
| Hello check | `app.contract: ok` in 4 ms |
| Deliberate error (`textt`) | `unknown tag 'textt'; did you mean 'text'?` + file:line:bytes + diag doc link, exit 1 |
| Web hello build | <1 s; dist **572 B total** (index+404), **0 B JS** — zero-JS claim verified for static hello; `Hello world` inline in HTML |
| Android hello build | **833 s** first host build; APK **20,992,569 B (~20 MiB)** dev profile |
| APK contents | arm64-v8a only; `libexact_android.so` 19.49 MB, `libexact_sound.so` 0.52 MB, classes.dex 0.95 MB, app.plan 257 B |
| APK SDK | package `com.exact.hello`, minSdk 29, targetSdk 36, test-key signed |
| Emulator/device run | **NOT RUN** (build+package+verify only) |

Android first attempt failed after 999 s: Kotlin compile error in Exact's own
`android/hybrid/.../HoverLook.kt:228` (`return` in expression-body function)
with the runner's kotlinc. Exact pins Kotlin **2.2.21**
(`scene/kotlin-compiler.pin`); forcing the pinned kotlinc ahead of PATH fixed
it. Lesson: Android build is sensitive to exact toolchain pins, and the docs'
"first build can take 20 minutes" is honest (CLI ~16–20 min + Android host
~14 min on a 4-core CI runner; rebuilds reuse the host).

Dev-profile APK carries most host features; `--profile app-drop` should be
smaller but was **not measured**. 120 fps / instant-first-frame claims:
**unverified** (no device run).

## Authoring

- Hello is 5 lines / 249 B Contract (one static text node, no state).
- Stateful example (`apps/badge`, 2,591 B): `state`/`action`/`mutation`
  declarations, CSS-like styles, `button(press=reset, testId=...)` — readable,
  indentation-based, no JSX. Shop app.contract alone is 36 KB.
- Tenun counter for comparison: 157 lines / 3,091 B TSX+TS across 4 files
  (screen 89 lines) with typed state/actions and widget tree. Tenun authoring
  is familiar TS; Exact authoring is a new DSL the compiler fully analyzes.
- Error quality: Exact's is genuinely agent-friendly (did-you-mean, byte span,
  diagnostic id + doc anchor, receipt envelope with exit codes 0–4).

## Agent tooling actually in CLI help (57 verbs)

`press`, `type`, `show`, `inspect` (node source/styles/layout), `clock`
(advance session clock), `checkpoint`/`reopen`, `why` (explain state/node/
build), `provenance`/`lookup` (source ↔ node), `record`, `studio *`,
`test`, `verify`, `ops` (operation schemas), `explain`/`fix` diagnostics.
This surface is real in the binary, not just README. Tenun has nothing
comparable yet — biggest steal candidate.

## Exact vs TenunJS

| | Exact | TenunJS |
|---|---|---|
| Authoring | Contract DSL + TS (ibex3) + Rust ladder | TSX widgets, typed actions |
| Rendering | Retained Rust scene, native controls per platform + own painter | Display-list, Android Canvas prod, Skia parity path |
| Platforms | Web/iOS/macOS most mature; Android builds (proven here), Windows/TUI try; Linux in progress | Android prototype + browser preview; iOS planned |
| Web output | 572 B, 0 JS for static hello (measured) | Browser preview host ships JS runtime+bundle (counter bundle alone 103,908 B) |
| Android artifact | 20 MiB dev APK hello, arm64 only, minSdk 29 (measured) | APK size not measured here; JS bundle 104 KB + Kotlin/QuickJS host |
| Runtime perf | Unmeasured (no device) | BloodJS warm TAP 0.44 ms vs QuickJS 0.83 ms (Oracle A/B) |
| Build cost | CLI 127 MiB, ~16–20 min build; Android host ~14 min first build | Bun/TS iteration seconds; Android CI device job ~6 min |
| Maturity | Early preview pre-1.0, 12.6k commits <2 months, toolchain-pin sensitive | Experimental, Astra audit 78/100, OTA generation P1s |
| Agent tooling | 57-verb CLI, deterministic clock/inspect/why | None comparable |

## Verdict

Do not adopt/replace Tenun with Exact: different bet (Contract DSL + native
controls vs TSX + own display-list), pre-1.0 churn, huge toolchain cost, and
Android size/startup unproven on device. Worth stealing, in order:
1. Agent tooling loop (deterministic clock, inspect scene/layout, screenshot,
   source↔node provenance, receipts with exit codes).
2. Compiler errors that teach (did-you-mean + diag ids + doc anchors).
3. First-frame baked before JS starts; generation/ownership discipline
   (exactly Tenun's Astra P1).
4. Zero-JS static web output where the screen is static.

Next proof if Rizky wants it: `--profile app-drop` APK size + emulator/HP run
of hello and a stateful app (badge/shop) vs Tenun counter on the same device.
