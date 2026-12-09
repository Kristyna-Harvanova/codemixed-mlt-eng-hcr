# Maltese–English handwritten recipes: HTR evaluation

How well can mixed Maltese–English handwriting by a single writer be transcribed automatically?

We take scans of one person's handwritten recipe book, in which Maltese and English are mixed
(often within one line, e.g. *"200g lewż mitħun"*), build a gold transcription, and score several
handwritten text recognition (HTR) systems against it.

## Pipeline

| # | Step | Status |
|---|------|--------|
| 1 | **Collect data.** Scans the recipes. | preview photos in `data-preview/` |
| 2 | **Gold annotations.** Maltese speakers transcribe the scans *diplomatically*: exactly as written, keeping spelling errors and language mixing. | guidelines to agree |
| 3 | **Inter-annotator agreement.** ≥ 2 annotators transcribe the same subset; compare them and settle disagreements before the full gold set is made. | – |
| 4 | **Transkribus / eScriptorium.** Transcribe with a platform HTR model; find the best available model (English, multilingual, or anything covering Maltese characters). | Transkribus is down, so we use eScriptorium for now |
| 5 | **Other models.** Open-source models and LLMs (ChatGPT, Gemini, Claude), prompted to transcribe only, with no correction or normalisation. | – |
| 6 | **Evaluate.** Score every system against the gold set (BLEU, possibly TER) and compare. | – |
| 7 | *(Stretch)* **Monolingual comparison.** Maltese-only vs English-only vs mixed text, ideally in the same hand. | probably out of scope |

## Tools

- **Transkribus**: <https://transkribus.ai> (preferred; currently unavailable, introduction session TODO)
- **eScriptorium**: <https://escriptorium.readthedocs.io/en/latest/> (temporary substitute; uses the
  kraken HTR engine)

## Repository layout

```
data-preview/     first sample photos (phone pictures, not final scans)
```

Planned as the project grows:

```
data/scans/       final scans from Luca
data/gold/        gold transcriptions, one .txt per page
data/iaa/         per-annotator transcriptions of the IAA subset
outputs/<system>/ raw system output, one .txt per page, never edited by hand
guidelines.md     annotation guidelines
eval/             scoring scripts
```
