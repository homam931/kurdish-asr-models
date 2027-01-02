# Homam Kurdish Voice — Offline Bilingual Kurdish ASR & TTS Models

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25483497.svg)](https://doi.org/10.5281/zenodo.25483497)
[![License: CC BY-SA 4.0](https://img.shields.io/badge/License-CC%20BY--SA%204.0-lightgrey.svg)](https://creativecommons.org/licenses/by-sa/4.0/)
[![Platform: Android Offline](https://img.shields.io/badge/Platform-Android%20%28100%25%20Offline%29-green.svg)]()
[![Runtime: sherpa-onnx](https://img.shields.io/badge/Runtime-sherpa--onnx%20%2F%20ONNX%20Runtime-blue.svg)]()

**Homam Kurdish Voice** is an open, 100% offline speech recognition (ASR), text-to-speech (TTS), and assistive-technology model suite for **Central Kurdish (Sorani, `ckb`)** and **Northern Kurdish (Kurmanji / Badini, `kmr`)**, engineered to run completely on-device on consumer and budget Android smartphones with zero internet dependency.

Developed by **Ayoob Nazi** ([ORCID: `0000-0001-7431-8482`](https://orcid.org/0000-0001-7431-8482)) as the speech engine behind the **Homam Kurdish Voice** Android application (`com.homam.kurdishvoice`, `v2.4.33`; not yet publicly released), the suite powers:
- **Real-time streaming & file transcription** for both Sorani and Kurmanji/Badini in a single unified compact model.
- **Bilingual 8-voice offline TTS (`Homam TTS v2.3`)** with system-wide Android `TextToSpeechService` and full **TalkBack** screen-reader integration for blind and low-vision Kurdish users.
- **Offline Talking Smart Camera** (on-device OCR → Kurdish TTS) and direct document/web narration (`PDF`, `.docx`, `.txt`, `.html`).
- **Dual-Lexicon Auto-Dialect Router (`250K` Sorani + `65K` Kurmanji/Badini words)** with instant offline Arabic-Kurdish ↔ Hawar Latin (`Latînî`) script conversion.

---

## 1. Architecture & Technical Evolution

### 1.1 Speech Recognition (`Homam ASR`)
The recogniser is **ZF3.2**, one bilingual Pruned RNN-T Zipformer (`small`, 23.6 million parameters, `icefall`). It was built in three steps:

1. **Base model (`ZF3`)**: trained from scratch for 30 epochs on 316,228 clips (354.1 h) of Sorani and Kurmanji/Badini together, with its own vocabulary of 500 subword units.
2. **Adaptation (`ZF3.2`)**: four epochs of fine-tuning on real-world speech, Mukriyani recordings, singing and poetry, radio clips and Kurmanji, mixed with 44.9 h of base data to limit forgetting.
3. **Weight averaging**: the released weights are 70% of the fine-tuned checkpoint and 30% of the averaged `ZF3` checkpoint.

The offline (**34.0 MB**) and streaming (**29.0 MB**) INT8 models are two exports of the same weights. **No AsoSoft recording was used to train this model.** Earlier models of this project (Zipformer v1 to v2.6, Whisper S50 v2) had AsoSoft in their training history and have been withdrawn.

### 1.2 Bilingual Text-to-Speech (`Homam TTS v1 → v2.3`)
1. **Stage 1 — Sorani Foundation (`TTS v1`, `150,847` steps)**: Multi-speaker VITS trained from scratch with Coqui TTS (`MPL 2.0`), anchored primarily on our internal TTS corpus (Sorani recordings of one consenting speaker and curated speech from Sorani radio and television broadcasts).
2. **Stage 2 — Bilingual Expansion (`TTS v2`, `+40,000` steps)**: Warm-started from `v1` (`checkpoint_150847.pth`) and fine-tuned on bilingual Sorani (including the Central Kurdish TTS dataset) and Badini/Kurmanji speech (43-token character vocabulary including `ڤ`).
3. **Stage 3 — Clean Polish & Speaker Pruning (`TTS v2.1`, `+14,000` steps — `204,847` cumulative steps)**: Polished with audio quality filtering on Badini/Kurmanji clips (`71.5 min` across 5 speakers prior to final filtering; Kurmanji TTS remains experimental). Duplicate/similar and excluded speaker embeddings were **physically removed** from `emb_g.weight` (`45 → 14` curated voices) before ONNX FP16 and INT8 export.
4. **Voice Pruning (`TTS v2.3`, no further training)**: five Sorani voices and one Badini/Kurmanji voice of v2.1 were removed because of their quality, their resemblance to the source speaker, or both (judged by the author by ear). This was done by deleting their rows from the speaker embedding matrix of the FP16 and INT8 models (`14 → 8` voices). The remaining voices are unchanged and are numbered again as Sorani 1 to 4 and Badini 1 to 4.

---

## 2. Released Models

| Model | Release Tag | Architecture | Format & Size | Dialects | License |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Homam Zipformer v3.2 (ZF3.2)** | `Kurdish_ASR_zipformer_v3_2` | Pruned RNN-T Zipformer (`icefall`) | `sherpa-onnx` `int8` (`34.0 MB` offline / `29.0 MB` streaming) | Sorani (`ckb`) + Kurmanji/Badini (`kmr`) | `CC BY-SA 4.0` |
| **Homam TTS v2.3 (8 Curated Voices)** | `Kurdish_TTS_v2` | VITS (Coqui TTS → ONNX) | `sherpa-onnx` FP16 (`61.5 MB`) / INT8 (`39.4 MB`) | Sorani (`ckb`) + Badini/Kurmanji (`kmr`, experimental) | `CC BY-SA 4.0` |

Withdrawn and replaced: Homam Zipformer v1 to v2.6, Homam Whisper models (including Base S50 v2), Homam TTS v1 and the 14- and 10-voice versions of Homam TTS (v2.1, v2.2).

The ZF3.2 files keep `small-v2` in their names (`Homam-ckb-zipformer-small-v2[-streaming]-…`) so that the application can load them without changes; the release tag gives the real version.

---

## 3. Verified Evaluation Results

### 3.1 Public Benchmarks (Sorani & Kurmanji)

The Homam model ran on a 4-thread CPU (`INT8`); the external baselines ran on an NVIDIA L4 GPU (`FP16`). All systems use greedy decoding without an external language model, and the same Kurdish text normalisation.

**Central Kurdish (Sorani): WER / CER (%)**

| Model | Device / Prec. | Size | AsoSoft (600, not used in training) | FLEURS `ckb_iq` (922, in-domain) |
| :--- | :--- | :---: | :---: | :---: |
| **Homam ZF3.2 offline** | CPU / INT8 | 34 MB | **17.72** / **3.12** | **30.92** / 9.53 |
| **Homam ZF3.2 streaming** | CPU / INT8 | 29 MB | 21.06 / 3.76 | 33.98 / 10.50 |
| `facebook/mms-1b-all` (`ckb` adapter) | GPU / FP16 | 1.9 GB | 27.70 / 4.22 | 35.62 / **7.80** |
| `rzgar/whisper-large-v3-sorani-kurdish-ckb-v2` | GPU / FP16 | 3.1 GB | 27.65 / 4.51 | 48.20 / 12.36 |

- **AsoSoft** is a cross-corpus test for ZF3.2: no AsoSoft recording was used in training, and its test sentences were removed from the base training pool. The set has 600 recordings but only 100 distinct sentences.
- **FLEURS** is an in-domain held-out test: its `train` and `dev` splits were used in training, its `test` split was not. MMS-1B-all has the lower CER on the full set because ZF3.2 writes numbers as words; on the 749 recordings without digits in the reference both have the same CER (7.0) and ZF3.2 has the lower WER (27.3 against 34.5).

**Northern Kurdish (Kurmanji / Badini, Arabic-Kurdish script): WER / CER (%)**

| Model | CV28 `kmr`, unseen speakers and sentences (`n=469`) | FLEURS-Kobani (`n=801`, in-domain) |
| :--- | :---: | :---: |
| **Homam ZF3.2 offline** | **22.65** / **6.31** | **34.80** / **13.56** |
| **Homam ZF3.2 streaming** | 27.14 / 7.85 | 37.43 / 14.54 |

The `24,571` Common Voice training clips come from the broader `validated` pool, without the clips of `test.tsv`. Of the 4,675 test clips, 3,194 still share a speaker and 3,668 a sentence with the training clips, and 200 more were used as development data. We therefore report only the **469** clips that are free of all three effects.

The Latin references are converted to Arabic script with the same rules as the training text. Earlier versions of this page and the Zenodo description of 3.2.0 used a slightly different converter for the references (the conjunction *û* and word-initial *r*), which gave higher error rates for the same outputs: 27.91 / 7.77 and 39.91 / 15.08 offline, 32.20 / 9.25 and 42.45 / 16.02 streaming.

### 3.2 Internal Development Sets (offline WER, %)

These sets were used to choose the model, so they are not independent tests. Speech, Read and Singing are very small (3.8, 7.6 and 1.6 minutes).

| Model | Real200 | Speech | Read | Singing | Mukri | Songs35 | Kmr200 |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| ZF3 (base) | 50.8 | 41.3 | 29.9 | 33.1 | 12.6 | 84.5 | 16.2 |
| **ZF3.2 (released)** | 43.9 | 43.4 | 27.8 | 38.1 | 13.5 | 69.6 | 15.6 |

### 3.3 Known Limits

- Singing, music and spontaneous Badini speech still give many errors.
- The Kurmanji training text was converted from Latin script, which usually does not mark ح, غ and ع. The raw model therefore often writes ه, خ and ئ in their place. The application corrects part of this with a word list.

---

## 4. Training Corpora, Splits & Licensing Transparency

When the base pool was built, all AsoSoft, FLEURS `ckb_iq` and Common Voice 22 test sentences were removed from its Sorani part. Earlier Whisper models of this project, some of them trained on the AsoSoft training split, were used only as **filters**: they helped to drop badly matching clips from the Zainab and Halabja corpora and to pre-select radio clips. The transcripts are those of the corpora, and the radio clips were transcribed by `ZF3` itself. Internal recordings are described by volume and split but are not redistributed, to protect speaker privacy and third-party copyright.

### 4.1 Internal Corpora (Primary — Not Redistributed)
- **Real-World ASR Pool**: Partly radio/TV; `3,288` training clips (`16.1 h` kept) + `823` held-out clips (every 5th clip, used for validation and internal tests).
- **Homam Mukriyani Corpus**: `906` training clips (`51.4 min`) + 10% held-out test.
- **Homam Kurdish Singing & Poetry Corpus**: `1,248` training segments (`6.08 h`) + `35` held-out segments.
- **Selected Radio Clips**: `933` clips (`2.13 h`), transcribed by `ZF3`.
- **Private Recordings**: `119` clips (augmented ×4).
- **Private TTS Recordings**: Sorani recordings of one consenting speaker (`56.7 min`) and curated Sorani radio/TV speech segments forming the primary foundation of the TTS models.

### 4.2 Supplementary Public ASR Corpora & References
- **CORDI — Corpus of Dialectal Central Kurdish** (S. Ahmadi, D. Q. Jaff, M. M. Ibn Alam & A. Anastasopoulos, *LREC-COLING 2024*, [aclanthology.org/2024.lrec-main.877](https://aclanthology.org/2024.lrec-main.877/)) — `CC BY-SA 4.0` (`68,119` filtered training segments across 6 varieties).
- **Mozilla Common Voice 28.0** (R. Ardila et al., *LREC 2020*, [aclanthology.org/2020.lrec-1.520](https://aclanthology.org/2020.lrec-1.520/)) — `CC0 1.0`. Central Kurdish (`ckb`): `56,795` validated clips, without the speakers, clips and sentences of the CV22 test set. Kurmanji (`kmr`): `24,571` clips (`28.5 h`), converted from Hawar Latin to Arabic-Kurdish script, without the clips of `test.tsv`.
- **FLEURS-Kobani (`aranemini/northern-kurdish-fleurs`)** (D. Q. Jaff & M. Mohammadamini, 2026, [arXiv:2603.29892](https://arxiv.org/abs/2603.29892)) — `CC BY 4.0` (`train + validation` splits only: `3,383` clips / `11.3 h`; `test` split held out).
- **Google FLEURS (`ckb_iq`)** (A. Conneau et al., 2022, [arXiv:2205.12446](https://arxiv.org/abs/2205.12446)) — `CC BY 4.0` (`train + dev` splits only: `2,613` filtered clips; `test` split held out).
- **University of Halabja Central Kurdish Sound Dataset (Part 1)** (S. Karim, A. Ali, A. Qutbaldin, S. Salih & B. Fatih, 2024, [DOI: 10.5281/zenodo.12711004](https://doi.org/10.5281/zenodo.12711004)) — `CC BY 4.0` (`145,389` filtered clips / `≈162 h`, benchmark sentences excluded).
- **Zainab Sorani Kurdish Speech Corpus** (Z. Salih, 2026, [DOI: 10.17632/75vzr9vpg4.1](https://doi.org/10.17632/75vzr9vpg4.1)) — `CC BY 4.0` (`11,291` CER-filtered clips; held-out blocks excluded).
- **AsoSoft Kurdish Speech Corpus** (H. Veisi, H. Hosseini, M. MohammadAmini, W. Fathy & A. Mahmudi, *Language Resources and Evaluation* 56(3):917–941, 2022, [DOI: 10.1007/s10579-022-09594-4](https://doi.org/10.1007/s10579-022-09594-4)) — **used for evaluation only** (`test` split, `600` clips).

### 4.3 Spelling Lexicons & Bilingual TTS (`v2.3`)
- **Dual Spelling Lexicon (`250K` Sorani + `65K` Kurmanji/Badini words)**: Word/bigram statistics derived from `FineWeb-2` (`ckb_Arab` & `kmr_Latn`, `ODC-By 1.0`), `Riste` (`ODC-By`), `Kurdish Web` (`CC BY 4.0`), `CORDI`, `Zainab`, and the **Dasinya Badini corpus** (V. A. Saeed & K. Jacksi, University of Zakho, 2026, [DOI: 10.5281/zenodo.20729060](https://doi.org/10.5281/zenodo.20729060), `CC BY 4.0`; word and word-pair counts only, spelling adapted).
- **Homam TTS v2.3 (VITS, 8 Curated Voices — `204,847` cumulative steps)**: Trained with Coqui TTS (`MPL 2.0`) primarily on our internal TTS corpus, supplemented by **Central Kurdish TTS dataset 1.0** (Aso Mahmudi, The University of Melbourne, 2025, [Mozilla Data Collective](https://mozilladatacollective.com/datasets/cmj77njd701ljmb07m97pw1p3) — `CC BY 4.0`; used in `v1` and `v2` training, with its speaker embedding physically removed from the released weights) and **Mozilla Common Voice Scripted Speech 28.0 (`kmr`)** (`CC0 1.0`).

### 4.4 TTS Voice Sources, Ethics, and Consent

Homam TTS v2.3 includes **8 curated bilingual voices** (pruned from 45 speaker embeddings in `emb_g.weight`, so that excluded voices cannot be invoked):

- **Sorani 1:** Trained on private Sorani recordings of one speaker (56.7 min), who gave consent.
- **Sorani 2 to 4:** Trained on curated speech from **Sorani radio and television broadcasts**. The broadcast speakers were not asked for consent. Voices that closely resembled their source speakers by ear were removed before release. In the author's informal listening, the remaining voices sound synthetic and no source speaker was recognised; however, an earlier WeSpeaker ResNet34 check on `v1` measured cosine similarities of 0.60–0.75 for eight radio voices (indicating partial resemblance), and this check has not been repeated on the released voices.
- **Badini 1 to 4 (Kurmanji/Badini, experimental):** Trained on **Mozilla Common Voice 28 (`kmr`, CC0 1.0)** (71.5 min across the five speakers of v2.1 prior to final quality filtering). Contributors were not asked individually about voice synthesis.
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
@software{nazi2027homam_kurdish_voice,
  author       = {Nazi, Ayoob},
  title        = {Homam Kurdish Voice: Offline Bilingual Central and Northern Kurdish ASR and TTS Models},
  year         = {2027},
  version      = {3.2.0},
  publisher    = {GitHub / Zenodo},
  url          = {https://github.com/homam931/kurdish-asr-models},
  doi          = {10.5281/zenodo.25483497},
  license      = {CC-BY-SA-4.0}
}
```
