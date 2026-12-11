# Third-Party Upstream Modifications & License Disclosures

This document provides the corresponding modification notice and source details for open-source components redistributed by **Lector** (`app.lectorreader.audiobook`), in accordance with GNU GPL-3.0 Sections 5(a) & 6 and BigScience Open RAIL-M Section III Paragraph 4.

## 1. eSpeak-NG (`ru_rules` Russian Stress Patch, GPL-3.0)

* **Upstream Project:** [espeak-ng/espeak-ng](https://github.com/espeak-ng/espeak-ng)
* **License:** GNU General Public License, Version 3.0 (`GPL-3.0`, https://www.gnu.org/licenses/gpl-3.0.html)
* **Modification Notice (Modified in 2026):**
  The Russian phoneme rule dictionary (`dictsource/ru_rules`) compiled into Lector's bundled `espeak-ng-data` package includes a focused 2026 patch (`// LECTOR_U0301_PATCH_V1`) so explicit Unicode combining acute stress markers (`U+0301`) on Russian genitive adjective/pronoun endings (`-о́го` / `-е́го`) map cleanly to the natural `-во` pronunciation instead of hard `-го`.

### Exact Patch Applied to `dictsource/ru_rules`

Anchored immediately after `  _все) г (о_   v`:

```text
  _все) г (о_   v
        // LECTOR_U0301_PATCH_V1
    Cо́) г (о_   v
    Cе́) г (о_   v
  _мое́) г (о_   v
 _твое́) г (о_   v
 _свое́) г (о_   v
   _е́) г (о_   v
```

### Build Method

Lector applies `patch_ru_rules` directly to upstream `dictsource/ru_rules` and compiles `ru_dict` using the unmodified upstream `espeak_CompileDictionary` routine from `sherpa-onnx` / `espeak-ng` before packaging `espeak-ng-data.tar.bz2`. Complete corresponding source and assistance are also available upon request via [support@lector.page](mailto:support@lector.page).

## 2. piper-phonemize (`GPL-3.0`)

* **Upstream Source Repository:** [csukuangfj/piper-phonemize](https://github.com/csukuangfj/piper-phonemize) (forked from [rhasspy/piper-phonemize](https://github.com/rhasspy/piper-phonemize))
* **License:** GNU General Public License, Version 3.0 (`GPL-3.0`)
* **Integration Runtime:** Dynamically loaded via `sherpa-onnx` (`Apache-2.0`) C API / Dart FFI (`libpiper_phonemize`) for local phoneme tokenization.

## 3. Supertonic 3 TTS (`MIT` Code / `BigScience Open RAIL-M` Weights)

* **Upstream Project:** [supertone-inc/supertonic](https://github.com/supertone-inc/supertonic)
* **Code License:** MIT License
* **Model Weights License:** BigScience Open RAIL-M License (https://huggingface.co/spaces/bigscience/license)
* **Use-Based Restrictions (Attachment A Flow-Down):** Use and redistribution of the embedded Supertonic 3 model weights are subject to the BigScience Open RAIL-M Attachment A Use-Based Restrictions (prohibiting unlawful, harmful, deceptive, defamatory, or impersonation uses), as incorporated into Section 1 of Lector's Terms of Service ([https://lector.page/terms.html](https://lector.page/terms.html)).
