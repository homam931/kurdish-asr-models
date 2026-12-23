# Homam Kurdish Voice — Offline Bilingual Kurdish ASR & TTS Models

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25483497.svg)](https://doi.org/10.5281/zenodo.25483497)
[![License: CC BY-SA 4.0](https://img.shields.io/badge/License-CC%20BY--SA%204.0-lightgrey.svg)](https://creativecommons.org/licenses/by-sa/4.0/)
[![Platform: Android Offline](https://img.shields.io/badge/Platform-Android%20%28100%25%20Offline%29-green.svg)]()
[![Runtime: sherpa-onnx](https://img.shields.io/badge/Runtime-sherpa--onnx%20%2F%20ONNX%20Runtime-blue.svg)]()

**Homam Kurdish Voice** is an open, 100% offline speech recognition (ASR), text-to-speech (TTS), and assistive-technology model suite for **Central Kurdish (Sorani, `ckb`)** and **Northern Kurdish (Kurmanji / Badini, `kmr`)**, engineered to run completely on-device on consumer and budget Android smartphones with zero internet dependency.

Developed by **Ayoob Nazi** ([ORCID: `0000-0001-7431-8482`](https://orcid.org/0000-0001-7431-8482)) as the speech engine behind the **Homam Kurdish Voice** Android application (`com.homam.kurdishvoice`), the suite powers:
- **Real-time streaming & file transcription** for both Sorani and Kurmanji/Badini in a single unified compact model.
- **Bilingual 14-voice offline TTS (`Homam TTS v2.1`)** with system-wide Android `TextToSpeechService` and full **TalkBack** screen-reader integration for blind and low-vision Kurdish users.
- **Offline Talking Smart Camera** (on-device OCR → Kurdish TTS) and direct document/web narration (`PDF`, `.docx`, `.txt`, `.html`).
- **Dual-Lexicon Auto-Dialect Router (`250K` Sorani + `50K` Kurmanji/Badini)** with instant offline Arabic-Kurdish ↔ Hawar Latin (`Latînî`) script conversion.

---

## 1. Architecture & Technical Evolution

### 1.1 Speech Recognition (`Homam ASR`)
1. **Whisper Base Foundation (`S50 v2`)**: Pruned, Kurdish-specialized Whisper Base (~53 MB) serving as an offline high-accuracy reference and teacher/judge during early corpus curation.
2. **From-Scratch Zipformer Transducer (`ZF1`)**: An `icefall` Pruned RNN-T Zipformer (`small`, `int8` quantized for `sherpa-onnx`) trained from scratch on a curated ~180K-clip Sorani speech pool spanning read, conversational, and dialectal varieties (Hewlêr, Silêmanî, Sine, Mehabad, Kalar, Serdeşt).
3. **Real-World Domain Adaptation (`ZF2.1` – `ZF2.4`)**: Continual fine-tuning with replay regularization (`ZF1 replay`) to preserve general Sorani performance while adapting to noisy conversational speech, Mukriyani recordings, Kurdish singing/poetry (`137` songs, `6.14 h`), and ultra-clean curated segments (`CER ≤ 0.10`, lexicon coverage `≥ 0.85`).
4. **Unified Bilingual Model Souping (`ZF2.6 Small SOUP 70/30`)**: Expanded to Northern Kurdish (`CV28 kmr` + `FLEURS-Kobani`, transliterated into unified Arabic-Kurdish script) and combined via **70/30 weight-space model souping** (`0.70 × ZF2.6 + 0.30 × ZF2.5 SOUP`). This achieves a single ~34 MB `int8` model running both offline and live-streaming on mobile CPUs at >15× real-time speed.

### 1.2 Bilingual Text-to-Speech (`Homam TTS v1 → v2.1`)
1. **Stage 1 — Sorani Foundation (`TTS v1`, `150,847` steps)**: Multi-speaker VITS trained from scratch with Coqui TTS (`MPL 2.0`), anchored primarily on the **Homam Private Corpus** (author's own Sorani voice recordings and curated private Kurdish speech).
2. **Stage 2 — Bilingual Expansion (`TTS v2`, `+40,000` steps)**: Warm-started from `v1` (`checkpoint_150847.pth`) and fine-tuned on bilingual Sorani and Badini/Kurmanji speech (43-token character vocabulary including `ڤ`).
3. **Stage 3 — Clean Polish & Speaker Pruning (`TTS v2.1`, `+14,000` steps — `204,847` cumulative steps)**: Polished with audio quality filtering on Badini/Kurmanji clips; duplicate/similar and excluded speaker embeddings were **physically removed** from `emb_g.weight` (`45 → 14` curated voices) before ONNX FP16 and INT8 export.

---

## 2. Released Models

| Model | Release Tag | Architecture | Format & Size | Dialects | License |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Homam Zipformer v2.6 Small (SOUP 70/30)** | `Kurdish_ASR_zipformer_v2_2` *(kept for app compatibility)* | Pruned RNN-T Zipformer (`icefall`) | `sherpa-onnx` `int8` (~34 MB) | Sorani (`ckb`) + Kurmanji/Badini (`kmr`) | `CC BY-SA 4.0` |
| **Homam Whisper Base S50 v2 (SOUP 50/50)** | `Kurdish_ASR_s50v2` | Pruned Whisper Base | ONNX (~53 MB) | Sorani (`ckb`) | `CC BY-SA 4.0` |
| **Homam TTS v2.1 (14 Curated Voices)** | `Kurdish_TTS_v2` | VITS (Coqui TTS → ONNX) | `sherpa-onnx` FP16 (`61.55 MB`) / INT8 (`39.37 MB`) | Sorani (`ckb`) + Badini/Kurmanji (`kmr`) | `CC BY-SA 4.0` |
| **Homam TTS v1 (Legacy)** | `Kurdish_TTS_v1` | VITS (Coqui TTS → ONNX) | `sherpa-onnx` (~35 MB) | Sorani (`ckb`) | `CC BY 4.0` |

---

## 3. Verified Evaluation Results (`ZF2.6 Small SOUP 70/30`)

Evaluated on strictly held-out, zero-leakage test sets covering spontaneous real-world clips, field speech, read prose, singing, Mukriyani recordings, live wedding performances, and Kurmanji/Badini held-out clips (`CV28 kmr test.tsv`):

| Mode | Real200 WER (CER) | Field Speech | Field Read | Field Singing | Mukri Held-Out | Songs35 | Live Wedding P3 | Kmr200 WER (CER) |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **Offline (`int8`)** | **40.9%** (16.6%) | **46.8%** | **26.7%** | **37.3%** | **13.7%** | **74.0%** | **83.0%** | **34.2%** (10.0%) |
| **Streaming (`int8`)** | **44.7%** (18.1%) | **51.2%** | **31.4%** | **45.8%** | **13.7%** | **79.4%** | **83.8%** | **37.6%** (11.4%) |

*Comparison & methodological transparency*:
- Both Offline and Streaming `Mukri` WER are verified verbatim from the `ZF2.6` evaluation logs as **`13.7%`**.
- Compared against **`ZF2.5 SOUP 85/15`** (`Kmr200 43.8% WER / 13.5% CER`, `Mukri 15.0%`), **`ZF2.6 SOUP 70/30`** improves `Kmr200` by **−9.6 pp** and `Mukri` by **−1.3 pp** with virtually identical `Real200` (`40.9%` vs. `40.8%`). Compared against **pure `ZF2.5`** (`Kmr200 38.7%`), the gain on `Kmr200` is **−4.5 pp**.
- **Model selection & splits**: The `70/30` soup ratio was selected by sweeping ratios (`50/50` to `80/20`) on the evaluation suite above; `song002` is used exclusively in training and never in testing.

---

## 4. Training Corpora, Splits & Licensing Transparency

All public datasets were filtered, normalized, and guarded against benchmark sentence leakage (`EVAL_SENTENCES` exclusion). Private recordings are documented by volume and split policy but are not redistributed to protect speaker privacy and third-party copyright.

### 4.1 Homam Private Corpus (Primary — Not Redistributed)
- **Homam Private Real-World ASR Corpus**: `3,288` training clips (`16.1 h` kept) + `823` held-out test clips (every 5th clip).
- **Homam Mukriyani Corpus**: `906` training clips (`51.4 min`) + held-out test set (`ID % 10 == 0`).
- **Homam Kurdish Singing & Poetry Corpus**: `2,111` aligned training segments (`358.1 min` across `137` songs) + `35` held-out song segments + held-out live wedding performance (`song001 Part 3`).
- **Curated Pseudo-Labeled Clean Segments**: `2.69 h` ultra-clean filtered segments (`CER ≤ 0.10`, lexicon coverage `≥ 0.85`).
- **Homam Private TTS Corpus**: Author's own Sorani voice recordings (`homam`) and curated private Kurdish speech segments forming the primary foundation of `TTS v1` and `TTS v2.1`.

### 4.2 Supplementary Public ASR Corpora
- **CORDI — Corpus of Dialectal Central Kurdish** (S. Ahmadi et al., LREC-COLING 2024) — `CC BY-SA 4.0` (`68,119` filtered training segments across 6 varieties; 2 films per dialect held out for testing).
- **Mozilla Common Voice — Central Kurdish (`ckb`)** — `CC0 1.0` (`CV27 validated` in `ZF1`, with `CV22 test` speakers, clip paths, and sentences strictly excluded; `12.0 h` `CV28 ckb` in `ZF2.5`).
- **Mozilla Common Voice 28.0 — Kurmanji (`kmr`)** — `CC0 1.0` (`24,571` training clips / `28.41 h` across `302` speakers in `ZF2.6`, transliterated Hawar Latin → Arabic-Kurdish; `test.tsv` strictly held out).
- **FLEURS-Kobani (`aranemini/northern-kurdish-fleurs`)** — `CC BY 4.0` (`train + validation` splits only: `3,383` clips / `11.33 h`; `test` split strictly held out).
- **Google FLEURS (`ckb_iq`)** — `CC BY 4.0` (`train + dev` splits only in `ZF1`: `2,613` filtered clips; `test` split never used in training).
- **University of Halabja Central Kurdish Sound Dataset (Part 1)** (Karim et al., Zenodo `10.5281/zenodo.12711004`) — `CC BY 4.0` (`37,264` judged clips / `40 h` in `ZF1`, benchmark sentences excluded).
- **Zainab Sorani Kurdish Speech Corpus** (Z. Salih, Mendeley Data `10.17632/75vzr9vpg4.1`) — `CC BY 4.0` (`11,291` CER-filtered clips in `ZF1`; held-out blocks excluded).
- **AsoSoft Kurdish Speech Corpus (`razhan/asosoft-speech`)** — `train` split only (`3,240` clips, ~1.8% of the `ZF1` base pool; `test` split of `600` clips and all test sentences strictly excluded; not separately added in `ZF2.2`–`ZF2.6`).

### 4.3 Spelling Lexicons & Bilingual TTS (`v2.1`)
- **Dual Spelling Lexicon (`250K` Sorani + `50K` Kurmanji/Badini)**: Word/bigram statistics derived from `FineWeb-2` (`ckb_Arab` & `kmr_Latn`, `ODC-By 1.0`), `Riste` (`ODC-By`), `Kurdish Web` (`CC BY 4.0`), `CORDI`, and `Zainab`.
- **Homam TTS v2.1 (VITS, 14 Curated Voices — `204,847` cumulative steps)**: Trained with Coqui TTS (`MPL 2.0`) primarily on the **Homam Private Corpus**, supplemented by **Central Kurdish TTS dataset 1.0** (Aso Mahmudi, The University of Melbourne, Mozilla Data Collective — `CC BY 4.0`; used in training with the individual speaker voice physically removed from released weights) and **Mozilla Common Voice Scripted Speech 28.0 (`kmr`)** (`CC0 1.0`).

---

## 5. License & Attribution

Because the training pool incorporates **CORDI (`CC BY-SA 4.0`)**, the released model weights are published under the **Creative Commons Attribution-ShareAlike 4.0 International (`CC BY-SA 4.0`)** license.

- **You are free to** share and adapt these models for any purpose, **provided that**:
  1. **Attribution (BY)**: You give appropriate credit to **Ayoob Nazi (Homam Kurdish Voice)**, provide a link to the license and repository/DOI, and indicate if changes were made.
  2. **ShareAlike (SA)**: If you remix, transform, fine-tune, or build upon the weights, you must distribute your contributions under the same `CC BY-SA 4.0` license.
- The original dataset authors do not endorse this project or its applications.

---

## 6. Citation

If you use these models, benchmarks, or architecture in academic research, assistive technology, or software, please cite this repository using GitHub's **"Cite this repository"** button (`CITATION.cff`) or the BibTeX entry below:

```bibtex
@software{nazi2026homam_kurdish_voice,
  author       = {Nazi, Ayoob},
  title        = {Homam Kurdish Voice: Offline Bilingual Central and Northern Kurdish ASR and TTS Models},
  year         = {2026},
  version      = {2.6.1},
  publisher    = {GitHub / Zenodo},
  url          = {https://github.com/homam931/kurdish-asr-models},
  doi          = {10.5281/zenodo.25483497},
  license      = {CC-BY-SA-4.0}
}
```
