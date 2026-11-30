**English** | [简体中文](README_ZH.md)

# VoiceMode Kit for Flutter 🎙️

The full-screen voice-assistant experience for Flutter — breathing orb, live waveform, live transcript, 5-state machine — with a swappable `VoiceEngine` adapter and a scripted mock engine. Zero third-party dependencies.

**[Buy on Gumroad — $2.90](https://stephencolor.gumroad.com/l/flutter-voice-mode-kit)** · **[Buy on Codester — $15](https://www.codester.com/items/76671/voicemode-flutter-voice-assistant-ui-kit)**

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

- **70 tests, 8 test files — all passing**; `flutter analyze`: 0 issues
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

- Gumroad: https://stephencolor.gumroad.com/l/flutter-voice-mode-kit
- Codester: https://www.codester.com/items/76671/voicemode-flutter-voice-assistant-ui-kit
- Store: https://stephencolor.gumroad.com
- Previous kit: [flutter-ai-starter-kit](https://stephencolor.gumroad.com/l/flutter-ai-starter-kit)
