# JARVIS Android

A starter Android Studio project for a personal voice assistant. It includes:
- Tap-to-talk speech recognition (English India / Malayalam India / automatic language mode)
- Spoken responses using Android Text-to-Speech; it prefers an available male voice, but the installed TTS engine decides which voices are available
- Local commands for time/date, opening YouTube/Chrome/WhatsApp, web search, phone dialer and SMS composer
- Optional OpenAI-compatible chat completions connection configured in the app's Settings

## Build the app

1. Install Android Studio (current stable) and Android SDK Platform 35.
2. Open this `JARVIS-Android` folder in Android Studio.
3. Allow Gradle sync to finish. Use JDK 17 if prompted.
4. Connect an Android phone with USB debugging enabled, or create an emulator.
5. Press **Run** to install the app.

To create an APK: **Build → Build Bundle(s) / APK(s) → Build APK(s)**. Android Studio will show the output location.

## First launch

- Allow microphone permission.
- Tap **TAP TO TALK** and speak.
- Open the gear icon to configure an API endpoint, model and API key for open-ended AI answers. The default endpoint is the OpenAI Chat Completions endpoint and the default model field is `gpt-4o-mini`; use a model actually available to your API account.
- API keys are stored in this app's private preferences on the device. For a production app, move API calls behind your own secure backend rather than shipping a long-lived key in a client app.

## Notes / limitations

- This is a tap-to-talk assistant, not an always-listening wake-word service.
- Male voice selection is best-effort. Android must have a compatible male English/Malayalam TTS voice installed; otherwise the system's default voice is used.
- Speech recognition and Malayalam voice quality depend on the speech/TTS services installed on the phone and may require internet.
- The included Kotlin file was supplied by the user and is placed into a complete starter Android Studio project. This environment has not run an Android SDK build, so compile/install success is not verified here.
