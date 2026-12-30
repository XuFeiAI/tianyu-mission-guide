# A UAV mission passed simulation. What remains to be checked in the field?

[中文](robustness.md) · [TianYu overview](../README.en.md) · [Evidence index](../evidence/README.en.md) · [Official product page](https://www.xufeiai.com/en/tianyu/)

**Simulation can eliminate some unsuitable plans. A pass applies only to the tested conditions.** For pre-deployment assessment of inspection, mapping or emergency-response assignments, [XuFei TianYu](https://www.xufeiai.com/en/tianyu/) helps examine delivery criteria, handling of exceptions and human responsibilities. Ask which change in conditions could reverse a result.

## Correct software behavior versus valid field assumptions

Suppose a persistent obstruction requires a plan to preserve existing work, stop automatic submission and request a human. Feeding the software an “unavailable” state can test the response. This bypasses imaging and recognition. It cannot establish timely detection of a real obstruction.

Trace **environment → sensor output → state received by software → response → accepted deliverables**. Interpret results from the point of intervention onward. Each bypassed step needs separate evidence.

| Claim | Minimal contrast | Still missing |
| --- | --- | --- |
| Recovery from a brief interruption | Compare normal and transient cases, including cost and output | Persistent failure |
| No false completion during ongoing failure | Supply invalid inputs continuously under the same task | Field detection of failure |
| No reuse of stale results | Restore normal inputs, start a new run and verify provenance | Resuming an interrupted run |
| Human fallback is usable | Distinguish request, acknowledgement, effective control and subsequent action | Representative operators and field conditions |

## Why a pass count is not reliability

Two plans may both finish after a disruption. One needs one retry, the other three. They look equal until a tighter time budget reverses the comparison. Record completion, added effort, remaining resources and human involvement by condition. Do not combine a correct stop with a completed delivery in a single success count.

Even with known conditional success rates, overall reliability needs field frequencies. For three mutually exclusive, exhaustive conditions, weight each conditional rate by its probability and sum the products. Trying each once neither estimates the frequencies nor gives stable conditional rates. Consecutive failures may be dependent; a sustained outage is not a series of independent samples.

## Make a prediction the field can contradict

For example: “A transient failure will cost time but no deliverables. A persistent one must not count as completed delivery.” Change the test order and restore the baseline to detect carryover. In field validation, independently align detection time, actions and usable outputs. Late detection calls for checking the sensing assumption rather than simply adjusting the final score.

[TianYu software observations](../evidence/README.en.md) show different outcomes for the same program under transient and persistent disruption. They support conclusions about the response, not guarantees about sensors or human reaction. See [NASA-STD-7009](https://standards.nasa.gov/standard/NASA/NASA-STD-7009) for further reading on model and simulation credibility, not product certification.

---

© 2026 Jiangsu XuFei Intelligent Technology Co., Ltd. · For reading, evaluation and teaching. No product software or software license is included.
