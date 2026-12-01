# 🎵 Android Music Player

[Versión en español](README.md)

[![Android](https://img.shields.io/badge/Platform-Android-green.svg)](https://android.com/)
[![Kotlin](https://img.shields.io/badge/Language-Kotlin-blue.svg)](https://kotlinlang.org/)

## 📖 Description

Music player for Android built with **Kotlin and Jetpack Compose**. It searches and streams free, legal music from the **Jamendo** catalogue through its API, with background playback and notification controls. Part of my mobile development portfolio.

**Motivation**: I wanted a music experience that did not depend on commercial streaming platforms. The **music source is interchangeable**: the app works against an interface (`MusicSource`), currently implemented by Jamendo, so adding another source (another API or a self-hosted server) does not require changing the user interface.

## ✨ Main features

- 🔎 **Jamendo text search**
- 🏷️ **Browsing by genre** (20 predefined genres) and **featured** tracks
- ▶️ **Streaming playback** with Media3 (ExoPlayer)
- 🔔 **Background playback**: foreground service with `MediaSession` and a notification with play/pause, previous and next
- 🎛️ **Mini player** with playback, previous, next and stop controls
- 🎨 **Material Design 3 interface**, light/dark theme and dynamic colours
- 🧪 **Demo mode**: without an API key, or if the network fails, the app loads demo songs
- 🔌 **Interchangeable music source** through the `MusicSource` interface

## 🛠️ Technologies

| Area | Technology |
|------|------------|
| **Language** | Kotlin 2.0 |
| **Interface** | Jetpack Compose, Material 3 |
| **Architecture** | MVVM with `ViewModel` and `StateFlow` |
| **Dependency injection** | Hilt |
| **Playback** | Media3 (ExoPlayer, MediaSession), foreground service |
| **Network** | OkHttp |
| **JSON** | kotlinx.serialization |
| **External API** | Jamendo REST API |
| **Build** | Gradle (Kotlin DSL), AGP 8.9 |

## 📱 Screenshots

<img src="imagenes/reproductor1.jpg" alt="Search and results" width="300"/>

*Jamendo search, genres and results, with the mini player*

<img src="imagenes/reproductor2.jpg" alt="Browsing by genre" width="300"/>

*Browsing by genre with 15 results*

## 🚀 Installation and setup

### Requirements
- Android Studio Meerkat (2024.3.1) or later
- JDK 17
- Device or emulator with Android 7.0 (API 24) or later and an internet connection
- A free Jamendo developer key (`client_id`)

### Steps

1. **Clone the repository**
```bash
git clone https://github.com/Yucsan/android_musica.git
cd android_musica
```

2. **Configure the Jamendo key**

   Create an application in the Jamendo developer portal to get your `client_id`, and add it to `local.properties` in the project root (this file is not committed to Git):
```properties
jamendo.api.key=YOUR_CLIENT_ID
```
   Without a key, the app runs in demo mode with sample songs.

3. **Open it in Android Studio** (`Open an Existing Project`), wait for Gradle to sync and run it on a device or emulator. Or from the terminal:
```bash
./gradlew installDebug
```

> 🔒 The key is never written in the code: `build.gradle.kts` reads it from `local.properties` and exposes it through `BuildConfig`.

## 🏗️ Project structure

```
app/src/main/java/com/yucsan/musica2/
├── config/       # JamendoConfig: URLs, limits, genres and key (BuildConfig)
├── di/           # Hilt module
├── modelo/       # Song: the app's song model
├── servicio/     # MusicSource (interface), JamendoService, MusicService, MusicPlayer
├── ui/           # Compose screens and theme (Material 3)
└── viewmodel/    # MusicViewModel: UI state and playback control
```

## 🧩 Interchangeable music sources

`MusicSource` defines what the app needs from a music source: search, list by genre, featured tracks, available genres and connection check. `JamendoService` implements it and returns the app's own `Song` model rather than Jamendo's JSON, so the interface does not depend on a specific API. The `ViewModel` receives the source as a `MusicSource`.

## 📈 Roadmap

- [x] Streaming from Jamendo (search, genres and featured)
- [x] Background playback with notification
- [x] Music source interface (`MusicSource`)
- [ ] Second music source (self-hosted server or another API)
- [ ] Playback of local files on the device
- [ ] Shuffle and repeat modes
- [ ] Custom playlists
- [ ] Show network errors in the interface instead of falling back to demo mode
- [ ] Home screen widget
- [ ] Offline cache

## 🤝 Contributing

This is part of my personal portfolio, but I am open to suggestions and improvements:

1. Fork the repository
2. Create a branch (`git checkout -b feature/new-feature`)
3. Commit your changes (`git commit -am 'Add new feature'`)
4. Push the branch (`git push origin feature/new-feature`)
5. Open a Pull Request

## 👨‍💻 Author

**Yucsan**
- GitHub: [@Yucsan](https://github.com/Yucsan)

## 🙏 Acknowledgements

- Android Developers community
- [Jamendo](https://www.jamendo.com) for its API and its catalogue of free music
