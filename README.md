# Replier

Android app that helps reply to WhatsApp and Instagram notifications. Built with Flutter (Dart) and native Android (Kotlin).

## What it does

- Reads incoming message notifications through Android Notification Access.
- Sends replies through the notification's inline reply action. It has no Accessibility service.
- Keyword rules (exact or contains match) with contact filters, schedule, daily limits and reply delay.
- Optional AI replies through Groq, Google Gemini or Cloudflare Workers AI (you add your own key in Settings), or an on-device Llama 3.2 1B / Qwen 2.5 1.5B model.
- Confirm Before Reply: each reply waits for your OK. No answer in 15 seconds cancels it.
- Logs, chat to test replies, notes and reminders.

## Build

Needs Flutter and Java 17.

```bash
flutter pub get
flutter analyze --no-fatal-infos
flutter test
flutter build apk --release --target-platform android-arm64
```

Release signing reads `REPLIER_KEYSTORE_PASSWORD`, `REPLIER_KEY_ALIAS` and `REPLIER_KEY_PASSWORD` from Gradle properties. Use your own keystore. No keys or tokens are stored in this repository.

## Notes

Replier only sees notifications, not a full inbox. A muted chat or a notification without an inline reply cannot be answered. Try it with Confirm Before Reply on and a test contact.
