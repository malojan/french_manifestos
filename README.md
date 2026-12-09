# French Manifesto Corpus

This repository compiles the electoral programmes of French political parties for
presidential, legislative and European elections, in PDF and plain-text form, and
splits them into sentences for text analysis. A version of the 2017–2024 sentences is classified
into Comparative Agendas Project (CAP) policy issues.

## Repository structure

```
index.csv             One row per document: election, year, party, document type, pages, file paths
pdf/<ELECTION>/       Original documents (PDF), 1965–2027
txt/<ELECTION>/       Text extracted from each PDF (same file name, .txt)
data/manifestos/      Sentence-level files, 2017–2024, one per election plus a combined file
data/manifestos-cap/  Combined sentences with CAP issue predictions
```

### Documents (`pdf/`, `txt/`, `index.csv`)

The collection covers presidential (`PRE`), legislative (`LEG`) and European (`EUR`)
elections from 1965 to 2027, plus a few documents published outside elections (`HORS`)
and one primary (`PRIM2017`). File names follow one pattern:

```
<ELECTION><YEAR>_<PARTY>_<TYPE>[_<detail>].pdf      e.g. PRE2022_RN_PROG.pdf, EUR2024_ECO_PF_les-ecologistes.pdf
```

| Code | Party family |
|---|---|
| `RN` | Front national / Rassemblement national |
| `LR` | RPR / UMP / Les Républicains |
| `CENTRE` | UDF / MoDem / En Marche / Renaissance / Ensemble |
| `PS` | Parti socialiste |
| `PCF` | Parti communiste français |
| `LFI` | Front de gauche / La France insoumise |
| `ECO` | Les Verts / EELV / Les Écologistes |
| `REC` | Reconquête |
| `EXG`, `SOUV`, `AUTRES` | Far left, sovereigntists, other lists |

| Type | Document |
|---|---|
| `PROG`, `PROJ` | Manifesto or party project |
| `PF` | *Profession de foi*: the official election address sent to every voter (`T1`/`T2` = first/second round) |
| `TRACT`, `MANIF`, `PLAT`, `CONV`, `LIVRET`… | Leaflets, manifestos, platforms, thematic convention documents, booklets |

`index.csv` lists every document with its election, year, party family, type, number of
pages and paths to the PDF and text files. The column `text_layer` says where the text comes from: `oui` = PDF text layer;
`ocr` = scanned document, text obtained by OCR; `faible` = scanned document without OCR,
whose `.txt` file is empty or partial.

Text files are extracted directly from the PDF text layer, without correction: expect
hyphenation, headers, page numbers and occasional layout noise.

## Sentence files (`data/manifestos/`)

| File | Election | Parties | Sentences |
|---|---|---|---|
| `PRE2017_manifestos_sentences.csv` | Presidential 2017 | FN, LFI, LR, LREM, PS | 4,042 |
| `EURO2019_manifestos_sentences.csv` | European 2019 | EELV, LFI, LR, PCF, PS, REN, RN | 2,545 |
| `PRE2022_manifestos_sentences.csv` | Presidential 2022 | EELV, LFI, LO, LR, PCF, PS, REC, REN, RN | 6,558 |
| `EURO2024_manifestos_sentences.csv` | European 2024 | EELV, LFI, LR, PCF, PS, REC, REN, RN | 4,158 |
| `LEG2024_manifestos_sentences.csv` | Legislative 2024 | ENS, FP, RN | 632 |
| `all_manifestos_sentences.csv` | All of the above | | 17,935 |

Columns:

| Column | Description |
|---|---|
| `doc` | Document identifier, `<party>_<year>` |
| `sentence_id` | Sentence identifier, `<doc>_<n>` (order within the document) |
| `election` | `PRE` (presidential), `LEG` (legislative) or `EURO` (European) |
| `year` | Election year |
| `party` | Party abbreviation |
| `sentence` | One sentence of the programme |

## CAP-classified sentences (`data/manifestos-cap/`)

The [Comparative Agendas Project](https://www.comparativeagendas.net/) (CAP) is a
codebook for classifying political texts by policy topic, designed to be applied in the
same way across countries, institutions and time. Each text is assigned one major topic,
such as Macroeconomics, Health, Environment, Immigration or Defense, which makes it
possible to measure how much attention parties or governments give to each issue and to
compare it across actors and over time.

`manifestos_cap_classified_2017_2024.csv` contains the same 17,935 sentences as
`all_manifestos_sentences.csv`, with two added columns:

| Column | Description |
|---|---|
| `policy_cap_predicted` | Predicted CAP policy issue (20 categories, e.g. Environment, Immigration, Health) |
| `policy_cap_score` | Model confidence for the predicted issue |

Issues were predicted with `poltextlab/xlm-roberta-large-french-cap-v3`, a classifier
developed by [PolTextLab](https://poltextlab.com/): an XLM-RoBERTa-large language model
fine-tuned on French political texts manually coded with the CAP codebook. Each sentence
receives the single most likely major topic. The model is no longer publicly listed on
Hugging Face. As with any automated classification, some sentences are misclassified,
so topic shares are best interpreted in aggregate (by party, election or issue) rather
than sentence by sentence.

## How the data were produced

For each election, the manifesto text files (formerly in `raw_data/`) were combined with election,
year and party information, split into sentences with `tidytext::unnest_tokens(token =
"sentences")` in R, and numbered within each document.
