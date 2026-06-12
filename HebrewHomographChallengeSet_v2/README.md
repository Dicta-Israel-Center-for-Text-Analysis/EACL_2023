# Hebrew Homograph Challenge Set — v2 (corrected)

A benchmark for Hebrew diacritization (nikud) of ambiguous **homographs**. Each top-level folder is
one consonantal homograph (e.g. `אהבה`); each file inside it is one correct vocalization
(e.g. `אַהֲבָה.txt`, `אָהֲבָה.txt`). Every line is a sentence with the target homograph marked
`«…»`; the **file name is the gold vocalization** for that occurrence.

**v2** corrects diacritization errors present in v1 and adds vocalization forms that v1 did not
distinguish. See the accompanying paper (citation below) for methodology.

## Human-verified gold standard (benchmark)
`gold_standard.csv` provides a human-verified gold standard covering **7,241 sentences**
across **15 homograph files (12 homograph groups)**, with
**271 confirmed diacritization errors** and **per-error difficulty annotations**
(Easy/Medium/Hard/Undetected) derived from cross-system detection rates. Use it as a benchmark for
future experiments.
- `gold_standard.csv` — every sentence labeled `Correct` / `Error` / `Other`, with `correct_form`,
  and `difficulty` + `detection_rate_pct` for each error.
- `focused_difficulty.csv` — the 271 errors only (difficulty + detection-rate view).
- `focused_set/<file>.txt` — the 15 files in split form (`S#: sentence`, homograph
  marked `«…»` with the gold reading, no morphology/dictionary headers); `gold_standard.csv`'s
  `file` + `Sentence_ID` index into these.

## Corrected corpus
- `<homograph>/<form>.txt` — corrected sentences, exactly one homograph marked `«…»` per line.
- `CHANGES_v2.csv` — full change manifest: every re-file / omission with source/target form and reason.

## What changed from v1
- **Marker**: `‡…‡` (v1) → `«…»` (v2).
- **Original letters are never changed** — only the gold vocalization (which form-file a sentence
  belongs to) is corrected; the marked token keeps its original (maleh) spelling.
- **Corrections applied**: 5,622 sentences re-filed to their correct vocalization form.
- **New forms**: 68 vocalization forms not in v1 added as new files (e.g. `אֶמְרֶה`, `אָמָרֶה`).
- **Removed from the corpus**: 457 sentences — ambiguous/other (411),
  letter-level typos (33), reviewer-removed (10),
  no marked homograph (3). *(The gold standard above still covers all
  7,241 focused sentences, including these, with their labels.)*
- **Result corpus**: 149,659 sentences across 75 homographs and 246 form-files.

## Methodology (summary)
1. **Focused gold standard** — 15 files (7,241 sentences) exhaustively
   reviewed by a human expert; 271 errors confirmed, each tagged by detection
   difficulty.
2. **Full-corpus triage** — remaining files screened by LLM passes (Gemini 3 Pro and Gemini 3.1 Pro,
   a double-run union for recall, alongside other models); every flagged candidate adjudicated by a
   human expert. Approved corrections applied, rejected kept, ambiguous/typo cases removed.

## Difficulty distribution (focused errors)
Easy 114 · Medium 111 · Hard 41 · Undetected 5.

## Technical notes
- Each line contains a single sample; the target homograph is delimited by Hebrew guillemets `«…»`
  (v1 delimited it with a double-dagger `‡…‡` — v2 switches to `«…»`).
- Corpus files carry no morphology/dictionary headers and no sentence IDs. `focused_set/` files
  additionally carry a stable `S#:` id per line, which `gold_standard.csv` references.

## License
This dataset is for educational / academic, non-commercial purposes only.

## Citation
If you use this corrected set, please cite both the audit paper (which produced v2) and the original
challenge-set paper:

- Hillel Gershuni and Avi Shmidman, "Human-AI Annotation Error Auditing for Hebrew Diacritization with
  Frontier LLMs", Proceedings of ACL 2026.
- Avi Shmidman, Cheyn Shmuel Shmidman, Dan Baraket, Moshe Koppel, Reut Tsarfaty, "Do Pretrained
  Contextual Language Models Distinguish between Hebrew Homograph Analyses?", Proceedings of EACL 2023.
