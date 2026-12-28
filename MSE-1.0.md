# MSE-1.0 · Scoring engine

## Project ratings

An applicable area without a score prevents a total. Closed or unavailable code is not grounds to mark Code Security inapplicable. The reviewer must reflect the limitation in a low score and explain it.

Both project packages use the weighted mean of applicable reviewer scores. A missing applicable score prevents a project total. Platform caps do not apply.

| Area | Weight |
| --- | --- |
| Code Security | 30% |
| Ownership & Control | 20% |
| Product & Team | 15% |
| Website Security | 15% |
| Liquidity & Trading | 10% |
| Community | 10% |

## Launchpads and trading platforms

Check weights range from 1 to 3. Verified and Info retain 100%, Minor 80%, Medium 50%, Major 25% and Critical 0% of the check weight.

1.  Rate an area only when all key checks are resolved and at least two thirds of its weight is determined.
2.  Require rated areas covering at least 80% of applicable weight, including every core area.
3.  An open Critical caps the total at 49. An open Major in a core area caps it at 79.

Exclude checks that genuinely do not apply. Unknown checks remain in the coverage denominator. For a qualifying area, divide retained weight by determined weight, then multiply by 100. Combine scored areas in proportion to their weights. A weighted average can be high even when coverage is limited, so report both.

## Worked example

Assume four checks with weights 3, 3, 2 and 2. A Major on the third retains 0.5 of its two points. The area earns 8.5 out of 10, or 85. If this is a core area, the unresolved Major caps the overall platform score at 79.

## Grade thresholds

AAA ≥ 93 · AA ≥ 87 · A ≥ 80 · BBB ≥ 70 · BB ≥ 60 · B ≥ 50 · C below 50.

Not rated means insufficient evidence. It carries no numeric value.

## Independent evidence · TP-1.1

Within each applicable module, divide the weight of determined checks backed by measurement or independent evidence by the total determined weight. Combine the shares using applicable module weights. A disclosure alone can establish what the operator says.

| Independent share | Confidence | Effect on eligible score |
| --- | --- | --- |
| 0% | Low | Not rated |
| Above 0%, below 30% | Low | Maximum 79 |
| 30% to below 60% | Medium | No additional evidence cap |
| 60% or higher | High | No additional evidence cap |

For a combined launchpad and trading product, shared checks count once. Core areas from both assessments apply, and trading evidence determines confidence.

## Launch Security

| Component | Weight |
| --- | --- |
| Sale rules & allocation | 40% |
| Distribution & vesting | 30% |
| Liquidity & launch mechanics | 30% |

Use a dated launch and a supported sale model. Every applicable component must qualify. Take the mean of eligible launch scores only when at least two and at least two thirds of the sample qualify. Launch Security has no letter grade. A shortfall leaves it Not rated.

Example · Two eligible launches at 80 and 90 out of three sampled give 85 before limits. One eligible launch out of three gives no score.

An open Critical caps this result at 49. An open Major in a measured component or a core platform area caps it at 79. Findings in a sampled launch can limit the result even if that launch cannot be scored.

**Token audit coverage** counts verified audits against the documented launch population. Include the time window, source, denominator and any incomplete records. This count changes neither score.

## Standards and revision history

| Reference | Scope |
| --- | --- |
| MSE-1.0 | Scoring engine |
| PR-1.0 | Project rubric |
| LA-1.0 | Launchpad standard |
| TP-1.1 | Trading platform standard |
| FS-1.0 | Twelve Full Service sections |

Read earlier reports against their recorded version. TP-1.1 adds the independent evidence rule to TP-1.0. Applying it retroactively would change the meaning of older results.

[Audit methodology →](https://github.com/Meynord/audit-methodology) · [Findings classification →](https://github.com/Meynord/audit-methodology/blob/main/findings-classification.md) · [Evidence framework →](https://github.com/Meynord/audit-methodology/blob/main/evidence-framework.md)

## Worked examples · score limits

Assumptions: a raw trading score of 95 and sufficient module coverage. The figures illustrate the rules and are not actual results.

| Independent evidence | Open limit | Result |
| --- | --- | --- |
| 0% | None | Not rated |
| 29% | None | 79 |
| 30% | None | 95 |
| 60% | Core Major | 79 |
| 60% | Critical | 49 |

When multiple limits apply, the lowest applicable ceiling wins. A ceiling never raises a lower raw score.

[Standards](README.md)
