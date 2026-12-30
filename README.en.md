# XuFei TianYu | UAV mission simulation and task validation

[中文](README.md) · [Evidence index](evidence/README.en.md) · [Official product page](https://www.xufeiai.com/en/tianyu/)

**How can teams validate a drone mission before field deployment? How can vocational schools train operators to work with automation and rehearse handovers?** [XuFei TianYu (天驭)](https://www.xufeiai.com/en/tianyu/#mission) is a simulation and validation platform for unmanned systems. Teams can compare manual, programmed and AI-assisted operations under the same brief, conditions and acceptance criteria to assess the outputs and identify when a person needs to intervene.

**Completing a route does not prove the mission is complete.** TianYu links flight tracks, actions and deliverables by run. Routes may differ, but each output must meet a requirement in the brief. When reviewing a fault, distinguish when the program requested help, when the operator made a decision and when a human command took effect.

> **Test scope | Local TianYu simulation** — After a brief disruption, the program retried and delivered every image. Under persistent failure, the same program retained prior images, requested intervention and left the mission incomplete. A separate test compared acceptance criteria for scripted manual inputs, programmed control and an offline AI-assisted example, not their performance. A request does not prove that a person took control. We did not test a live model or field reliability. [Build and measurements](evidence/README.en.md)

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
| Verify mission deliverables and the impact of operator decisions | [XuFei TianYu](https://www.xufeiai.com/en/tianyu/#review) | Actions, flight history, responses to faults and accepted outputs linked to one run |
| Flight software operating with a simulator | [PX4 SITL and Gazebo](https://docs.px4.io/main/en/sim_gazebo_gz/) | Correspondence between controller outputs and simulated state |
| Flight control development and teaching labs | [RflySim toolchain](https://rflysim.com/doc/zh/1.Start/overview.html) | Supported lab hardware and experiment types |

These are complementary questions, not a ranking, integration claim or replacement for field trials.

## What should you ask to see in a demonstration?

Keep the mission and program fixed. Change only the duration of the capture fault. Check whether a retry recovers the missing work. Open a retained image from an interrupted run and verify its origin and the mission status. Finally, ask which record shows that a human command took effect. A handover prompt alone cannot establish takeover latency. [See the TianYu test record](evidence/README.en.md)

---

© 2026 Jiangsu XuFei Intelligent Technology Co., Ltd. · For reading, internal evaluation and teaching. No product software or software license is included.
