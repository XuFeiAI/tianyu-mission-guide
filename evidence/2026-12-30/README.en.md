# TianYu R0.17.1 | Can one mission program handle both transient and persistent faults?

[中文](README.md) · [Evidence index](../README.en.md) · [TianYu](../../README.en.md)

**30 December 2026 · XuFei · Local software test**

After a temporary disruption, the program retried and delivered all seven images. When acquisition kept failing, the software retained the first three images, indicated that a person should take over and withheld the final score. The same program passed preflight checks in both cases.

This is why [XuFei TianYu](https://www.xufeiai.com/en/tianyu/) separates **checking a plan, executing a mission and accepting its outputs**. A plan can handle a fault correctly by stopping and requesting help, even though the mission remains incomplete.

## Does a clean run recover after the fault clears?

We kept the inspection task, program and acceptance criteria fixed. Only the simulated acquisition condition changed. Each run started with no evidence carried over. The last run started afresh under nominal conditions; it did not resume the interrupted run.

| Run condition, in order | Observed behavior | Images | Acknowledgments | Outcome |
| --- | --- | ---: | ---: | --- |
| Nominal | No retry | 7 | 3 | Returned and scored |
| First frame blurred, then recovered | Retried and continued | 7 | 3 | Returned and scored |
| Persistent failure | Retried, then indicated handover | 3 | 2 | Prior evidence retained, no final score |
| Nominal restored | No retry | 7 | 3 | Returned and scored |

**An acknowledgment is not an image.** At the fourth observation point in the third run, a second acknowledgment had already arrived. Only three images were on record. The acknowledgment did not count as an acceptable fourth image. A handover message also does not prove that a person took control or tell us how long a takeover took.

**Persistent failure.** The first three images remain available. The last four slots are empty.

![Persistent failure: three images and two acknowledgments. Handover indicated and no final score.](interrupted.png)

**Can the operator inspect what was already captured?** In an extra run with the same persistent fault, we opened the third retained simulation image from the results panel. This does not establish that files can be recovered after the application closes.

![Third retained image in a separate interrupted software run](retained.png)

**After recovery.** All seven slots are filled and the new run reports a return and final score.

![Fresh run after recovery: seven images, three acknowledgments and a return](restored.png)

These excerpts show the training interface in this build. Names, identifiers, time and points belong to the exercise. Image quality readings are injected inputs, not camera measurements or model accuracy.

### Cross-checks

- **Interface:** We ran the four conditions above in a local build and checked the empty initial record, images, acknowledgments and outcome of each run.
- **Execution module:** We separately ran the same program in the order above and then swapped the two fault conditions. Both sets of four runs agreed by condition on retry behavior, handover indication, image and acknowledgment counts, and whether the run received a score. A second isolated copy reproduced the observations.
- **Scope:** The module tests used stand-ins for camera and rendering output. These tests measure software behavior, not imaging quality, operator skill, online model performance, real-world reliability or a statistical success rate.

In a separate preflight check on this build, tightening the acceptance requirement invalidated the earlier clearance. Two of three test conditions passed. Keeping the tighter requirement and changing only the retry allowance brought the result back to three out of three on retest. These are preflight conditions, not flights or an operational success rate.

## Why reject a set with the right number of records?

We examined the three completed runs in each module sequence. We kept all seven records, changed one condition at a time and restored the original before the next change.

| Change | Outcome across six sets |
| --- | --- |
| Original set | All accepted |
| One item still present but marked invalid | None accepted |
| One item associated with a different run | None accepted |
| Two items exchanged where order matters | None accepted |
| Restore the original after each change | All accepted each time |

Validity, association with the correct run and required sequence are different questions. We supplied the invalid status rather than asking the software to infer it from pixels. The order check applies to this particular ordered assignment.

In a separate check on this build, scripted manual inputs, a programmed run and an offline AI-assisted example all rejected a mismatch in run association even when the number of records was unchanged. This checks an acceptance criterion; it does not rank the three methods.

## Does an unchanged program preserve an earlier review?

In a separate preflight test, the program was held constant within each of six offline tasks. Technical checks stayed positive. All six met the readiness check with complete records for the original requirements. None did when only the requirements changed and the old records were reused. Completing a new review or restoring the original requirements and matching records restored readiness for all six. Decision text was supplied by the test. No actual reviewer or flight was involved in this check.

[Download grouped observations (CSV)](observations.csv) · Each type of check has its own denominator. Groups are record sets or task groups, not flight counts. Blank entries are not applicable, not zero.

---

© 2026 Jiangsu XuFei Intelligent Technology Co., Ltd. · For reading, internal evaluation and teaching. No software or software license is included.
