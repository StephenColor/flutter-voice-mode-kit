**English** | [简体中文](README_ZH.md)

# VoiceMode Kit for Flutter 🎙️

> ### 🎮 [Try the interactive live demo →](https://stephencolor.github.io/flutter-ai-starter-kit/#voicemode)
>
> A clickable HTML recreation of one full voice turn — tap the mic, follow idle → listening → thinking → speaking. No install, no signup: the AI chat and kanban demos are on the same page, together with all ten kits.

The full-screen voice-assistant experience for Flutter — breathing orb, live waveform, live transcript, 5-state machine — with a swappable `VoiceEngine` adapter and a scripted mock engine. Zero third-party dependencies.

**[Buy on Gumroad — $1.90](https://stephencolor.gumroad.com/l/flutter-voice-mode-kit?utm_source=github&utm_medium=repo&utm_campaign=flutter-voice-mode-kit)** · **[Buy on Codester — $15](https://www.codester.com/items/76671/voicemode-flutter-voice-assistant-ui-kit)**

> This repository is the product page: README, commercial licence and screenshots.
> The full Flutter source is sold as a paid kit.

---

## Screens

All seven screens ship in the kit — home, permission primer, listening, thinking, speaking, history, settings.

![VoiceMode Kit for Flutter — every screen](showcase/7-screens-overview.png)

One voice turn, end to end (tap → listening ripples → thinking orbit → speaking blob → reply in the transcript):

![One voice turn, end to end](showcase/demo-voice-turn.gif)

| Listening | Thinking | Speaking |
| --- | --- | --- |
| ![Listening](showcase/screen-3-listening.png) | ![Thinking](showcase/screen-4-thinking.png) | ![Speaking](showcase/screen-5-speaking.png) |

| Permission primer | Session history | Voice settings |
| --- | --- | --- |
| ![Permission primer](showcase/screen-2-primer.png) | ![Session history](showcase/screen-6-history.png) | ![Voice settings](showcase/screen-7-settings.png) |

## What's in the box

| Piece | What it does |
| --- | --- |
| `BreathingOrb` | Per-state orb motion: idle breathing, listening ripples, processing orbit, speaking voice blob, error pulse |
| `WaveformBars` | Amplitude history painter, bars + mirrored styles |
| `MicButton` | Tap-to-toggle **and** hold-to-talk, pointer-cancel safe, accidental-tap rejection |
| `TranscriptView` | Partial results dimmed → final, auto-scroll that yields to user scroll |
| `VoiceController` | ChangeNotifier folding engine events into the 5-state machine |
| `VoiceEngine` | Abstract adapter: plug `speech_to_text`, Whisper, or any TTS without touching widgets |
| `MockVoiceEngine` | Scripted conversation with realistic partials & latency — runs offline |
| `PermissionPrimerScreen` | Pre-prompt explainer, routes to typing fallback on denial |
| `SessionHistoryScreen` | Committed sessions, swipe-to-delete with undo |
| `VoiceSettingsScreen` | Voice picker, speech rate, haptics, waveform style |

## Quick start

```bash
flutter create my_app
cd my_app
# drop the lib/ folder in, then:
flutter run   # demo app wired to MockVoiceEngine — no keys, no setup
```

```dart
import 'package:flutter_voice_mode_kit/voice_mode.dart';

final controller = VoiceController(engine: MockVoiceEngine());

Navigator.of(context).push(MaterialPageRoute(
  builder: (_) => PermissionPrimerScreen(controller: controller),
));

// Later, in production:
final controller = VoiceController(engine: MySpeechToTextEngine());
```

## Wiring real speech

Implement the adapter once — the UI never changes:

```dart
class MySpeechToTextEngine implements VoiceEngine {
  @override
  Stream<VoiceEvent> get events => _events.stream;   // emit the typed events

  @override
  Future<void> startListening() async {
    // speech_to_text.listen(onResult: …) → emit UserPartialEvent / UserFinalEvent
    // its sound-level stream → emit VoiceLevelEvent
  }

  @override
  Future<void> stopListening() async { /* … */ }

  @override
  Future<void> sendUserText(String text) async { /* … */ }

  @override
  Future<bool> requestPermission() async { /* … */ }

  @override
  void dispose() { /* … */ }
}
```

The README of the download ships the full recipe, including a `shared_preferences` snippet for persisting `VoiceSettings`.

## Quality bar

- **80 tests, 8 test files — all passing**; `flutter analyze`: 0 issues
- Zero third-party dependencies (`flutter_lints` is a dev dependency only)
- RepaintBoundary-wrapped painters, one AnimationController per orb
- Reduced-motion support (`MediaQuery.disableAnimations`)
- Semantics labels throughout
- No overflow at 320 px or landscape
- Light + dark presets via `ThemeExtension`

## Requirements

- Flutter 3.35 → 3.50+ (uses `RadioGroup` and `Color.withValues`) / Dart 3.9+
- The demo runs on every platform Flutter paints; real speech depends on the engine you plug in

## License

Commercial license: build and sell unlimited apps with it; don't resell the kit itself. See `LICENSE-COMMERCIAL.md` in the download.

## Links

- Gumroad: https://stephencolor.gumroad.com/l/flutter-voice-mode-kit?utm_source=github&utm_medium=repo&utm_campaign=flutter-voice-mode-kit
- Codester: https://www.codester.com/items/76671/voicemode-flutter-voice-assistant-ui-kit
- Store: https://stephencolor.gumroad.com?utm_source=github&utm_medium=repo&utm_campaign=flutter-voice-mode-kit
- Previous kit: [flutter-ai-starter-kit](https://stephencolor.gumroad.com/l/flutter-ai-starter-kit?utm_source=github&utm_medium=repo&utm_campaign=flutter-voice-mode-kit)

## Verified Tests & Fixed-Bug Log

- **Test suite — 80 tests: 80 passed, 0 skipped, 0 failing.** `flutter analyze`: 0 issues.
- **Real bugs found after the suite was green: 5** — state machine · lifecycle · text scaling.
- **From the bug log (quoted from the audit record):**

> Tapping the mic to stop mid-transcript left the controller permanently in “processing”; leaving the voice screen never stopped the engine, so the previous reply kept filling the next session.

Counts match the [2026 archive](https://stephencolor.github.io/ios-flutter-2026-archive/) snapshot: 1,731 tests and 20 real bugs across the ten Flutter kits (December 2026 audit).

## Known Limitations / Out of Scope

- **This repository is the showcase, not the product.** README, licence and screenshots live here; the full source (`lib/` and its 80-test suite) is the commercial package. No `.dart` files live here.
- **Stack and requirements:** Flutter 3.35+ (verified on 3.50; the kit uses `RadioGroup` and `Color.withValues`), Dart 3.9+; zero third-party dependencies (`flutter_lints` is a dev dependency only).
- **The demo is offline and scripted.** `MockVoiceEngine` plays a fixed conversation with simulated partials and latency; there is no microphone, network or API key in the demo.
- **Real speech is yours to wire.** The kit is the interaction layer: implement `VoiceEngine` (for example `speech_to_text`, Whisper or a TTS service) and `requestPermission()`; the widgets stay unchanged. No audio is persisted or uploaded — recording, storage and cleanup stay in your engine.
- **The test suite drives `MockVoiceEngine`**; a real recogniser is only exercised through the adapter you write.
- **No `android/` or `ios/` folders**; the quick start creates an app with `flutter create` and drops `lib/` in.

## Before You Buy (FAQ)

**What is in the ZIP, and can I try it before buying?**
The Gumroad ZIP carries the full Flutter source (`lib/`), the 80-test suite, `CHANGELOG.md`, the README and the commercial licence. Before buying, [try the clickable demo](https://stephencolor.github.io/flutter-ai-starter-kit/#voicemode): one full voice turn — idle → listening → thinking → speaking — in HTML, no install.

**What licence do I get, and can I use it in client work?**
Commercial licence, one-time purchase: build and sell unlimited apps with it; modification and closed-source distribution allowed, no resale of the kit itself. Full terms: `LICENSE-COMMERCIAL.md`.

**What about refunds, payment methods and the bundle?**
30-day money-back guarantee — reply to your Gumroad receipt. Gumroad checkout accepts card payments; PayPal is not offered at checkout. Or get all ten Flutter kits for **$14.90** in the [Flutter Production Suite bundle](https://stephencolor.gumroad.com/l/flutter-production-suite?utm_source=github&utm_medium=repo&utm_campaign=flutter-voice-mode-kit) (vs $19.00 bought one at a time).

---

## The Flutter Production Suite

Ten zero-dependency Flutter kits, 1,731 tests between them. This one is part of the series — the
[10-in-1 bundle](https://stephencolor.gumroad.com/l/flutter-production-suite?utm_source=github&utm_medium=repo&utm_campaign=flutter-voice-mode-kit) is all ten for **$14.90**, against $19.00 bought one at a time.

<p align="center">
  <a href="https://stephencolor.gumroad.com/l/flutter-production-suite?utm_source=github&utm_medium=repo&utm_campaign=flutter-voice-mode-kit">
    <img src="showcase/series-cover-1280x720.png" alt="The ten kits of the Flutter Production Suite" width="880">
  </a>
</p>

| # | Kit | What it does |
|---|-----|--------------|
| 01 | [AI Starter Kit](https://github.com/StephenColor/flutter-ai-starter-kit) | streaming AI chat plus the subscription paywall behind it |
| 02 | **VoiceMode Kit** *(this kit)* | full-screen voice assistant: waveform, states and barge-in |
| 03 | [StreamKit](https://github.com/StephenColor/flutter-streaming-markdown-kit) | streamed Markdown chat UI with code blocks and tool-call cards |
| 04 | [PaywallFlow Kit](https://github.com/StephenColor/flutter-paywall-flow-kit) | six paywall and trial-funnel layouts on one purchase machine |
| 05 | [SyncSpool Kit](https://github.com/StephenColor/flutter-syncspool-kit) | offline-first sync queue and the sync-status UI for it |
| 06 | [FirstRun Kit](https://github.com/StephenColor/flutter-firstrun-kit) | first-run onboarding, permission priming and a spotlight tour |
| 07 | [FormCraft Kit](https://github.com/StephenColor/flutter-formcraft-kit) | multi-step forms: async validation, branching and draft resume |
| 08 | [PaletteKit](https://github.com/StephenColor/flutter-palette-kit) | command palette with fuzzy, ranked, faceted search |
| 09 | [SlotForge Kit](https://github.com/StephenColor/flutter-slotforge-kit) | booking slots, agenda and time-zone-safe wall-clock time |
| 10 | [BoardForge Kit](https://github.com/StephenColor/flutter-boardforge-kit) | kanban engine: fractional rank keys, WIP limits, batch undo |

The licence in each repository is the same one: use it in unlimited apps, modify it, ship it closed
source. Bundle buyers get the same ten packages, with a bundle README and a manifest listing every
kit's version and test count.
