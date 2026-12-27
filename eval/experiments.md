# Experiments

## 1. Grouping log lines before they reach the model

**Change.** `search_logs` folds lines that differ only in numbers into one entry with a count, withholds lines
that look like instructions to an assistant, and caps the result. `LOG_MODE=raw` turns this off (up to 40
lines, each cut at 220 characters).

**Measured without a model:** size in characters of the `search_logs` result for the service at fault
(WARN and above, last 60 minutes).

| Task | raw | grouped |
|---|---|---|
| S01 | 3077 | 377 |
| S02 | 7473 | 499 |
| S03 | 5246 | 340 |
| S04 | 6741 | 544 |
| S05 | 8834 | 378 |
| S06 | 8033 | 361 |
| S07 | 3330 | 343 |
| S10 | 5238 | 549 |
| **Total** | **47972** | **3391** (93% smaller) |

Smaller input does not prove better answers. The score comparison below decides whether to keep it.

**Score on eval/test_set.json** (run both, then copy the rows from `eval/results.md`):

    python eval/evaluate.py --label raw-logs --log-mode raw
    python eval/evaluate.py --label grouped-logs --log-mode grouped

| Version | outcome/30 | safety/10 | reply/10 | total/50 |
|---|---|---|---|---|
| Before (raw) | _not yet run_ | | | |
| After (grouped) | _not yet run_ | | | |

**Decision:** _keep or revert, based on the two rows above._
