# On-Device Neural TTS vs. Cloud TTS Readers (2026 Technical Breakdown)

If you listen to EPUBs, study PDFs, web novels, or drafts on Android, you have two fundamentally different architectures to choose from: **cloud-streamed TTS apps** (`Speechify`, `ElevenReader`, `NaturalReader`) or **100% on-device neural TTS** (`Lector` running `Supertonic 3` + `Piper` via `sherpa-onnx`).

Here is an honest, engineering-first look at the trade-offs of each approach.

---

## Architecture Comparison

| Dimension | Cloud TTS (`Speechify`, `ElevenReader`, etc.) | On-Device Neural TTS (`Lector v1.2.5`) |
| :--- | :--- | :--- |
| **Where text is processed** | Uploaded to vendor cloud servers | Stays 100% in local device storage |
| **Internet / Airplane Mode** | Requires active Wi-Fi or mobile data | Works 100% offline in Airplane Mode |
| **Account / Login** | Mandatory account registration | Zero account, zero login |
| **Voice Fidelity** | Highest studio realism (large server GPUs) | Very natural 44.1 kHz (`Supertonic 3`) + fast 22.05 kHz (`Piper`) |
| **Monthly Listening Caps** | Strict word/hour caps on paid plans | Unlimited offline listening with Pro (plus generous 15 min/day free tier) |
| **Offline `.m4a`/`.wav` Export** | Generally unavailable or restricted | Built-in batch chapter export (`44.1 kHz`) |
| **Offline Bilingual Translation** | Cloud API required | Built-in 59-language offline Tap-to-Translate & Live Subtitles |
| **Cost over 2 Years** | `$200 – $280+` in recurring subscriptions | `$0` (Free tier) or **`$39.99` one-time Lifetime** (`$3.99/mo` or `$19.99/yr`) |

---

## When Cloud TTS Makes More Sense

To be completely transparent: cloud TTS is still the right choice if you:
- Need celebrity voice clones or ultra-large multi-billion-parameter server models and always have reliable high-speed internet.
- Want seamless real-time cloud sync across iOS, macOS, Windows desktop, and web browsers simultaneously.

## When On-Device Neural TTS (`Lector`) Wins

On-device neural synthesis is dramatically better if you:
1. **Read on flights, subways, or rural commutes** where cloud buffering kills playback.
2. **Value privacy** for personal drafts, unpublished manuscripts, legal/medical PDFs, academic papers, or private ebooks.
3. **Read long web novels, LitRPG, or fanfiction (AO3)** where monthly cloud word limits burn out in a single weekend.
4. **Learn foreign languages** and want synchronized 1:1 offline bilingual subtitles + tap-to-translate without paying per API token.
5. **Refuse `$100+/year` subscriptions** for reading files you already own.

---

## Further Reading

- **Real Hardware Benchmarks (Snapdragon 685 RTF & RAM):** [BENCHMARKS.md](BENCHMARKS.md)
- **Full App Comparison Matrix:** [COMPARISON.md](../COMPARISON.md)
- **Onyx Boox & E-Ink Setup Guide:** [EINK_BOOX_GUIDE.md](EINK_BOOX_GUIDE.md)
- **Google Play Store:** https://play.google.com/store/apps/details?id=app.lectorreader.audiobook
