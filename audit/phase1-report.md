# Phase 1 data feasibility audit

**Decision.** Proceed to Phase 2 with structured intake models for both domains. Finance passes all sample-size gates. IT reopening is feasible as a rare-event analysis with limited precision. Finance narrative coverage passes the count gate and supports a retrospective comparison while intake-time text provenance remains unresolved.

| Measure | CFPB finance | ServiceNow IT |
|---|---:|---:|
| Raw rows | 4,707,579 complaints | 141,712 events |
| Unique cases | 4,707,579 | 24,918 |
| Provisionally eligible cases | 701,069 | 22,742 |
| Positives in eligible cohort | 139,068 disputes (19.84%) | 271 reopenings (1.19%) |
| Provisional chronological test cases | 105,418 | 3,413 |
| Positives in provisional test | 18,567 | 34 |
| Eligible cases with non-placeholder narrative | 138,285 | No narrative field |
| Provisional test cases with narrative / positives | 44,444 / 9,692 | No narrative field |

## Finance

Audited all seven Parquet shards in the default configuration at revision `088cc7308d4afc2a880f2329d08e2f7a09188ec6`. The mirror lists CC0. The manifest records each shard's size, row count, columns and SHA-256. The snapshot contained 148,378 explicit Yes values, 619,938 explicit No values, and 3,939,263 missing or other labels. All complaint IDs were present and unique. The audit excluded 7,052 explicitly labeled rows with missing, unparseable or inverted dates. Product, issue and submission channel were populated throughout the primary eligible cohort. [Pinned snapshot](https://huggingface.co/datasets/BEE-spoke-data/consumer-finance-complaints/tree/088cc7308d4afc2a880f2329d08e2f7a09188ec6)

The primary diagnostic uses an exclusive January 24, 2017 forwarding cutoff, 90 days before the dispute option ended. Eligible dates range from December 1, 2011 to January 23, 2017. The provisional test starts July 18, 2016 and keeps each intake date intact. The available fields support a study of eventual recorded dispute. Outcome timing and completeness of follow-up cannot be verified for individual records. The CFPB describes the published narrative as the consumer's description, subject to consent and redaction. That establishes what the text represents, while row-level availability of the published version at forwarding remains unverified. [CFPB release notes](https://cfpb.github.io/api/ccdb/release-notes.html)

| Buffer before discontinuation | Eligible complaints | Disputes | Test disputes | Test disputes with text |
|---|---:|---:|---:|---:|
| 30 days | 742,266 | 145,369 | 18,604 | 9,722 |
| 60 days | 722,072 | 142,489 | 18,904 | 9,895 |
| 90 days | 701,069 | 139,068 | 18,567 | 9,692 |

The 90-day cohort exceeds the planned 5,000 cases, 200 overall positives and 100 test positives. The narrative-positive test count exceeds the planning target of 50. The narrative count checks for nonblank text and common placeholders. Narrative deduplication and the text cohort's own final split belong to Phase 2.

## IT service management

The SHA-256 of the supplied 46,212,397-byte CSV matches the proposal's audit. The local run reproduced the 24,918 incidents, 275 raw reopening positives, 22,742 eligible incidents and 271 eligible reopening positives. UCI documents the reopen counter as rejection of a resolution by the caller and lists the dataset under CC BY 4.0. [UCI dataset and attribution](https://doi.org/10.24432/C57S4H)

The audit used the earliest ordered New or Active event, required modification and reopening counts of zero at intake, and required an intake event within 60 minutes of opening and a later completed history. It used later counter increases for outcomes. Keeping tied intake timestamps on the same side of the provisional test boundary yields 3,413 test incidents and 34 reopenings. The README's row-count split had 3,412 incidents and the same 34 reopenings. There are 5,053 eligible incidents with two or more later reassignments, including 572 in the grouped-boundary test. Reassignment remains a separate secondary endpoint.

For the reopening study, use parsimonious baselines, report the test positive count with average precision and Recall@10%, and show uncertainty around paired comparisons. With 34 test positives, capturing one additional case moves Recall@10% by approximately 2.94 percentage points. Finalize a time-aware split and simple calibration protocol based on development event counts in Phase 2. Preserve reopening as the primary IT endpoint and document unstable calibration or subgroup estimates where support is sparse. Validate the intake provenance of candidate enriched fields before modeling.

## Reproduce the audit

The manifests contain aggregate counts only, including monthly counts, missing inputs, and the CFPB product breakdown. The seven source shards are staged in temporary storage. The pinned revision and checksums allow retrieval again.

From the X-ERP repo, open [phase1.ipynb](phase1.ipynb) in Jupyter with a Python kernel that has pandas and PyArrow. Set the CFPB shard path in the first code cell, then run all cells to regenerate both manifests.
