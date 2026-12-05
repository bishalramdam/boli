# बोली

A Nepali voice, story and chat app for Android, written in
[रत्न](https://github.com/bishalramdam/ratna) with the
[रूप](https://github.com/bishalramdam/rup) UI framework. Every line of the
app is Nepali code. The same files also run in a window on a computer.

It uses the [Tarka API](https://tarka.rest) and HimalayaAI's Nepali models.

## Install

Download `boli-vX.Y.Z-arm64.apk` from the
[latest release](https://github.com/bishalramdam/boli/releases/latest), open
it on your phone, and allow installs from that source. It needs Android 10 or
newer and a 64-bit ARM phone (nearly all phones today). You also need a
[Tarka](https://tarka.rest) API key; the app asks for it at first start.

From a computer with USB debugging on: `adb install boli-v0.1.0-arm64.apk`.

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
NAME=बोली ARCH=arm64 ../rup/build-android.sh . np.ratna.boli
adb install -r ../rup/build/np.ratna.boli.apk
```

`NAME=बोली` puts the Nepali name under the icon (otherwise it's the folder
name, `boli`). Without `ARCH`, the APK holds all four CPU types (about 26 MB,
for emulators too); `ARCH=arm64` is for phones (about 6 MB).

## Making a release

1. Add the changes to [`CHANGELOG.md`](CHANGELOG.md) under a new version.
2. Build with the version and the next version code (one more than the last):

   ```sh
   NAME=बोली VERSION=0.2.0.2 ARCH=arm64 ../rup/build-android.sh . np.ratna.boli
   cp ../rup/build/np.ratna.boli.apk boli-v0.2.0-arm64.apk
   ```

3. Commit, tag and publish:

   ```sh
   git tag -a v0.2.0 -m "बोली v0.2.0" && git push origin main v0.2.0
   gh release create v0.2.0 boli-v0.2.0-arm64.apk --title "बोली v0.2.0" --notes-file <notes>
   ```

Android installs an update over the old app only if it has a higher version
code and the **same signing key**. The APKs are signed with the debug key of
the computer that builds them, so build every release on the same computer
(or keep a copy of `~/.android/debug.keystore`).

## History

बोली started as `examples/बोली/` inside the रूप repo (commit `e518d67`),
as a real-app test of the framework. It moved here on 2026-12-05 so the app
and the framework can change separately. The design docs in `docs/` still
use the old paths.

## License

[MIT](LICENSE) © 2026 Bishal Ramdam
