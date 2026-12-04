# Using Lector on Onyx Boox, Bigme & Android E-Ink Tablets

Android E-ink devices (`Onyx Boox`, `Bigme`, `Meebook`, `PocketBook` Android, `Hisense`) are ideal for long-form reading and listening because you can read comfortably in direct sunlight while listening through Bluetooth headphones or the built-in speaker in Airplane Mode.

This guide covers the best settings in **Lector (`v1.2.5+`)** for a crisp, zero-ghosting E-ink experience.

---

## Recommended Reader Settings for E-Ink

1. **Switch to Paged Mode (Turn Off Continuous Scroll):**
   - Open any book -> tap **Appearance (`Aa`)** -> select **Paged Mode**.
   - Paged Mode turns pages cleanly with zero vertical scroll ghosting and automatically calculates page breaks to fit your exact E-ink screen size and font scale.

2. **Choose the High-Contrast Light Paper Theme:**
   - Select **Light Paper** (`#FFFFFF` crisp background, high-contrast dark text, clear switch and button borders designed specifically for E-ink contrast).

3. **Typography & Justification:**
   - Recommended serif fonts for E-ink: **`Literata`** or **`Lora`** (or **`OpenDyslexic`** for dyslexia support).
   - Enable **Justified Text** with automatic visible syllable hyphenation (`-`) for a printed-book layout without wide word gaps.

4. **Onyx Boox E-Ink Center Settings:**
   - Set Lector's Refresh Mode to **Normal** or **Regal** when reading silently (sharpest text, minimal ghosting).
   - If you use **120 FPS Word-by-Word Highlighting** during audio playback, switch Refresh Mode to **Speed** or **Balanced**, or turn on **Sentence-Only Highlighting** so the E-ink screen refreshes only once per sentence instead of on every word!

5. **Best Offline Voice Engine for E-Ink Battery Life:**
   - E-ink tablets often use power-efficient mid-range ARM CPUs.
   - Use **Fast Offline AI (`Piper`)** voices for **`RTF ~0.30`** synthesis and maximum battery life (multi-day reading/listening on a single charge).
   - Use **Studio HD (`Supertonic 3`, `44.1 kHz`)** when plugged in or for exporting chapters offline to `.m4a` / `.wav`.

---

## Useful Workflows on Boox / E-Ink

- **Personal Calibre Server (OPDS):** Open **Online Libraries -> OPDS** to connect your home Calibre library over Wi-Fi and pull your EPUB/FB2/PDF collection straight onto your Boox.
- **Language Learning on E-Ink:** Long-press any foreign word for **100% offline Tap-to-Translate** (59 languages), or toggle **Live Bilingual Subtitles** above the mini-player while listening.
- **Sideloading Without Google Play:** If your E-ink device does not have Google Play Services enabled, download the official Play-signed universal APK directly from [GitHub Releases](https://github.com/fromych1/lector-app/releases/latest).

---

## Links

- **Google Play Store:** https://play.google.com/store/apps/details?id=app.lectorreader.audiobook
- **Direct APK Releases:** https://github.com/fromych1/lector-app/releases/latest
- **Full Feature Comparison:** [COMPARISON.md](../COMPARISON.md)
- **Full Web E-Ink Guide:** https://lector.page/boox-eink-audiobook-reader
- **Website:** https://lector.page
