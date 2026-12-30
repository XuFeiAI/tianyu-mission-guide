# TianYu | Mission execution, acceptance and human decisions

[中文](README.md) · [TianYu overview](../README.en.md) · [Official product page](https://www.xufeiai.com/en/tianyu/)

[2026-12-30 · TianYu R0.17.1 | Test methods, screenshots and conditions](2026-12-30/README.en.md) · [Grouped observations (CSV: A, B and C only)](2026-12-30/observations.csv)

## What do execution, acceptance and preflight review each establish?

| Test and CSV “Module check” value | How to verify the count | Local software findings |
| --- | --- | --- |
| A · [Injected condition](../principles/robustness.en.md) | 4 conditions, each checked in 2 sets of execution records | The program recovered all images after transient blur. Persistent failure left 3 images, 2 acknowledgments and a handover prompt, with no final score. A request does not prove takeover. |
| B · [Ordered evidence](../principles/outcomes.en.md) | 6 completed sets × 7 checks each (original, 3 changes and a restoration after each) = **42 acceptance decisions** | An invalid status, a link to the wrong run or a violation of the required order led to rejection even when the total count stayed the same. |
| C · [Preflight review](../principles/handover.en.md) | 6 offline tasks × 6 review conditions each = **36 preflight decisions** | Changing requirements invalidated the old review. A new review restored clearance. No actual reviewer or flight was involved. |

**To verify the totals:** Filter the CSV by “Module check” and sum “Groups” for each test separately. Each “restore” row in B reverses a different change and counts separately. The three tests use different units. Do not add their counts or interpret them as flights.

## D · [Do three modes apply the same acceptance criteria?](../principles/comparison.en.md)

**Separate test, summarized here and not included in the CSV.** On the same date and build, we tested scripted manual inputs, programmed control and an offline AI-assisted example at two execution rates each. Each set covered the original, a missing item, substitution by a duplicate, an order swap, an item assigned to another run and restoration. The count is 3 modes × 2 rates × 6 record conditions = **36 cross-mode acceptance decisions**.

All six sets accepted only the original and restored records. An isolated rerun agreed. This tests the criteria for ordered deliverables, not which mode performs best. C and D have equal counts but answer different questions: C checks clearance to start; D checks outputs. The 42 decisions in B are also separate from D.

These are local XuFei software checks. They do not measure field reliability, human takeover time, sensor recognition or a live model.

---

© 2026 Jiangsu XuFei Intelligent Technology Co., Ltd. · For reading, internal evaluation and teaching. No product software or software license is included.
