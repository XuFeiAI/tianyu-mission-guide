# Why a complete track may still leave a mission unfinished

[中文](outcomes.md) · [TianYu overview](../README.en.md) · [Evidence index](../evidence/README.en.md) · [Official product page](https://www.xufeiai.com/en/tianyu/)

A track establishes where the aircraft traveled. It does not establish that the payload captured usable evidence for this run. [TianYu run review](https://www.xufeiai.com/en/tianyu/#review) connects the trajectory, actions and outputs so that the claims can be examined separately.

## Test coverage, not file count

Consider three required locations A, B and C, each requiring one legible observation. Draw a link from an item to a requirement only if the content, origin and time support that requirement. For a nonempty set of equally weighted requirements with one location per item, **coverage is the fraction of requirements with at least one valid link**. This is a conceptual measure, not the product’s scoring algorithm.

| Thought experiment | Supported claim |
| --- | --- |
| A, B, C with valid provenance | All three requirements have evidence. No conclusion follows for other areas. |
| A, A, C | Only two locations are covered. A duplicate cannot replace B. |
| A, B, C with B from an earlier flight | Two locations are supported for this run. That does not prove the aircraft skipped B. |
| B has no provenance | Two confirmed, one unresolved. Unknown is not automatically a pass or a failed operation. |

A panorama might support several requirements if reuse is allowed and each feature is legible. With independent-evidence requirements, it cannot be counted twice. Define reuse before comparing coverage.

## When order matters

Sorting an unordered catalog should not change its coverage. In contrast, confirmation before an action is different from confirmation after it. In the [tested demonstration](../evidence/README.en.md), the ordered delivery check did not accept two interchanged records. That is not a universal file-order rule.

A missing product may require another acquisition. A missing association requires provenance. A valid simulated result may still require field validation. A single score obscures those differences.

Next: [Matched comparisons](comparison.en.md) · [Handover](handover.en.md)

In a [persistent failure](robustness.en.md), preserving accepted work and declaring the mission incomplete can both be correct.

---

© 2026 Jiangsu XuFei Intelligent Technology Co., Ltd. · For reading, evaluation and teaching. No product software or software license is included.
