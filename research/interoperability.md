# Word and memoQ implementation

Word tracked changes were reconstructed deterministically from successive translation snapshots using genuine OOXML change elements. Accept/reject endpoints were checked programmatically; the author also inspected the documents in desktop Word. These are reconstructed comparisons, not actual internal LLM editing operations or an exhaustive native Word accept/reject trial.

The CAT branch reconstructed text-only memoQ projects from the source and T0. Native bilingual RTF exports were checked for exact source and initial target text; T3 was inserted into the native export, imported into memoQ and verified through a clean target re-export. Native IDs and order were preserved for the demonstrated serialization. The workflow does not reconstruct original production CAT project metadata or establish general tag preservation. Word documents were not reimported into memoQ. memoQ status is not a proxy for textual change. A preliminary pilot required a repeat import after a whitespace discrepancy; the full runs did not require a repeat. These are implementation demonstrations, not general reliability or productivity estimates.

Tested applications: memoQ Translator Pro 12.2.41 and operator-reported Word 365 MSO Version 2611 Build 16.0.20625.20174 (64-bit). Full documents, raw logs and text-bearing artifacts are not included.

## Aggregate validation checks (full runs only)

| Check | DeepL | DeepSeek |
|---|---:|---:|
| Complete outputs (segments × stages) | 1,143 × 3 | 1,143 × 3 |
| Word projected accept/reject endpoints | 6,858/6,858 | 6,858/6,858 |
| Word accepted/plain table cells | 57,150/57,150 | 57,150/57,150 |
| Desktop Word inspection (operator) | Pass | Pass |
| memoQ baseline source and T0 | 2,286/2,286 | 2,286/2,286 |
| memoQ preimport T3 | 1,143/1,143 | 1,143/1,143 |
| memoQ first-pass clean T3 | 1,143/1,143 | 1,143/1,143 |
| memoQ changed / unchanged targets | 508 / 635 | 857 / 286 |
| memoQ successful / warning / failed documents | 1 / 0 / 0 | 1 / 0 / 0 |

The cell count includes repeated IDs across eight tables (43 unique fields). The counts are preserved from the validated experimental records; the underlying row-level evidence is not supplied.
