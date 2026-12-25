# SafeSight — Privacy-First Encrypted Personal Safety App

[![Release APK v1.0.0](https://img.shields.io/badge/Android_APK-v1.0.0_(56.8_MB)-22C55E?style=flat-square)](https://github.com/Parth-Aish/SafeSight/releases/tag/v1.0.0)
[![Flutter](https://img.shields.io/badge/Flutter-Dart_3.5+-02569B?style=flat-square)](https://flutter.dev/)
[![Kraft Think Hackathon](https://img.shields.io/badge/Kraft_Think_Hackathon-1st_Runner--Up-000000?style=flat-square)](https://github.com/Parth-Aish/SafeSight/releases/tag/v1.0.0)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue?style=flat-square)](./LICENSE)

**Download Verified Android Release (`v1.0.0`, 56.8 MB):** [app-release.apk](https://github.com/Parth-Aish/SafeSight/releases/latest/download/app-release.apk)  
**Product Showcase & Interactive Demo:** https://parth-aishpunani.vercel.app/safesight/

SafeSight is a cross-platform Flutter safety application engineered so live location stays **end-to-end encrypted**, distress audio processing stays **on-device**, and SOS beacons keep working **offline via Bluetooth mesh** when cell networks fail. Awarded **1st Runner-Up at Kraft Think Hackathon** (converting the live pitch into an internship offer).

---

## System Architecture

```mermaid
flowchart LR
    DEV["User Device (Flutter)"] --> CRYPTO["X25519 + XSalsa20-Poly1305<br/>(Pure-Dart NaCl-compatible E2EE)"]
    CRYPTO --> FS["Cloud Firestore<br/>Blind Ciphertext Relay Only"]
    FS --> GUARD["Paired Guardian Device<br/>Decrypts with Shared Secret"]

    DEV --> AUDIO["On-Device Audio Monitor<br/>(Amplitude Heuristics · 0 Bytes Uploaded)"]
    DEV --> BLE["Offline BLE Beacon Layer<br/>(SOS Payload Encoding · Platform-Channel Ready)"]
    DEV --> GEM["Gemini 1.5 Flash Risk Scoring<br/>+ Overpass Police/Hospital Context"]
```

---

## Core Engineering Features
- **End-to-End Encrypted Live Location (`crypto_service.dart`):** Implements **X25519 Diffie-Hellman** key agreement and **XSalsa20-Poly1305** authenticated encryption (NaCl / Libsodium-compatible pure-Dart primitives to avoid native FFI build failures). Firestore stores only opaque `(nonce, ciphertext)` payloads—zero plaintext GPS coordinates leave the device.
- **On-Device Distress Audio Monitoring (`audio_classifier_service.dart`):** Captures 16 kHz microphone audio locally via `record` and runs amplitude-envelope heuristics every 200 ms with zero cloud audio upload (designed as a drop-in interface for TFLite YAMNet).
- **Offline BLE Beacon Encoding Layer (`ble_beacon_service.dart`):** Encodes compact SHA-256-hashed SOS payloads and manages offline broadcast intent (platform-channel ready for native Android BLE Advertiser / iOS CoreBluetooth peripheral advertising).
- **Context-Aware AI Risk Scoring (`gemini_risk_datasource.dart`):** Calls `gemini-1.5-flash` to synthesize nearby verified infrastructure (police stations, hospitals via OpenStreetMap Overpass API) into structured risk telemetry.
- **Walk With Me & Emergency UX:** Shake detection, duress PIN flow, active SOS controls, and cached `IndexedStack` map state (`flutter_map` + OSRM routing).

> **Implementation & Security Transparency:** This build explicitly documents prototype boundaries inside code comments: (1) X25519 keys currently persist in `SharedPreferences` (`base64`-encoded) with `flutter_secure_storage` and native `flutter_sodium` FFI noted for hardened production; (2) post-quantum Kyber encapsulation is not implemented in this build; (3) audio classification currently uses amplitude heuristics (TFLite YAMNet swap-in planned); and (4) BLE peripheral radio advertising requires platform-channel hooks on Android/iOS.

---

## Tech Stack
- **Mobile:** Flutter (`SDK ^3.5.0`), Dart, Riverpod (`flutter_riverpod`), GoRouter
- **Maps & Routing:** `flutter_map`, OpenStreetMap, Overpass API, OSRM
- **Crypto & Privacy:** Pure-Dart X25519 + XSalsa20-Poly1305 (`crypto_service.dart`), Firebase Firestore blind relay
- **AI & Sensors:** `google_generative_ai` (`gemini-1.5-flash`), `record`, `sensors_plus`, `geolocator`, `flutter_background_service`

---

## Project Structure
```text
SafeSight/
├── lib/
│   ├── core/theme/ & utils/            # Theme tokens & reliable GPS helper
│   ├── features/                       # Auth, dashboard, SOS & settings UI
│   └── src/
│       ├── core/crypto/                # X25519 + XSalsa20-Poly1305 service & payload
│       └── features/
│           ├── emergency/data/         # On-device audio & BLE beacon fallback
│           └── safety_scan/data/       # Gemini 1.5 Flash risk scoring datasource
├── android/ & ios/ & web/              # Platform targets
├── firestore.rules & firebase.json     # Firestore relay security rules
├── ACCURACY_AND_BENCHMARKS.md          # Evaluation notes
└── pubspec.yaml                        # Dart/Flutter dependencies
```

---

## Local Quickstart
```bash
git clone https://github.com/Parth-Aish/SafeSight.git
cd SafeSight
flutter pub get
flutter run

# Build optimized release APK
flutter build apk --release
```

## License
MIT © [Parth Aishpunani](https://github.com/Parth-Aish)
