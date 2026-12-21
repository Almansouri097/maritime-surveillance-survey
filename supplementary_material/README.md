# Supplementary material

Survey: AI for maritime surveillance under cybersecurity regulation.

Abstracts are not included, because the database licences do not allow them to be redistributed. Every record is identified by its title and, where available, its DOI.

## S1_screening_decisions.csv (4,636 records)

Every record retrieved by the search, after duplicates were removed, with its screening decision.

- `record`: identifier used in S2.
- `source`: database from which the record was kept (IEEE Xplore first when a record was found in both).
- `found_by`: `wider search only`, `first database search` (also retrieved by the narrower query of 2 December 2026), or `earlier search, retrieved again`.
- `decision`:
  - `I`: included (1,027).
  - `E1`: not maritime (512).
  - `E2`: not a peer-reviewed paper (83).
  - `E3`: maritime but outside scope (2,859).
  - `E4`: not in English (153).
  - `X`: excluded at eligibility, no AIS or RADAR data (2).
- `reason`: the reason recorded at screening.
- `method`: `automatic rule` for records excluded by rule (no maritime term in title or abstract, document type, or language), otherwise `title/abstract, AI-assisted`. In the random sample of 200 records, `checked by the first author` marks agreement on inclusion or exclusion, and `decided by the first author` marks the 29 disagreements the author settled. `topic re-check` marks 16 further records on radio emitter identification, whose decisions were proposed by an AI model and checked by the first author.
- `topic`: main topic of the included studies (see S2).

## S2_included_studies.csv (1,027 studies)

The included studies.

- `topic`: the first topic, in the order integrity, anomaly/illegal, fusion/association, deployment, clustering/routes, whose keywords the title contains. Studies on RADAR without AIS or fusion are counted under `radar`; the rest are `other`. The assignment is approximate.
- `discussed`: `True` for the 164 studies discussed in the survey and listed in its Table I. `bib_key` gives the key in the survey's bibliography.
- `mentions_*`: whether the title or abstract contains terms indicating real data, simulated data, public data or code, a generalization or held-out test, attacks or spoofing, both RADAR and AIS, and latency or real-time operation. These are keyword mentions, not verified properties.

## S3_quality_appraisal.csv (191 works)

The works discussed in the survey (its Table I) and their appraisal.

- `origin`: database search or other source.
- `evaluation_data`: R real, S simulated only, M both, ? not stated in the abstract.
- `generalization_test`: Y when a held-out or cross-domain test is reported.
- `public_data_or_code`: Y when a public dataset is used or data or code are released.
- `appraised`: False for reviews, regulatory texts, and design papers without an evaluation.

## S5_quantitative_synthesis.csv (1,016 studies)

The values behind the survey's quantitative synthesis table, for the included studies with an abstract.

- `data`: evaluation data mentioned in the title or abstract (real, simulated, real and simulated, not stated).
- Metric columns (`accuracy, F1, precision/recall`, `AUC/ROC`, `position error`, `detection rate, false alarms, mAP`, `clustering indices`, `tracking (MOTA, OSPA)`, `runtime`): whether the title or abstract names a metric of that family.
- `vessels`, `period_days`: dataset size stated in the abstract (number of vessels, observation period in days). Candidates were found with number patterns and each was read in context; blank when not stated.

## S4_search_queries.txt

The exact queries, dates, and number of records per query.
