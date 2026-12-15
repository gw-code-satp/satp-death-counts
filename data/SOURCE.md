# Data sources

Frozen copies of the SATP coded data this paper's models read, as they were when the paper's results were computed. Source: <!-- commit -->code-satp `b6611e6c` (main)<!-- /commit -->.

| File | Contents |
|---|---|
| `satp_clean.csv` | Cleaned incident-level data, one row per incident, 2005-2016 |
| `deaths.csv` | Incident summaries with coded deaths |

[satp-data](https://github.com/gw-code-satp/satp-data) has a newer `satp_clean.csv`: 143 incident dates settled from SATP and two summaries fixed (`code-satp` #10). The paper's results use the version here. To move to newer data, run `python data/refresh_data.py` with a `satp-data` clone beside this repository, commit, and rerun what needs rerunning.
