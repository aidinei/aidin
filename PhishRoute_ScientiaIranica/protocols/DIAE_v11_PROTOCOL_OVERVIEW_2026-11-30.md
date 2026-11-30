# PhishRoute DIAE v11 — prospective protocol

This protocol was prepared before prospective data acquisition. The full reference text is distributed in the accompanying research package. Exact protocol SHA-256: `df0ee74e22c9ff48c44c1698b49d984fa1528921614882feb97069ad64ac7257`.

## Primary fixed choices
- After UTC 2026-12-01T00:00:00 new collection only; post-lock capture is necessary but first-seen date and provenance must be recorded separately.
- Frozen four-source v7 models LR_prefix (threshold 0.9558332197850199) and HGB_full (0.93497203582998), unchanged 31 features, four nested populations P0–P3.
- Primary contrasts: P3 minus P2 FPR in the two models. 2,000 domain-paired bootstrap resamples, seed 42; 97.5% two-sided percentile intervals per comparison.
- Exact leave-one-domain-out (LODO) sign reversals and zero crossings; DIAE abstains on fragility. Baseline B2 uses adjusted cluster-CIs and class/provenance eligibility.
- Weekly study windows W01–W08 from December 1, 2026 to January 25, 2027; prediction of sign agreement from earlier to next eligible window.
- Meaningful added value requires at least 12 eligible B2 declarations, >=50% DIAE coverage among B2 declarations, lower retained-declaration error, and improved cost-0.25 paired loss. Underpowered outcomes are explicitly inconclusive.
- A data source that includes only one class introduces provider-class confounding: do not claim general deployment reliability.

This summary does not replace the hashed full protocol. Read PROTOCOL_v11_EN.md in the release package and validate its SHA-256 against the public LOCK file. No future-window outcome has been analyzed or claimed.
