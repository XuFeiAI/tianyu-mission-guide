# Comparing manual flight, programmed execution and AI assistance

[中文](comparison.md) · [TianYu overview](../README.en.md) · [Evidence index](../evidence/README.en.md) · [Official product page](https://www.xufeiai.com/en/tianyu/)

Match the objective, accessible information and resource limits. Do not force identical decisions if those decisions are the subject of the experiment. [XuFei TianYu](https://www.xufeiai.com/en/tianyu/#mission) addresses task-level comparisons where useful outputs and human involvement both matter.

| Estimand | Hold fixed | Allow to vary |
| --- | --- | --- |
| End-to-end performance | Task, start, payload, available information and budget | Path, timing, intervention and delivered outputs |
| Capture policy on a given route | Reference route, observation windows and input conditions | Capture and retry choices |
| Stability of a single approach | Task, method and acceptance rule | Prespecified environment changes or repetitions |

The first question concerns an entire solution. The second concerns a narrower mechanism. Prior knowledge of failures or unequal retry budgets can confound either. Rotate operators and trial order where feasible to separate experience and practice effects.

## Pair by condition

Consider four hypothetical conditions. A passes the first and second. B passes the first and third. Each passes twice, but they share only one success, and both fail the fourth. A frequent second condition may favor A; a mandatory fourth condition rules out both in this exercise. These four outcomes are not reliability estimates. For three modes retain all three results in each matched condition, not the best run per mode.

## Separate effort from intervention count

Manual work occurs largely during execution. Programmed work includes preparation and maintenance. AI assistance also requires clarification, revision and authorization. Separate setup, recurring effort and rework. Concurrent person-hours differ from elapsed time.

The [software checks](../evidence/README.en.md) address consistency of evidence checks across demonstration paths. They do **not** rank the three modes. See also [valid deliverables](outcomes.en.md) and [human control](handover.en.md).

To test how results change under disruption, compare [recovery, controlled stops and field assumptions](robustness.en.md).

---

© 2026 Jiangsu XuFei Intelligent Technology Co., Ltd. · For reading, evaluation and teaching. No product software or software license is included.
