# PhishRoute v13 — supplementary class-neutral metadata intake (not an amendment to DIAE v11)

Prepared 2026-12-01, following observation of the W01 PhishTank **candidate count** (24) but **before any v13 urlscan metadata were acquired or any W01 human labels/outcomes were observed** in this workflow.

This is a post-lock auxiliary collection procedure. It cannot be presented as part of the originally frozen v11 primary confirmatory sampling plan merely because it is recorded here; any resulting cohort must be labelled supplemental/exploratory unless its eligibility under v11 is independently established. The original v11 models, thresholds, estimands, cluster bootstrap, windows and decision-loss criteria are unchanged.

Approach: query only the archive **metadata** of previously completed public scans on urlscan.io under explicit provider terms and quotas; do not submit/visit suspect URLs; freeze scanned-at timestamps separately from research download timestamps (neither is necessarily first worldwide URL-seen); deterministic inclusion using URL hashes, independent of any verdict/model score/class; flag prior PhishTank URL overlaps **without selection exclusion**; retain private provenance and independent reviewer sheets with an abstention option. Negative urlscan verdict alone is never a ground-truth benign label.

Research software was checked with synthetic metadata only; no live urlscan API call, source cohort or new model predictions were produced in building this v13 archive.

### SHA-256 manifest

- Complete ZIP: `09a74655e03e59d92c4aa6719bdf8c3976f47bc6f918a30146633f48934701ec`
- `00_fetch_urlscan_metadata.py`: `403487cec2b2836c6842127388b0eb5d1773c58103f80dcb6c10118bf9c78a22`
- `01_prepare_neutral_review.py`: `ab5df771db382fcfdde22825485818e5180d349653fedd95265c1089b36f61e0`
- `02_review_status_only.py`: `2d24b287f5ed884bb59b7e2d09fa2d90eb1eada4f78edd583114da46643f5f13`
- `Run_v13_W01_in_Kaggle.ipynb`: `c326ae00707927fe8253d62b918827c471f1c9223cb0033d81d5a77b0f6fe09e`

No URL list, reviewer personal information, vendor keys, or raw snapshots are published in this note. This GitHub artifact is a version commitment and not formal preregistration or an independent scientific validation.
