# Hebrew Homograph Challenge Set v2.1

This version contains **149,646 marked occurrences** across 75 Hebrew homographs and 245 vocalized forms. Each line marks one occurrence with `«…»`. The sentence preserves the original spelling, including כתיב מלא. The file name gives the reading.

## Correction to v2

Some shuffled experimental files reused sentence numbers for different examples. When we built [v2](../HebrewHomographChallengeSet_v2/), matching by number applied some review decisions to the wrong occurrences. We rebuilt v2.1 from [the original corpus](https://github.com/Dicta-Israel-Center-for-Text-Analysis/EACL_2023/tree/212b760c3d8b1d8433f616447b2154f7f628cb8e/HebrewHomographChallengeSet), matching decisions by source form, sentence and position of the marked word. We reviewed unresolved cases separately.

Compared with v2, we restored 684 original readings, changed 12 other readings, reinstated 24 wrongly omitted occurrences and excluded 37 others. We also restored the ends of two sentences that had been split at internal separators.

## Scoring

For the seven reviewed occurrences of חדר הכנה, חדר פיקוד and חדר ישיבות, both חֲדַר and חֶדֶר are correct. [accepted_readings.csv](accepted_readings.csv) identifies the alternative by folder, primary reading and one-based line number. Each sentence appears once.

The [focused benchmark](gold_standard.csv) evaluates error detection in the original labels. Score the 6,969 `Correct` and 265 `Error` records. Six records previously marked `Error` lacked a distinct usable correction and were reclassified as `Other`. Exclude all seven `Other` records from scoring. They remain in the focused files for traceability.

- [focused_set/](focused_set/) contains 7,241 sentences keyed by file and sentence number. The marked word displays the resulting reading for `Correct` and `Error` rows.
- [focused_difficulty.csv](focused_difficulty.csv) retains the original detection statistics for the 265 errors. We have not rerun the models or recomputed scores.

## Change records

[FROM_v2.csv](FROM_v2.csv) lists differences from v2. [CHANGES_v2.1.csv](CHANGES_v2.1.csv) records changes relative to v1, including all 467 omissions. We excluded very difficult or ambiguous examples when reviewers could not establish a reliable reading. Unreviewed readings inherited from v1 may still contain errors.

File line numbers start at one. The historical `stem` and `Sentence_ID` fields refer to split files. To identify an occurrence, use `id` or the original folder, form and v1 line number. Each ID is the first 18 hexadecimal characters of SHA-256 over the UTF-8 encoding of the NFC folder name, slash, NFC original form, slash, decimal v1 line number, LF and the source line with `«…»` markers and internal separators replaced by spaces.

## License
This dataset is for educational / academic, non-commercial purposes only.

## Citation
If you use this corrected set, please cite both the audit paper (which produced v2) and the original
challenge-set paper:

- Hillel Gershuni and Avi Shmidman, "Human-AI Annotation Error Auditing for Hebrew Diacritization with
  Frontier LLMs", Proceedings of ACL 2026.
- Avi Shmidman, Cheyn Shmuel Shmidman, Dan Baraket, Moshe Koppel, Reut Tsarfaty, "Do Pretrained
  Contextual Language Models Distinguish between Hebrew Homograph Analyses?", Proceedings of EACL 2023.
