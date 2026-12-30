# TianYu | Mission execution, acceptance and human decisions

[中文](README.md) · [TianYu overview](../README.en.md) · [Official product page](https://www.xufeiai.com/en/tianyu/)

[2026-12-30 · TianYu R0.17.1 | Full test record and software screens](2026-12-30/README.en.md) · [Grouped observations](2026-12-30/observations.csv)

## Was the assignment completed?

| Selection question | Local observation | Interpretation |
| --- | --- | --- |
| [Transient versus persistent failure](../principles/robustness.en.md) | The same program passed preflight. A transient blur was corrected; a persistent failure left 3 images and 2 receipts without settlement | Passing preflight does not guarantee delivery |
| [Valid outputs](../principles/outcomes.en.md) | Six completed sets, each checked as recorded and after three individual changes, each followed by restoration | 42 acceptance decisions, not 42 flights; counts alone were insufficient |
| [Human responsibility](../principles/handover.en.md) | Execution can request a human. A separate review lost validity when the requirement changed | A request is not a takeover; prior approval does not automatically carry over |

## [Can three modes share an acceptance test?](../principles/comparison.en.md)

A separate check on the same date and version used simulated manual input, programmed control and an offline AI-assisted example, each at two execution cadences. Each set tested the original, a missing item, substitution by a duplicate, an order swap, an item assigned to another run and restoration. All six sets accepted only the original and restored records. The 36 decisions agreed on isolated rerun. They concern ordered delivery, not flight counts or mode rankings. Keep them separate from the 42 decisions above.

These are local XuFei software checks. They do not measure field reliability, human takeover time, sensor recognition or a live model.

---

© 2026 Jiangsu XuFei Intelligent Technology Co., Ltd. · For reading, evaluation and teaching. No product software or software license is included.
