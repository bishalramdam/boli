# बोली

A Nepali voice, story and chat app for Android, written in
[रत्न](https://github.com/bishalramdam/ratna) with the
[रूप](https://github.com/bishalramdam/rup) UI framework. Every line of the
app is Nepali code. The same files also run in a window on a computer.

It uses the [Tarka API](https://tarka.rest) and HimalayaAI's Nepali models.

## Tabs

| Tab | What it does |
|---|---|
| **बोल** (speak) | Nepali text to speech with `himalaya-tts-115m`; answers are cached. Voice cloning from a recorded sample: the speaker's name and a consent check box go to the API with the sample. |
| **कथा** (story) | Children's stories from `himalaya-gemma-4-bf16`, read aloud automatically. |
| **कुराकानी** (chat) | Chat with streaming answers, a model picker (checked live through `/models`), a system prompt and settings, voice input (`whisper-nepali-medium`), photos of text (`glm-ocr-nepali`), files, and saved sessions. |

## Your API key

बोली asks for a Tarka API key when it first starts. The key stays **only on
the phone**, in the app's private folder. It is never in the code, so anyone
can build and share the app without sharing a key.

## Files

```
मुख्य.ra        the start: screen router and tabs
साझा.ra         shared state and helpers (the key, settings, storage)
बोल.ra          the बोल tab
कथा.ra          the कथा tab
कुराकानी.ra     the कुराकानी tab
appicon.svg     the icon source (a white बो bubble on crimson #C8102E)
appicon.png     the icon, 1024×1024, used for the APK
docs/           design specs and plans for the UI and the कथा tab
```

## Build and run

बोली needs रत्न and रूप next to it:

```sh
mkdir ratna-dev && cd ratna-dev
git clone https://github.com/bishalramdam/ratna.git
git clone https://github.com/bishalramdam/rup.git
git clone https://github.com/bishalramdam/boli.git
```

```
ratna-dev/
├── ratna/   the language
├── rup/     the UI framework
└── boli/    this app
```

On the computer, in a window (from `rup/`):

```sh
go run ./cmd/ratna-rup ../boli/मुख्य.ra
```

As an Android app (from `boli/`; see रूप's README for the Android SDK, NDK
and `gogio` it needs):

```sh
ARCH=arm64 ../rup/build-android.sh . np.ratna.boli
adb install -r ../rup/build/np.ratna.boli.apk
```

Without `ARCH`, the APK holds all four CPU types (about 26 MB, for emulators
too); `ARCH=arm64` is for phones.

## History

बोली started as `examples/बोली/` inside the रूप repo (commit `e518d67`),
as a real-app test of the framework. It moved here on 2026-12-05 so the app
and the framework can change separately. The design docs in `docs/` still
use the old paths.

## License

[MIT](LICENSE) © 2026 Bishal Ramdam
