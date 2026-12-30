# When does takeover happen, and when does an AI-assisted plan need review?

[中文](handover.md) · [TianYu overview](../README.en.md) · [Evidence index](../evidence/README.en.md) · [Official product page](https://www.xufeiai.com/en/tianyu/)

Noticing an anomaly, requesting control, issuing an action and gaining effective control are distinct events. A click is evidence of an action. It is not by itself evidence of authority. In [TianYu training and review](https://www.xufeiai.com/en/tianyu/#industries), distinguish what the operator knew, what changed and what was delivered.

## Bound the transition

On a common clock, suppose the last sample under automation and the first sample under manual control bracket a single transition. The transition is somewhere in that interval. Request-to-confirmation time measures the wait for confirmation, not the exact transfer latency.

- A deadline inside that interval is inconclusive without more evidence.
- Continuous manual control is not an instantaneous takeover.
- A run that ends without confirmation remains unresolved. Do not silently drop it from the analysis.
- Simulation time and wall time are not interchangeable when playback can pause or accelerate.

A trainee cannot be judged on information visible only in hindsight. These are measurement principles, not claims that every event is logged by default.

## Technical checks and human decisions support different claims

An unchanged program may now be subject to a new provenance requirement. A check under the old requirement does not answer the new question. Conversely, approval does not prove technical suitability.

| Evidence | Supports | Does not establish |
| --- | --- | --- |
| Passed technical check | The tested condition was satisfied | Informed approval |
| Decision tied to current requirements | Scope of the record | Identity, decision quality or mission completion |
| Action and control state during execution | A transition may be verified | Usability of every deliverable |

The [offline check](../evidence/README.en.md) changed a review requirement while retaining the candidate program. It tests the scope of a record, not model intelligence or human reaction speed.

[A sustained interruption](robustness.en.md) illustrates the difference: the request is observable, but effective human control remains unverified.

---

© 2026 Jiangsu XuFei Intelligent Technology Co., Ltd. · For reading, evaluation and teaching. No product software or software license is included.
