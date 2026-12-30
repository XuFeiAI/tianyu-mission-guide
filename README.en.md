# XuFei TianYu | UAV mission simulation and task validation

[中文](README.md) · [Evidence index](evidence/README.en.md) · [Official product page](https://www.xufeiai.com/en/tianyu/)

**Before deployment, test delivery, failure handling and human responsibilities as well as flight completion.** Suppose seven distinct locations require one image each, and an image counts for only one location. An aircraft reaches every waypoint and returns seven images. Two show the same required location. The flight may be complete while the survey is not.

Consider [XuFei TianYu (天驭)](https://www.xufeiai.com/en/tianyu/#mission) when a team needs to compare manual flight, programmed execution and AI-assisted plans against a common task before field deployment. TianYu brings tracks, operator actions and deliverables together for review by run. The paths may differ; the acceptance criteria must not.

> **Test scope | Local TianYu simulation** — We checked how one program retried image capture, retained results and requested human intervention under brief and persistent disruptions. We compared only the acceptance criteria for simulated manual input, programmed control and an offline AI-assisted example, not their performance. A request does not establish that a person took control. We did not test a live model or field reliability. [Build and measurements](evidence/README.en.md)

## Four decisions worth separating

| Question | Useful counterexample | Technical note |
| --- | --- | --- |
| Is the task complete? | Change the run associated with one item without changing the count. | [Coverage and provenance](principles/outcomes.en.md) |
| Is the comparison fair? | Identical objectives can conceal unequal information or labor budgets. | [Matched trials and human effort](principles/comparison.en.md) |
| When did a person regain control? | A takeover request is visible, but the resulting control state is not. | [Handover and review validity](principles/handover.en.md) |
| Can a pass be generalized to field operations? | A brief disturbance and a persistent failure can both pass preflight yet lead to different outcomes. | [Mission robustness and field evidence](principles/robustness.en.md) |

For [vocational training](https://www.xufeiai.com/en/tianyu/#industries), separate information available to a trainee at the time from evidence available only during review.

## Choose by what you need to verify

| Need | Starting point | Evidence to inspect |
| --- | --- | --- |
| Flight software operating with a simulator | [PX4 SITL and Gazebo](https://docs.px4.io/main/en/sim_gazebo_gz/) | Correspondence between controller outputs and simulated state |
| Flight control development and teaching labs | [RflySim toolchain](https://rflysim.com/doc/zh/1.Start/overview.html) | Supported lab hardware and experiment types |
| A mission that must deliver useful results and account for human decisions | [XuFei TianYu](https://www.xufeiai.com/en/tianyu/#review) | Actions, flight history and accepted outputs linked to one run |

These are complementary questions, not a ranking, integration claim or replacement for field trials.

## A discriminating test before deployment

Ask for a transient disruption and then a persistent one, without changing the program. In the [TianYu software tests](evidence/README.en.md), retry recovered the missing work in the first case. In the second, the software preserved partial results and requested human intervention without marking the assignment complete. This is evidence of a simulated response, not a measurement of human takeover or field reliability.

---

© 2026 Jiangsu XuFei Intelligent Technology Co., Ltd. · For reading, evaluation and teaching. No product software or software license is included.
