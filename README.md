# Lector: Offline AI Audiobook & Ebook Reader for Android

**Turn any EPUB, FB2, PDF, DOCX, Markdown, or TXT into a natural offline audiobook directly on your phone. Powered on-device by Supertonic 3 (Studio HD) and Piper neural voice engines, plus free support for any installed Android TTS engine, with 120 FPS word-by-word karaoke highlighting, offline translation across 50+ languages, and live bilingual subtitles. No account, no ads, no tracking, works 100% in Airplane Mode.**

[![Google Play](https://img.shields.io/badge/Google%20Play-Download%20Lector-414141?logo=google-play&logoColor=white)](https://play.google.com/store/apps/details?id=app.lectorreader.audiobook)
[![GitHub Release](https://img.shields.io/github/v/release/fromych1/lector-app?label=Latest%20APK&color=4f46e5)](https://github.com/fromych1/lector-app/releases/latest)
[![Obtainium Auto-Update](https://img.shields.io/badge/Obtainium-Auto--Update%20APK-6d28d9)](https://apps.obtainium.imranr.dev/redirect?r=obtainium://add/https://github.com/fromych1/lector-app)
[![Website](https://img.shields.io/badge/Website-lector.page-4f46e5)](https://lector.page)
[![Android 7.0+](https://img.shields.io/badge/Android-7.0%2B-3DDC84?logo=android&logoColor=white)](https://play.google.com/store/apps/details?id=app.lectorreader.audiobook)
[![Privacy](https://img.shields.io/badge/Privacy-100%25%20On--Device-16a34a)](https://lector.page/privacy)

> Official public showcase, benchmarks, direct Play-signed APK releases, and issue tracker for **Lector** (`app.lectorreader.audiobook`).

> **Auto-updates without Google Play (`Onyx Boox`, `Bigme`, `GrapheneOS`):** tap the **Obtainium** badge above to add Lector (`fromych1/lector-app`) and receive automatic Play-signed APK updates in one tap.


---

## Why Lector?

Most modern text-to-speech readers (`Speechify`, `ElevenReader`, etc.) stream audio from cloud servers, require accounts, upload your private documents, cap monthly listening hours, charge `$100-$140/year`, and stop working on flights or subways. Meanwhile, many open-source neural TTS projects require manual setup and separate external reader apps.

**Lector** brings everything into one polished, **100% ad-free** Google Play Android app that runs **strictly on-device**:
- **Zero cloud uploads:** your EPUBs, study PDFs, web novels, fanfiction, and drafts never leave your phone.
- **Zero ads & zero ad tracking:** no banner ads, no rewarded video ads, and no Advertising ID (`AD_ID`).
- **Zero account required:** install from Google Play (or direct Play-signed APK), open a file, and press Play.
- **100% Airplane Mode ready:** once an offline voice pack is downloaded, reading and listening work indefinitely with zero Wi-Fi or mobile data.
- **No subscription trap:** generous forever-free tier (unlimited visual reading, unlimited third-party system TTS, and `15 min/day` across all built-in offline studio voices) plus an optional one-time **`$39.99` Lifetime Pass**.

---

## Offline Voices Across 10+ Languages

Lector combines **two on-device neural voice engines** (via `sherpa-onnx`, zero cloud TTS APIs) with automatic third-party Android TTS support:

1. **Studio HD (`Supertonic 3 INT8`, 44.1 kHz, 10 Multilingual Voices):**
   - Warm, expressive audiobook narration across **10 languages**: **English, Spanish, German, French, Portuguese, Italian, Polish, Turkish, Ukrainian, and Russian**.
   - Single compact on-device pack, multi-voice **Radio Drama** dialogue duets, and offline `.m4a` / `.wav` chapter export.
   - **All Studio HD voices are unlocked on the Free tier** (`15 min/day` allowance).
2. **Fast Offline AI (`Piper`, 22.05 kHz, Dozens of Voices Across 10+ Languages):**
   - Low-CPU real-time neural narration tuned for long listening sessions and mid-range phones across **English** (`Kristin`, `Joe`, `Amy`, `Norman`, `Cori`), **Spanish** (`Davefx`, `Sharvard`, `Ald`), **German** (`Thorsten`), **French** (`Siwis`), **Portuguese** (`Faber`), **Italian** (`Paola`), **Polish** (`Gosia`), **Turkish** (`Fahrettin`), **Ukrainian** (`Lada`), **Russian** (`Dmitri`, `Irina`, `Denis`), and **Kazakh** (`Issai`).
3. **Any Installed Android TTS Engine (Free Unlimited Fallback):**
   - Pick any third-party Android TTS engine and voice already installed on your device (`RHVoice`, `MultiTTS`, `Google`, `Samsung`, etc.) per language at zero cost.

---

## Key Features

- **120 FPS Word-by-Word Karaoke & Book Typography:** synchronized word spotlight and sentence halo in Continuous Scroll and responsive **Paged Mode**, with visible syllable hyphenation (`-`) and clean justified text.
- **2-in-1 Offline Translator & Live Bilingual Subtitles (50+ Languages):**
  - **Tap-to-Translate:** long-press any word to translate a word or full sentence locally on-device (`10` free lookups/day, unlimited in PRO).
  - **Live Bilingual Subtitles:** 1:1 synchronized sentence-by-sentence offline captions above the player during playback (powered by on-device Google ML Kit translation packs, zero reading text sent to servers).
- **Focus & Accessibility Toolkit (ADHD & Dyslexia Friendly):** Pure Black OLED, Warm Sepia, and Daylight Paper themes, Bold Word Starts, Focus Line dimming, `OpenDyslexic`, `Literata`, and `Lora` fonts, plus full Android TalkBack support.
- **Smart Cleanup for Study PDFs & Web Fiction:** cleans broken PDF line wraps, preserves section headings, and skips running headers, page numbers, footnotes, URLs, and LitRPG stat tables during narration.
- **Offline Batch Audio Export (`.m4a` / `.wav`):** export chapters or full books at `44.1 kHz` into numbered folders (`001`, `002`, ...) for any audiobook player or car stereo.
- **Direct "Share to Lector":** share EPUB, FB2, PDF, DOCX, Markdown, TXT files or copied text directly from Chrome, Telegram, WhatsApp, or file managers.
- **Built-in Library & Online Catalogs:** 4 clean shelves (`All`, `Reading`, `Favorites`, `Completed`), automatic series grouping, **hundreds of built-in public-domain classics**, **70,000+ free OPDS books** (`Project Gutenberg`, `Standard Ebooks`, personal `Calibre`), 4 ambient soundscapes (Gentle Rain free 24/7), and a 60-second fade-out sleep timer.
- **Safe Playback Speed:** adjustable from `0.50x` to `2.00x` in `0.05x` steps (`0.50x-1.25x` free forever).

---

## How Lector Compares

| Feature | Lector | Cloud TTS (Speechify / ElevenReader) | Sideload TTS Plugins |
| :--- | :---: | :---: | :---: |
| **100% Offline (Airplane Mode)** | Yes (`Supertonic 3` + `Piper`) | No (Cloud-streamed) | Yes |
| **All-in-One Reader + 120 FPS Karaoke** | Yes (`EPUB/PDF/FB2/DOCX/MD`) | Partial | Requires external reader |
| **Available on Google Play** | Yes (+ Direct APK) | Yes | Usually sideload only |
| **Live Bilingual Subtitles (50+ langs)** | Yes (100% offline) | No | No |
| **Offline `.m4a` / `.wav` Export** | Yes (`44.1 kHz`) | No | Limited |
| **Pricing** | Free tier + `$3.99/mo` / `$19.99/yr` / **`$39.99` Lifetime** | `$100-$140/year` subscription | Free / Varies |

---

## Screenshots

| Word-by-Word Highlighting | Offline Voices & Settings | Reading Appearance |
| :---: | :---: | :---: |
| ![Reader Highlighting](assets/01_reader_karaoke.webp) | ![Offline Voices](assets/02_offline_ai_settings.webp) | ![Reading Appearance](assets/03_reading_appearance.webp) |

| Personal Library | Built-In Classics Catalog | Lock-Screen Player |
| :---: | :---: | :---: |
| ![Library](assets/04_personal_library.webp) | ![Classics Catalog](assets/05_classics_catalog.webp) | ![Lock-Screen Controls](assets/06_lockscreen_audio.webp) |

---

## Supported Formats

| Format | Import | Share Sheet | Notes |
| :--- | :---: | :---: | :--- |
| **EPUB** (`.epub`) | Yes | Yes | Chapters, covers, series metadata, footnotes |
| **FB2** (`.fb2`, `.fb2.zip`) | Yes | Yes | Full structure, series tags, footnotes |
| **PDF** (`.pdf`) | Yes | Yes | Text-based PDFs with smart reflow, heading preservation & header cleanup |
| **Word** (`.docx`) | Yes | Yes | Documents, drafts, and automatic heading chapters |
| **Markdown** (`.md`) | Yes | Yes | Notes, study guides, `#`/`##` chapters & clean formatting |
| **TXT** (`.txt`) | Yes | Yes | Plain text, manuscripts, and shared notes |
| **ZIP** (`.zip`) | Yes | Yes | Multi-book & compressed archives |

---

## Frequently Asked Questions

**Which offline neural TTS models does Lector use?**
Lector runs **Supertonic 3 INT8** (`Studio HD`, 44.1 kHz multilingual voices) and **Piper** (`Fast`, dozens of commercial-safe `CC0` / `CC-BY` / `MIT` voices including Ukrainian `Lada`, Polish `Gosia`, Italian `Paola`, Turkish `Fahrettin`, and Kazakh `Issai`) locally on your phone via `sherpa-onnx`, plus unlimited third-party Android TTS engines.

**Does Lector work in Airplane Mode?**
Yes. After downloading an offline voice pack once, Lector works 100% offline with zero internet connection.

**Do I need to create an account or upload my books?**
No. There is no login screen and no cloud storage. Your files stay in local storage on your device.

**Where can I find open-source licenses and third-party notices?**
See Lector's [Terms & Open-Source Attributions](https://lector.page/terms.html), [Privacy Policy](https://lector.page/privacy.html), and [Third-Party Patch Disclosures (eSpeak-NG `ru_rules` / Open RAIL-M)](third_party/espeak_ng_ru_rules_patch.md).

**Where can I report a bug or request a feature?**
Open an issue in the [Issues](https://github.com/fromych1/lector-app/issues) tab or email `support@lector.page`.

---

## Links & Support

- **Full 2026 Comparison (vs. Speechify, ElevenReader, Voice Dream & Sideload TTS):** [COMPARISON.md](COMPARISON.md)
- **On-Device TTS & Typography Benchmarks (Snapdragon 685 RTF & RAM):** [docs/BENCHMARKS.md](docs/BENCHMARKS.md)
- **Onyx Boox & Android E-Ink Setup Guide:** [docs/EINK_BOOX_GUIDE.md](docs/EINK_BOOX_GUIDE.md)
- **On-Device Neural TTS vs. Cloud TTS Technical Breakdown:** [docs/OFFLINE_TTS_VS_CLOUD.md](docs/OFFLINE_TTS_VS_CLOUD.md)
- **Google Play Store:** https://play.google.com/store/apps/details?id=app.lectorreader.audiobook
- **Latest Direct APK:** https://github.com/fromych1/lector-app/releases/latest
- **Official Website:** https://lector.page
