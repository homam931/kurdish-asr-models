# Homam Kurdish Voice — Offline Bilingual Kurdish ASR & TTS Models

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25483497.svg)](https://doi.org/10.5281/zenodo.25483497)
[![License: CC BY-SA 4.0](https://img.shields.io/badge/License-CC%20BY--SA%204.0-lightgrey.svg)](https://creativecommons.org/licenses/by-sa/4.0/)
[![Platform: Android Offline](https://img.shields.io/badge/Platform-Android%20%28100%25%20Offline%29-green.svg)]()
[![Runtime: sherpa-onnx](https://img.shields.io/badge/Runtime-sherpa--onnx%20%2F%20ONNX%20Runtime-blue.svg)]()

**Homam Kurdish Voice** is an open, 100% offline speech recognition (ASR), text-to-speech (TTS), and assistive-technology model suite for **Central Kurdish (Sorani, `ckb`)** and **Northern Kurdish (Kurmanji / Badini, `kmr`)**, engineered to run completely on-device on consumer and budget Android smartphones with zero internet dependency.

Developed by **Ayoob Nazi** ([ORCID: `0000-0001-7431-8482`](https://orcid.org/0000-0001-7431-8482)) as the speech engine behind the **Homam Kurdish Voice** Android application (`com.homam.kurdishvoice`, `v2.4.22`), the suite powers:
- **Real-time streaming & file transcription** for both Sorani and Kurmanji/Badini in a single unified compact model.
- **Bilingual 14-voice offline TTS (`Homam TTS v2.1`)** with system-wide Android `TextToSpeechService` and full **TalkBack** screen-reader integration for blind and low-vision Kurdish users.
- **Offline Talking Smart Camera** (on-device OCR → Kurdish TTS) and direct document/web narration (`PDF`, `.docx`, `.txt`, `.html`).
- **Dual-Lexicon Auto-Dialect Router (`250K` Sorani + `50K` Kurmanji/Badini)** with instant offline Arabic-Kurdish ↔ Hawar Latin (`Latînî`) script conversion.

---

## 1. Architecture & Technical Evolution

### 1.1 Speech Recognition (`Homam ASR`)
1. **Pruned Whisper Base (`S50 v2`)**: Sorani-only Whisper Base fine-tuned with a pruned 1,132-token Kurdish vocabulary and 50/50 weight soup (`55.87 MB` INT8 ONNX for `sherpa-onnx`), serving as a complementary high-accuracy Sorani model (requires raising `max_tokens_per_second` above `sherpa-onnx`'s default `6`; `v2.4.22` uses `20` in production and `30` in evaluation).
2. **From-Scratch Zipformer Transducer (`ZF1`)**: An `icefall` Pruned RNN-T Zipformer (`small`, `int8` quantized for `sherpa-onnx`) trained from scratch on a curated ~180K-clip Sorani speech pool spanning read, conversational, and dialectal varieties (Hewlêr, Silêmanî, Sine, Mehabad, Kalar, Serdeşt).
3. **Replay-Regularized Domain Adaptation (`ZF2.0` – `ZF2.5`)**: Parallel fine-tuning runs starting from the averaged `ZF1` checkpoint (epochs 24–30) with `ZF1` replay regularization on real-world conversational speech, Mukriyani recordings, Kurdish singing/poetry (`137` songs, `5.97 h`), and ultra-clean curated segments (`CER ≤ 0.10`, lexicon coverage `≥ 0.85`).
4. **Unified Bilingual Model Souping (`ZF2.6 Small SOUP 70/30`)**: Expanded from the same `ZF1` checkpoint with Northern Kurdish (`CV28 kmr` + `FLEURS-Kobani`, transliterated into unified Arabic-Kurdish script) and combined via **70/30 weight-space model souping** (`0.70 × ZF2.6 + 0.30 × ZF2.5 SOUP`). Exported to INT8 ONNX, the model occupies **34.03 MB** (offline) and **28.96 MB** (streaming).

### 1.2 Bilingual Text-to-Speech (`Homam TTS v1 → v2.1`)
1. **Stage 1 — Sorani Foundation (`TTS v1`, `150,847` steps)**: Multi-speaker VITS trained from scratch with Coqui TTS (`MPL 2.0`), anchored primarily on our internal TTS corpus (author's own Sorani voice recordings and curated speech from Sorani radio and television broadcasts).
2. **Stage 2 — Bilingual Expansion (`TTS v2`, `+40,000` steps)**: Warm-started from `v1` (`checkpoint_150847.pth`) and fine-tuned on bilingual Sorani (including the Central Kurdish TTS dataset) and Badini/Kurmanji speech (43-token character vocabulary including `ڤ`).
3. **Stage 3 — Clean Polish & Speaker Pruning (`TTS v2.1`, `+14,000` steps — `204,847` cumulative steps)**: Polished with audio quality filtering on Badini/Kurmanji clips (`71.5 min` across 5 speakers prior to final filtering; Kurmanji TTS remains experimental). Duplicate/similar and excluded speaker embeddings were **physically removed** from `emb_g.weight` (`45 → 14` curated voices) before ONNX FP16 and INT8 export.

---

## 2. Released Models

| Model | Release Tag | Architecture | Format & Size | Dialects | License |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Homam Zipformer v2.6 Small (SOUP 70/30)** | `Kurdish_ASR_zipformer_v2_2` *(kept for app compatibility)* | Pruned RNN-T Zipformer (`icefall`) | `sherpa-onnx` `int8` (`34.03 MB` offline / `28.96 MB` streaming) | Sorani (`ckb`) + Kurmanji/Badini (`kmr`) | `CC BY-SA 4.0` |
| **Homam Whisper Base S50 v2 (SOUP 50/50)** | `Kurdish_ASR_s50v2` | Pruned Whisper Base (`1,132`-tok vocab) | `sherpa-onnx` `int8` (`55.87 MB`) | Sorani (`ckb`) | `CC BY-SA 4.0` |
| **Homam TTS v2.1 (14 Curated Voices)** | `Kurdish_TTS_v2` | VITS (Coqui TTS → ONNX) | `sherpa-onnx` FP16 (`61.55 MB`) / INT8 (`39.37 MB`) | Sorani (`ckb`) + Badini/Kurmanji (`kmr`, experimental) | `CC BY-SA 4.0` |
| **Homam TTS v1 (Legacy)** | `Kurdish_TTS_v1` | VITS (Coqui TTS → ONNX) | `sherpa-onnx` (~35 MB) | Sorani (`ckb`) | `CC BY 4.0` |

---

## 3. Verified Evaluation Results

### 3.1 Public Benchmarks (Sorani & Kurmanji)

Homam models were evaluated on a 4-thread x86 CPU (`INT8`, greedy decoding, no external LM); external baselines were evaluated on an NVIDIA L4 GPU (`FP16`, greedy decoding) with identical Kurdish text normalization. `FLEURS` and `AsoSoft` are **in-domain held-out** test sets for Homam models (their training splits entered earlier checkpoints; 0 of 600 AsoSoft test sentences overlap with its training split).

**Central Kurdish (Sorani) — WER / CER (%)**

| Model | Device / Prec. | Size | FLEURS `ckb_iq` (922) | AsoSoft (600, in-domain) |
| :--- | :--- | :---: | :---: | :---: |
| **Homam ZF2.6 Offline** | CPU / INT8 | 34 MB | **28.49** / 8.80 | 21.14 / 3.89 |
| **Homam ZF2.6 Streaming** | CPU / INT8 | 29 MB | 31.64 / 9.89 | 23.79 / 4.44 |
| **Homam Whisper S50 v2** (`tps=30`) | CPU / INT8 | 56 MB | 36.84 / 11.22 | **17.95** / **2.81** |
| `facebook/mms-1b-all` (`ckb` adapter) | GPU / FP16 | 1.9 GB | 35.62 / **7.80** | 27.70 / 4.22 |
| `rzgar/whisper-large-v3-sorani-kurdish-ckb-v2` | GPU / FP16 | 3.1 GB | 48.20 / 12.36 | 27.65 / 4.51 |

**Northern Kurdish (Kurmanji / Badini, unified Arabic-Kurdish script) — WER / CER (%)**

| Model | CV28 `kmr` Disjoint (`n=469`, unseen speakers & sentences) | CV28 `kmr` All (`n=4,675`, full test set — speaker & sentence overlap) | FLEURS-Kobani (`n=801`) |
| :--- | :---: | :---: | :---: |
| **Homam ZF2.6 Offline** | **40.43** / **11.62** | 35.72 / 10.86 | **51.23** / **17.81** |
| **Homam ZF2.6 Streaming** | 45.88 / 13.56 | 40.72 / 12.72 | 54.86 / 19.36 |

*Kurmanji CV28 overlap audit*: Although `test.tsv` clips were excluded clip-by-clip from training, the `24,571` training clips (`302` speakers) came from the broader `validated` pool rather than the official train split, resulting in `166` of `458` test speakers (`3,194` clips) and `3,668` test sentences overlapping with training (plus `200` test clips used to choose the 70/30 soup ratio). Removing all three leaves **`n=469`** strictly unseen clips (**`40.43% WER / 11.62% CER`** offline; **`45.88% / 13.56%`** streaming), which is reported as our primary `CV28 kmr` metric.

### 3.2 Internal Development & Soup-Selection Suite (`ZF2.6 Small SOUP 70/30`)

Evaluated on internal held-out Sorani sets and `200` `CV28 kmr` development clips (`Kmr200`) used to sweep the soup ratio (`50/50` to `80/20`):

| Mode | Real200 WER (CER) | Field Speech | Field Read | Field Singing | Mukri Held-Out | Songs35 | Live Wedding P3 | Kmr200 WER (CER) |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **Offline (`int8`)** | **40.9%** (16.6%) | **46.8%** | **26.7%** | **37.3%** | **13.7%** | **74.0%** | **83.0%** | **34.2%** (10.0%) |
| **Streaming (`int8`)** | **44.7%** (18.1%) | **51.2%** | **31.4%** | **45.8%** | **13.7%** | **79.4%** | **83.8%** | **37.6%** (11.4%) |

*Soup trade-off*: Relative to the preceding Sorani-focused soup, 70/30 bilingual souping lowered `Kmr200` WER from **70.8% → 34.2%**, while `Real200` changed from **40.1% → 40.9%** and conversational `Field Speech` changed from **42.5% → 46.8%**. `song002` is used exclusively in training and never in testing.

---

## 4. Training Corpora, Splits & Licensing Transparency

Public Sorani datasets were filtered, normalized, and guarded against benchmark sentence leakage (`EVAL_SENTENCES` exclusion). Internal recordings are documented by volume and split policy but are not redistributed to protect speaker privacy and third-party copyright.

### 4.1 Internal Corpora (Primary — Not Redistributed)
- **Real-World ASR Pool**: Partly radio/TV; `3,288` training clips (`16.1 h` kept) + `823` held-out clips (every 5th clip, used for validation and internal tests).
- **Homam Mukriyani Corpus**: `906` training clips (`51.4 min`) + held-out test set (`ID % 10 == 0`).
- **Homam Kurdish Singing & Poetry Corpus**: `2,111` aligned training segments (`358.1 min` across `137` songs) + `35` held-out song segments + held-out live wedding performance (`song001 Part 3`).
- **Curated Pseudo-Labeled Clean Segments**: `2.69 h` ultra-clean filtered segments (`CER ≤ 0.10`, lexicon coverage `≥ 0.85`).
- **Private TTS Recordings**: Author's own Sorani voice recordings (`homam`, `56.7 min`) and curated Sorani radio/TV speech segments forming the primary foundation of `TTS v1` and `TTS v2.1`.

### 4.2 Supplementary Public ASR Corpora & References
- **CORDI — Corpus of Dialectal Central Kurdish** (S. Ahmadi, D. Q. Jaff, M. M. Ibn Alam & A. Anastasopoulos, *LREC-COLING 2024*, [aclanthology.org/2024.lrec-main.877](https://aclanthology.org/2024.lrec-main.877/)) — `CC BY-SA 4.0` (`68,119` filtered training segments across 6 varieties; 2 films per dialect held out for testing).
- **Mozilla Common Voice 27.0 — Central Kurdish (`ckb`)** (R. Ardila et al., *LREC 2020*, [aclanthology.org/2020.lrec-1.520](https://aclanthology.org/2020.lrec-1.520/)) — `CC0 1.0` (`58,063` validated clips in `ZF1`, with `CV22 test` speakers, clip paths, and sentences excluded).
- **Mozilla Common Voice 28.0 — Kurmanji (`kmr`)** (R. Ardila et al., *LREC 2020*, [aclanthology.org/2020.lrec-1.520](https://aclanthology.org/2020.lrec-1.520/)) — `CC0 1.0` (`24,571` training clips / `28.41 h` across `302` speakers from `validated` pool in `ZF2.6`, transliterated Hawar Latin → Arabic-Kurdish; `test.tsv` clip paths excluded; speaker/sentence overlap audited in Section 3.1).
- **FLEURS-Kobani (`aranemini/northern-kurdish-fleurs`)** (D. Q. Jaff & M. Mohammadamini, 2026, [arXiv:2603.29892](https://arxiv.org/abs/2603.29892)) — `CC BY 4.0` (`train + validation` splits only: `3,383` clips / `11.33 h`; `test` split held out).
- **Google FLEURS (`ckb_iq`)** (A. Conneau et al., 2022, [arXiv:2205.12446](https://arxiv.org/abs/2205.12446)) — `CC BY 4.0` (`train + dev` splits only in `ZF1`: `2,613` filtered clips; `test` split held out).
- **University of Halabja Central Kurdish Sound Dataset (Part 1)** (S. Karim, A. Ali, A. Qutbaldin, S. Salih & B. Fatih, 2024, [DOI: 10.5281/zenodo.12711004](https://doi.org/10.5281/zenodo.12711004)) — `CC BY 4.0` (`37,264` judged clips / `≈40 h` in `ZF1`, benchmark sentences excluded).
- **Zainab Sorani Kurdish Speech Corpus** (Z. Salih, 2026, [DOI: 10.17632/75vzr9vpg4.1](https://doi.org/10.17632/75vzr9vpg4.1)) — `CC BY 4.0` (`11,291` CER-filtered clips in `ZF1`; held-out blocks excluded).
- **AsoSoft Kurdish Speech Corpus** (H. Veisi, H. Hosseini, M. MohammadAmini, W. Fathy & A. Mahmudi, *Language Resources and Evaluation* 56(3):917–941, 2022, [DOI: 10.1007/s10579-022-09594-4](https://doi.org/10.1007/s10579-022-09594-4)) — `Research use` (`train` split only: `3,240` clips, ~1.8% of the `ZF1` base pool; `test` split of `600` clips and all test sentences excluded; not separately added in `ZF2.2`–`ZF2.6`; also used in the earlier `S50 v1` lineage).

### 4.3 Spelling Lexicons & Bilingual TTS (`v2.1`)
- **Dual Spelling Lexicon (`250K` Sorani + `50K` Kurmanji/Badini)**: Word/bigram statistics derived from `FineWeb-2` (`ckb_Arab` & `kmr_Latn`, `ODC-By 1.0`), `Riste` (`ODC-By`), `Kurdish Web` (`CC BY 4.0`), `CORDI`, and `Zainab`.
- **Homam TTS v2.1 (VITS, 14 Curated Voices — `204,847` cumulative steps)**: Trained with Coqui TTS (`MPL 2.0`) primarily on our internal TTS corpus, supplemented by **Central Kurdish TTS dataset 1.0** (Aso Mahmudi, The University of Melbourne, 2025, [Mozilla Data Collective](https://mozilladatacollective.com/datasets/cmj77njd701ljmb07m97pw1p3) — `CC BY 4.0`; used in `v1` and `v2` training, with its speaker embedding physically removed from the released weights) and **Mozilla Common Voice Scripted Speech 28.0 (`kmr`)** (`CC0 1.0`).

### 4.4 TTS Voice Sources, Ethics, and Consent

Homam TTS v2.1 includes **14 curated bilingual voices** (physically pruned from 45 speaker embeddings in `emb_g.weight` prior to ONNX export so excluded voices cannot be invoked):

- **Flagship Sorani voice (`homam`, 1 voice):** Trained on the author's own Sorani recordings (56.7 min), included with consent.
- **Other Sorani voices (8 voices):** Trained on curated speech from **Sorani radio and television broadcasts**. The broadcast speakers were not asked for consent. Voices that closely resembled their source speakers by ear were removed before release. In the author's informal listening, the remaining voices sound synthetic and no source speaker was recognised; however, an earlier WeSpeaker ResNet34 check on `v1` measured cosine similarities of 0.60–0.75 for eight radio voices (indicating partial resemblance), and this check has not been repeated on the released `v2.1` voices.
- **Kurmanji/Badini voices (5 voices, experimental):** Trained on **Mozilla Common Voice 28 (`kmr`, CC0 1.0)** (71.5 min across the five released speakers prior to final quality filtering). Contributors were not asked individually about voice synthesis.
- **Excluded public TTS speaker:** The Central Kurdish TTS Dataset 1.0 (Aso Mahmudi, CC BY 4.0) was used in training (`v1` and `v2`); its speaker embedding was physically removed from the released weights.

**Responsible Use & Takedown:** No training audio or transcripts are redistributed with these models. The released voices **must not be used to imitate any real person**. Speakers or rights holders may contact the author to have their material excluded from future versions.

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
  version      = {2.6.2},
  publisher    = {GitHub / Zenodo},
  url          = {https://github.com/homam931/kurdish-asr-models},
  doi          = {10.5281/zenodo.25483497},
  license      = {CC-BY-SA-4.0}
}
```
