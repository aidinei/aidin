# PhishRoute v12a — secure PhishTank CDN redirect implementation amendment

Date: 2026-12-01 UTC. This amendment is after the original v11 lock, before any new PhishTank cohort has been reported.

Observed from author's Kaggle diagnostic: official `https://data.phishtank.com/data/online-valid.csv` returned HTTP 302 pointing to `https://cdn.phishtank.com` (hostname only was shared; full path was not disclosed). Original v12 downloader restricted the **final** hostname to `data.phishtank.com`, causing a false block.

The v12a implementation keeps the initial official URL and the v11 research protocol unchanged. It permits HTTPS redirect hops solely to exact hosts `data.phishtank.com` and `cdn.phishtank.com`; rejects other hosts, HTTP, embedded URL credentials, nonstandard ports, excess redirects, HTML responses, unexpected HTTP status, and CSV lacking documented PhishTank columns. It logs the delivery hostname and approved redirect-hop hosts in the sealed manifest.

SHA-256:
- Original v12 fetch implementation: `75a43e5bebbf798b85774ee7a36c29c530c8103067636630494aba87f8968404`
- Modified v12a fetch implementation: `067135a1e6aa9c06e0bd3189a4ef1578555ea775aca37f8eced46fcc6ae7cd98`
- Kaggle one-cell patch: `60c9904fc47017824c6dfab4f2d1594ebe8379056fbf5d69ac4ca2ffcf5adf6d`
- v12a delivery package ZIP: `7ab5cafe766170d765686d97ce1ebce528cce6c401acdd0fa3154e78541160c0`
- v11 scientific protocol (unchanged): `df0ee74e22c9ff48c44c1698b49d984fa1528921614882feb97069ad64ac7257`

Python syntax and synthetic approved/rejected redirect checks passed. No live provider download or future-window model result was obtained during patch preparation. This is not a new scientific protocol or validation result. First-seen dates, provenance and independent class-label review remain required.
