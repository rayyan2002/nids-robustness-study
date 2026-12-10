# Data log

Where each dataset comes from, what we checked, and the row counts our build
produced. Update this file whenever a dataset is (re)built. Row counts come
from `build_log.json`, written by `scripts/build_parquet.py`.

## Sources

| Dataset | Where to get it | Status (checked 2026-11-24) |
|---------|-----------------|-----------------------------|
| CIC-IDS2017 (MachineLearningCVE, 8 CSVs) | `MachineLearningCSV.zip` from unb.ca/cic/datasets/ids-2017.html ("Download this dataset" link at the bottom of the page, then a short form) | ✅ Downloaded from UNB and built (2026-12-10) |
| CSE-CIC-IDS2018 (10 CSVs, ~6.9 GB) | `s3://cse-cic-ids2018/Processed Traffic Data for ML Algorithms/` (public; also over HTTPS at cse-cic-ids2018.s3.ca-central-1.amazonaws.com) | ✅ Downloaded from AWS on Kaggle and built (2026-12-10) |
| Corrected CIC-IDS2017 / CSE-CIC-IDS2018 (DistriNet, KU Leuven) | intrusion-detection.distrinet-research.be (documentation, e.g. `/CNS2022/CSECICIDS2018.html`); downloads.distrinet-research.be/WTMC2021 (2017); Kaggle mirrors by `dhoogla`: "Distrinet-CIC-IDS2017" and "UNSW-Distrinet-CSE-CIC-IDS2018" | ✅ Still published (documentation page live, Kaggle mirrors exist). Per DistriNet, only `Friday-02-03-2018.csv` changed in the 2018 fix. Not yet downloaded |
| LUFlow | github.com/ruzzzzz/LUFlow, or a Kaggle mirror | Not checked yet (GitHub blocked from our container) |
| NetFlow v3 (NF-CSE-CIC-IDS2018-v3, NF-UNSW-NB15-v3, NF-ToN-IoT-v3) | staff.itee.uq.edu.au/marius/NIDS_datasets/ | Not reachable from our container; check from a browser |
| CICIoT2023 | unb.ca/cic/datasets/iotdataset-2023.html, or a Kaggle mirror | Not checked yet. **Open question for Week 1:** do the CSVs have a timestamp column? (Decides the Step 5i split.) |

**Kaggle mirrors:** before using one, compare its row counts with the
official numbers above. Some mirrors are pre-cleaned or subsampled.

### CSE-CIC-IDS2018 files (from the S3 listing)

| File | Size (bytes) | Notes |
|------|-------------:|-------|
| Wednesday-14-02-2018 | 358,223,333 | |
| Thursday-15-02-2018 | 375,945,899 | |
| Friday-16-02-2018 | 333,723,605 | |
| Thuesday-20-02-2018 | 4,054,925,350 | 84 columns: extra `Flow ID`, `Src IP`, `Src Port`, `Dst IP` (dropped by the build) |
| Wednesday-21-02-2018 | 328,893,673 | |
| Thursday-22-02-2018 | 382,636,202 | |
| Friday-23-02-2018 | 382,840,456 | |
| Wednesday-28-02-2018 | 209,249,758 | |
| Thursday-01-03-2018 | 107,842,858 | Built and checked, see below |
| Friday-02-03-2018 | 352,368,373 | The one file changed in DistriNet's corrected version |

## Build results

### CSE-CIC-IDS2018 · Thursday-01-03-2018 (test build, 2026-11-24)

| Step | Rows |
|------|-----:|
| Raw lines in CSV (excluding the first header) | 331,125 |
| Repeated header rows removed | 25 |
| Rows with NaN or ±inf removed | 2,919 |
| Written to Parquet | 328,181 (Benign 235,778; Infilteration 92,403) |
| After duplicate removal at load | 288,027 (benign 205,496; infiltration 82,531) |

Observations worth remembering:

- `Max Packet Length` reaches 65,160 bytes, far above the 1,500-byte Ethernet
  MTU. This is a capture artifact (offloading merged packets before
  CICFlowMeter saw them). Keep it in mind for Step 6, where padding is capped
  per packet.
- `Init_Win_bytes_forward` / `_backward` use -1 for "not observed".
- `protocol` takes values 0, 6 (TCP) and 17 (UDP). It is kept as metadata only,
  because CIC-IDS2017's MachineLearningCVE files have no protocol column.

### CIC-IDS2017 · full build (2026-12-10, official UNB files)

| Step | Ours | Chua & Salam's notebook |
|------|-----:|------------------------:|
| Raw rows (8 files) | 2,830,743 | 2,830,743 |
| Rows with NaN or ±inf removed | 2,867 | — |
| After removing NaN/inf | 2,827,876 | 2,827,876 |
| After removing exact duplicates | 2,520,798 | 2,520,798 |

Per-family counts after duplicate removal also match theirs exactly:
benign 2,095,057; dos_hulk 172,846; ddos_loit_2017 128,014; portscan 90,694;
dos_goldeneye 10,286; ftp_bruteforce 5,931; dos_slowloris 5,385;
dos_slowhttptest 5,228; ssh_bruteforce 3,219; bot 1,948; web_bruteforce 1,470;
web_xss 652; infiltration 36; web_sqli 21; heartbleed 11.

Note: the raw web-attack labels contain a garbled character
(`Web Attack ï¿½ Brute Force`). This is in the original files; the family
mapping ignores it.

### CSE-CIC-IDS2018 · full build (2026-12-10, official AWS files, built on Kaggle)

| Step | Rows |
|------|-----:|
| Lines in the 10 CSVs (excluding each file's first header) | 16,233,002 |
| Repeated header rows removed (Fri-16: 1, Wed-28: 33, Thu-01: 25) | 59 |
| Data rows | **16,232,943** (the published total) |
| Rows with NaN or ±inf removed | 95,760 |
| Written to Parquet | 16,137,183 |

Labels after removing NaN/inf rows. Attack counts equal the published totals
except where NaN/inf rows were dropped (FTP-BruteForce lost 6, Infilteration
1,295):

| Label | Rows |
|-------|-----:|
| Benign | 13,390,249 |
| DDOS attack-HOIC | 686,012 |
| DDoS attacks-LOIC-HTTP | 576,191 |
| DoS attacks-Hulk | 461,912 |
| Bot | 286,191 |
| FTP-BruteForce | 193,354 |
| SSH-Bruteforce | 187,589 |
| Infilteration | 160,639 |
| DoS attacks-SlowHTTPTest | 139,890 |
| DoS attacks-GoldenEye | 41,508 |
| DoS attacks-Slowloris | 10,990 |
| DDOS attack-LOIC-UDP | 1,730 |
| Brute Force -Web | 611 |
| Brute Force -XSS | 230 |
| SQL Injection | 87 |

Per-file `rows_raw - header_rows_dropped - nan_inf_rows_dropped =
rows_written` and per-file label sums were checked to add up.

### Build summary

| Dataset | Files | Rows written | After dedup | Matches expected? | Built by / date |
|---------|------:|-------------:|------------:|-------------------|-----------------|
| CIC-IDS2017 | 8 | 2,827,876 | 2,520,798 | ✅ exact match (see below) | Mac, 2026-12-10 |
| CSE-CIC-IDS2018 | 10 | 16,137,183 | (at load time) | ✅ 16,232,943 data rows, the published total | Kaggle, 2026-12-10 |
| LUFlow 2020-07 / 2021-01 | | | | | |
| Corrected CIC-IDS2017 | | | | | |
| Corrected CSE-CIC-IDS2018 | | | | | |
| NetFlow v3 (3 datasets) | | | | | |
| CICIoT2023 | | | | | |

The build script currently handles the two CIC datasets. LUFlow, NetFlow v3,
CICIoT2023 and the corrected CIC versions each need their own cleaning step,
added when they are first used.
