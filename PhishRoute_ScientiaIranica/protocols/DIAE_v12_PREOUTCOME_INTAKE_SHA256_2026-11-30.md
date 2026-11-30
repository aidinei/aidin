# PhishRoute v12 — pre-outcome intake implementation / SHA-256 addendum

**Recorded:** 2026-11-30 UTC
**Scope:** Data provenance, passive authorized feed acquisition, two independent review sheets, and conservative pre-outcome adjudication. This is an implementation-only addition to the immutable v11 protocol. It **does not** change frozen models, thresholds, 31 URL features, policy definitions, primary contrasts, cluster resampling, weekly windows, or the v11 added-value criterion.

**Parent v11 scientific protocol SHA-256:** `df0ee74e22c9ff48c44c1698b49d984fa1528921614882feb97069ad64ac7257`

| Artifact | SHA-256 |
|---|---|
| v12 complete delivery ZIP | `c3d590d5aa533a33cb7ef5cd19f92b643bb61d23763bc2477957cda84a60cbe1` |
| SHA256SUMS.json | `d8ee6fb8fde0f4465d10c0a189ec50b3a764f442d865f2ba0d8a478429ab15ec` |
| 00_fetch_phishtank.py | `75a43e5bebbf798b85774ee7a36c29c530c8103067636630494aba87f8968404` |
| 00_seal_source.py | `28eef8b90aa4b227d11ddc1e42d2a291c5537cc9fd5508be187f0ccac36737a6` |
| 01_prepare_blind_review.py | `ca827e207e95718a68a1a530e2b28ecb53bf439eb4610654c5d2a96172077fa1` |
| 02_finalize_review.py | `ec8f5affe6c2ab35930f438198a654e2e5693a964bf40da3e9d32b6fb5066fc4` |
| test_v12.py | `aafd80e00c224c4206747988d3d63e9aa7e26aa3a8b56812a8dad40b4cd27279` |

Tests: offline synthetic unit tests passed (snapshot tampering blocked, prelock records rejected, reviewer A/B templates independent and proposed labels omitted, and simulated future acceptance path). The *live* provider fetch was not executed as of this record, and neither a real future cohort nor real future model outcomes were acquired.

**Important scientific safeguards:** A reported phishing feed supplies no benign ground truth. Domain popularity is insufficient benign evidence. Do not make up a mixed-class provider when acquiring class-exclusive feeds; preserve source/class confounding and abstain from confirmatory claims. Source terms must be reviewed before capture; do not visit listed potentially malicious URL strings.

This public hash record is not a formal journal preregistration, independent label certification, human-review completion, or proof of future effectiveness. No raw URLs, identifiable domains, tokens, or private source files are stored here.
