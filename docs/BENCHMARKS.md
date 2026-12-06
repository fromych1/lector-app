# On-Device Neural TTS & Typography Benchmarks (Lector v1.2.5)

Real-world hardware measurements captured during physical Hardware-in-the-Loop (HIL) testing on a mid-range **Redmi Note 13 (Snapdragon 685, 8-core ARMv8, Android 14)** with zero cloud calls and Airplane Mode enabled.

---

## 1. Offline Neural TTS Engines (`sherpa-onnx`)

Lector runs two complementary on-device engines locally through `sherpa-onnx`:

| Engine | Model Architecture | Sample Rate | Voices / Languages | Pack Size | Snapdragon 685 RTF | Best Use Case |
| :--- | :--- | :---: | :---: | :---: | :---: | :--- |
| **Fast Offline AI** | `Piper` VITS (`csukuangfj/vits-piper-*`) | `22.05 kHz` | 15 voices / 7 languages (`EN, ES, DE, FR, PT, RU, KK`) | `~18–65 MB` per voice | **`0.29 – 0.33`** (`3x` faster than real-time) | Instant playback on any Android phone, long commutes, battery efficiency, budget CPUs |
| **Studio HD** | `Supertonic 3 INT8` (`numSteps = 5`) | `44.1 kHz` | 10 multilingual voices / 10 languages (`EN, ES, DE, FR, PT, IT, PL, TR, UK, RU`) | `~123 MB` shared pack | **`1.06 – 1.20`** on budget SD685; **`< 0.50`** on mid/flagship SoCs | Expressive audiobook narration, multi-voice Radio Drama duets, offline `.m4a` / `.wav` export (`8` steps Max Quality) |
| **System Fallback** | Android TTS Engine | System | 11 languages | `0 MB` | `< 0.10` | Instant zero-download fallback |

### Cold-Start Time-to-First-Audible-Chunk (TTFA) on Snapdragon 685

Measured on a cold engine start (no warm ONNX session in memory) on Redmi Note 13 (`Snapdragon 685`, 6 GB RAM, Airplane Mode):

| Engine | ONNX Session Load | First Short Chunk (~2.5–3.0s speech) | Total Cold-Start TTFA | Chapter-to-Chapter (Warm Pool) |
| :--- | :---: | :---: | :---: | :---: |
| **Piper VITS** (`~18–65 MB`) | `~350 – 500 ms` | `~0.75 – 1.0 s` (`RTF ~0.30`) | **`~1.1 – 1.5 s`** | `~0.75 – 1.0 s` (zero reload) |
| **Supertonic 3 INT8** (`122.8 MB`, `numSteps=5`) | `~1.2 – 1.8 s` | `~2.0 – 2.7 s` (`RTF ~0.78–1.06`) | **`~3.2 – 4.5 s`** | `~2.0 – 2.7 s` (zero reload) |

*Design takeaway:* Keeping the opening micro-chunk short (`~2.5–3.5s` of speech) lets playback start while chunks 2–3 synthesize ahead in the background worker, and `WarmModelLruPool` keeps the active `OfflineTts` session warm across chapters so session-init cost is paid only once.

### Key Engineering Lessons from Real Hardware

1. **Why we locked `numSteps = 5` as a hard quality floor for Studio HD:**
   During pre-release testing on Snapdragon 685, we experimented with adaptive step reduction (`5 -> 3 -> 2` steps) to keep RTF below `1.0` on slower CPUs. Real listening tests revealed audible metallic artifacts below `5` steps. Instead of silently degrading voice fidelity, Lector keeps `numSteps = 5` permanently locked for live playback (`8` steps for Max Quality `.m4a`/`.wav` export), uses a 4-level priority prefetch queue with a short first micro-chunk for fast time-to-first-audio, and shows a single polite hint recommending Fast (`Piper`) voices if the device CPU sustains `RTF > 1.02` across two consecutive chunks.

2. **Mutual RAM Eviction (`-157 MB` Peak RSS):**
   Keeping both `Supertonic 3` and `Piper` native ONNX sessions warm in memory simultaneously pushes `4 GB` Android phones close to LMK eviction during background playback. Lector enforces mutual engine eviction: loading a `Supertonic 3` voice releases any resident `Piper` session (and vice versa), reducing peak memory overhead by **`~157 MB`**.

3. **Zero-Stutter Foreground Synthesis:**
   All synthesis runs inside isolated native workers behind a ring buffer with loudness normalization and acoustic boundary alignment, keeping UI frame times smooth for `120 FPS` word-by-word karaoke highlighting.

---

## 2. Long-Chapter Typography & Justified Hyphenation (`37.3s ANR -> 3.86s`)

Rendering full-length chapters (`40,000+` characters, e.g. *The Adventures of Sherlock Holmes*) with full justification (`TextAlign.justify`), visible soft-hyphen syllable breaks (`-`), and Bold Word Starts (bionic reading) simultaneously caused a **`37.3s` system ANR** in early testing when calculated eagerly across all paragraphs on the UI thread.

**Fix shipped in `v1.2.5` (`IncrementalVisibleHyphenController`):**
- Frame 0 lays out only the visible viewport budget (`12 ms` time slice) so the chapter opens immediately.
- Remaining paragraphs are hyphenated incrementally in `6 ms` frame-aligned slices while reading.
- **Measured result on Redmi Note 13 (`Justify=ON` + `Bionic=ON`):** cold book open dropped from **`37.3s` ANR** to **`3.86s`** (`1.31s` chapter switch, `0` ANR, `0` dropped frames).

---

## 3. Linear `O(N)` PDF Text Reflow Cleanup

Academic and scanned-OCR PDFs often contain hard line wraps every 60 characters, running page headers, page numbers, and footnotes. In `v1.2.5`, `PdfTextCleaner` was refactored to linear `O(N)` complexity with honest two-phase import progress (`0–85%` page extraction, `85–100%` cleanup & storage) while preserving numbered section headings (e.g. `3. Chapter Section`) as clean paragraphs.

---

## Try Lector

- **Google Play Store:** https://play.google.com/store/apps/details?id=app.lectorreader.audiobook
- **Direct Play-Signed APK:** https://github.com/fromych1/lector-app/releases/latest
- **Official Website:** https://lector.page
