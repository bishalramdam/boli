# Changelog

All notable changes to बोली are listed here. Versions follow
[semantic versioning](https://semver.org). The Android version code (the
last number in `VERSION=` when building) grows by one with every release.

## [0.1.0] - 2026-12-05 (version code 1)

The first release. Built with रत्न v0.1.0 and रूप v0.1.0 (plus रूप's
`NAME=`/`VERSION=` build options).

- **बोल:** Nepali text to speech with `himalaya-tts-115m`, with a cache.
  Voice cloning from a recorded sample, sent with the speaker's name and a
  consent check box.
- **कथा:** children's stories from `himalaya-gemma-4-bf16`, read aloud automatically.
- **कुराकानी:** chat with streaming answers, a live model list, a system
  prompt and settings, voice input, photos of text, files, and saved sessions.
- The Tarka API key is typed in the app and kept only on the phone.
- Android 10 or newer; the release APK is for 64-bit ARM phones.

[0.1.0]: https://github.com/bishalramdam/boli/releases/tag/v0.1.0
