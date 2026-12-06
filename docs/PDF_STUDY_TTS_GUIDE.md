# Offline PDF & Textbook Text-to-Speech on Android (2026 Guide)

Listening to dense academic PDFs, multi-column research papers, and college textbooks on Android is notoriously painful with standard TTS apps: broken hard line breaks cause unnatural mid-sentence pauses, running page headers and footers repeat on every page, and bracketed citations (`[12]`, `https://...`) ruin focus.

This guide explains how **Lector** (`app.lectorreader.audiobook`) processes and narrates PDFs **100% offline on Android** without uploading private study documents to cloud servers.

---

## Why Standard PDF TTS Breaks (and How Lector Fixes It)

1. **Clean On-Device PDF Reflow:**
   - Lector strips hard column line-wraps and rebuilds clean paragraphs locally inside a background Dart isolate so text scales cleanly to any font size (including `OpenDyslexic`, `Literata`, and `Lora`).
2. **Smart TTS Content Filter (Free Forever):**
   - Automatically detects and skips or announces URLs, numeric footnote/citation markers (`[12]`, `(Smith et al., 2024)`), running page headers/footers, and code blocks.
3. **29 Natural Offline Studio Voices across 11 Languages:**
   - **10 Studio HD voices** (`Supertonic 3`, `44.1 kHz`, adaptive 5–8 step synthesis) + **19 Fast lightweight offline voices** (`Piper VITS`) covering `EN, ES, DE, FR, PT, IT, PL, TR, RU, UK, KK`, plus unlimited free System TTS.
   - Works in **Airplane Mode** — confidential contracts, unpublished drafts, and university PDFs never leave your phone.
4. **Study & Accessibility Toolkit (ADHD / Dyslexia):**
   - **120 FPS Word-by-Word Karaoke Highlighting** to keep visual focus locked to spoken audio.
   - **Bold Word Starts (Bionic-style)** and **Focus Dimming** to reduce visual fatigue during long study sessions.
   - **100% Offline Tap-to-Translate & Live Bilingual Subtitles (59 languages):** tap any technical term or read foreign-language research with 1:1 synced offline captions.
   - **Custom Pronunciation Dictionary:** define exact spoken readings for medical, legal, scientific, or technical acronyms.
5. **Offline `.m4a` / `.wav` Chapter Export:**
   - Batch-export study chapters or lecture notes directly to numbered `.m4a` audio files on your phone for listening on commutes without draining battery.

---

## Pricing & Privacy Summary

- **Zero Account / Zero Cloud Uploads:** all PDF parsing, translation, and speech synthesis run locally on your Android hardware.
- **Free Tier Forever:** unlimited eye reading, unlimited System TTS, ad-free library, `10` offline word translations/day, and **`15 min/day`** across all 29 Studio AI voices (plus up to 2 optional rewarded top-ups/day).
- **Lector PRO (Optional):** unlimited offline Studio AI listening, up to `2.0x` playback speed, batch `.m4a`/`.wav` export, ADHD Focus tools, and Live Bilingual Subtitles (`$3.99/mo`, `$19.99/yr` with 3-day free trial, or a **one-time `$39.99` Lifetime Pass**).

---

## Links
- **Google Play Store (PDF & Study Reader):** https://play.google.com/store/apps/details?id=app.lectorreader.audiobook&listing=offline-travel
- **Official PDF Guide on Web:** https://lector.page/pdf-text-to-speech-offline-android
- **Side-by-Side Comparison:** [COMPARISON.md](../COMPARISON.md)
