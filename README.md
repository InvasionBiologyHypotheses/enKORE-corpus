# enKORE corpus

The records that the [HiK Processor](https://github.com/InvasionBiologyHypotheses/hik-processor) builds from
Wikidata for the enKORE project, as static OAI-PMH `oai_dc` files. They are served by simple-oai-pmh on
Toolforge and harvested by BASE. This repository holds data only; the code is in the processor repository.

## Layout

| path | what |
| --- | --- |
| `oai_pmh/oai_dc/wikidata-Q<id>.xml` | one `oai_dc` record per Wikidata item. A **zero-byte** file is a deleted-record tombstone (simple-oai-pmh reports it as deleted). |
| `Template_emptied_XML.txt` | content written for a deleted record (zero bytes when absent). |
| `reduced_entries.json` | the entry list of the last full run. |
| `entries_*.json` | earlier entry lists, kept as provenance. |

## Writing to this repository

- Records are one file per item, so writers only conflict when they edit the same record.
- The processor opens a pull request (`corpus-update`) or, when configured with a token, pushes directly.
  Its commit messages look like `corpus: update 2026-12-22 (12 new, 340 changed, 5 tombstoned)` with
  `Source`, `Processor-Version` and `Items-Processed` trailers.
- Other writers: open a pull request, or push with a token if you have been given one. Keep one logical
  change per commit and say why, e.g. `corpus: fix title of Q123456 (Wikidata label wrong)`.
- Hand edits are overwritten by the next processor run unless the fix is also made in Wikidata or the processor.

Earlier history of the records (2022 to Dec 2026) is also in the processor repository's `corpus/` directory.
