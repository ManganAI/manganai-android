# ManganAI for Android — Direct Release

**Instant On-Device Manga, Manhwa, Manhua, Webtoon & Local Archive Translator**

> Translate Japanese (vertical & horizontal), Korean, Chinese, and 20+ other languages directly inside speech bubbles — powered by on-device hardware NPU OCR with **zero ads** and **zero image uploads**.

[![Latest Release](https://img.shields.io/github/v/release/ManganAI/manganai-android?style=for-the-badge&color=10B981&label=Download%20APK)](../../releases/latest)
![Android 8.0+](https://img.shields.io/badge/Android-8.0%2B%20(API%2026--36)-0F172A?style=for-the-badge&logo=android&logoColor=10B981)
![Zero Ads](https://img.shields.io/badge/Ads%20%26%20Trackers-Zero-059669?style=for-the-badge)

---

## Download

1. Go to [**Releases → Latest**](../../releases/latest) and download **`manganai-direct.apk`**.
2. Open the downloaded `.apk` on your Android device (allow *"Install unknown apps"* for your browser/file manager if prompted).
3. Launch **ManganAI** and start reading!

| Property | Value |
|---|---|
| **Version** | `v2.0.0` (Build `206`) |
| **Package ID** | `com.manganai.reader.direct` |
| **Minimum Android** | Android 8.0+ (`minSdk 26`, `targetSdk 36` / Android 16 Ready) |
| **Architectures** | `arm64-v8a`, `armeabi-v7a` |
| **File Size** | `52.74 MB` |
| **SHA-256** | `5a409f070e285ad77c8e685556dcb60fa0a166b6e582d1558d809c3f0947edf6` |

> **Verify integrity (optional):**
> ```bash
> sha256sum manganai-direct.apk
> ```
> Make sure the output matches the SHA-256 checksum above. Only download ManganAI from this official repository or [manganaiapp.netlify.app](https://manganaiapp.netlify.app/).

---

## Key Features

- **100% On-Device Hardware OCR (~70 ms/page):** Powered by Google ML Kit v2 NPU/GPU text recognition (Latin, Japanese, Korean, Chinese, Devanagari) with automatic Tesseract WASM fallback for 24 source languages. Your pages never leave your device.
- **24 OCR × 32 Target & UI Languages:** Full 32-language interface and translation support including English, Turkish, Japanese, Korean, Chinese, Spanish, German, French, Arabic, Russian, Indonesian, and more.
- **Local Library & Archive Reader:** Open `CBZ`, `CBR`, `EPUB`, `PDF`, and image folders with zero storage permissions (Android SAF). Export translated chapters as **CBZ, PDF, or PNG**.
- **Built-In Web Reader & Reading Comfort:** Floating draggable `M` orb, one-tap full chapter translation, **Manual Region Crop (`✂`)**, auto-scroll, and Warm / Night Dim / AMOLED eye-care filters.
- **Offline & Flexible Translation:** Works offline with downloadable Google ML Kit language packs (~25 ms/page), Smart Waterfall online engines, or your own optional **BYOK AI** key (Gemini, OpenAI, DeepL).
- **Zero Ads & Privacy-First:** No ad networks, no analytics SDKs, no broad storage permissions, and zero image uploads.

---

## Cross-Device PRO License (Direct Edition)

This **Direct Edition (`manganai-direct.apk`)** supports **Polar.sh** license keys shared seamlessly with the **ManganAI Chrome Extension** (up to **3 devices** per license):

- Already own a ManganAI PRO key? Open **Settings → PRO** and paste your license key to unlock immediately.
- Manage your subscription or devices anytime via the [ManganAI Customer Portal](https://polar.sh/manganai/portal).

---

## FAQ

**Why is this repository APK-only without source code?**
ManganAI is a closed-source commercial project. This public repository is maintained solely for transparent direct APK distribution, release notes, SHA-256 verification, and issue tracking.

**Can I install this alongside the Google Play version?**
Yes — the Direct Edition uses package ID `com.manganai.reader.direct`, separate from the Google Play edition (`com.manganai.reader`).

---

## Support & Privacy

- **Website:** [manganaiapp.netlify.app](https://manganaiapp.netlify.app/)
- **Privacy Policy:** [manganaiapp.netlify.app/#privacy](https://manganaiapp.netlify.app/#privacy)
- **Support Email:** `manganaiapp@gmail.com`
- **Bug Reports:** Open an issue in the **Issues** tab above!
