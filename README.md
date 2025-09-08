# 🚀 Sonic Player – Native Audio Power for Expo

**Sonic Player** is a high-performance iOS audio engine tailored for modern React Native apps. Powered by `AVAudioEngine`, `AVPlayer`, and real-time native capabilities, it brings you ultra-low latency playback, dynamic audio filters, and blazing performance—perfect for music, podcast, or streaming apps.

---

## ✨ Features

- 🎧 **Spatial Audio** – Surround sound experience (iOS 15+)
- 🎚 **Real-Time Filters** – EQ, reverb, delay, and more with native audio nodes
- 📡 **Live Streaming** – Stream remote audio with minimal latency
- 🎛 **Filter Presets** – Prebuilt audio environments, switch instantly
- ⚡ **Optimized Performance** – Fast response & efficient memory usage
- 📁 **Multi-Format Support** – Supports MP3, AAC, WAV, FLAC & more
- 📦 **Chunked Playback** – Instant audio rendering in segments
- 📱 **Built for Expo** – Drop-in for Expo apps using Expo Modules API
- 🛠 **Production Ready** – Stable, lightweight, and customizable

---

## 🤔 Why Sonic Player?

> Most audio libraries offer limited control over playback internals. Sonic Player gives **full native power** while maintaining a **declarative React Native experience**. Designed for performance-critical use cases, from podcasts to real-time audio manipulation apps.

---

## 🛠 Installation

```sh
npx expo install expo-ios-sonic-player
```

### iOS Setup

> Sonic Player requires iOS 18+ and configures native modules automatically via `expo-modules-autolinking`.

Make sure to run:

```sh
npx pod-install
```