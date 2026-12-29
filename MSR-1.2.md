# MSR-1.2 · Scoring rules

Rules of 2026-12-30. Security Score, Evidence Coverage and Assessment Confidence are three separate answers. None of them is added to another, and none is a promise of safety.

They decide whether a figure is final. How the figure itself is worked out stays in [MSE-1.0](MSE-1.0.md), [PR-1.0](PR-1.0.md), [LA-1.0](LA-1.0.md) and [TP-1.1](TP-1.1.md). One sentence of MSE-1.0 and PR-1.0 no longer holds: closed code gets no low score, the report is Not Rated.

## Security Score

What the checked results say. Only a result with recorded evidence counts.

**Projects** · The reviewer scores each of the six areas from 0 to 100. The score is their mean, weighted by area.

**Launchpads and trading platforms** · Each decided check keeps all of its weight when it is Verified, 80% with a Minor finding, 50% with a Medium one, 25% with a Major one and nothing with a Critical one. An area is what its decided checks keep. The score is the mean of the areas, weighted by area. An open Critical finding holds it at 49, and an open Major one in a core area at 79.

Finding nothing earns no points. Missing evidence is neither a pass nor a fail.

A score of 93 or more needs an evidence coverage of at least 95%. Below that it is held at 92.9.

## Evidence Coverage

How much of what the package asks for was really read. It is not a safety score.

| Part of the count | Project Assessment | The three Full Service packages |
| --- | --- | --- |
| Checks and evidence points that were decided | 70% | 40% |
| Contracts in scope with one settled published source | 30% | 20% |
| Pieces of that source with a finished reading | Not in this package | 20% |
| The eight worked parts of Full Service that are covered; a part that is partly covered counts for half | Not in this package | 20% |

A part that cannot apply leaves the count and the others weigh more. A report names for each part how many of how many, the source and the date.

## Assessment Confidence

How far the result can be relied on: the lowest of four answers.

| Answer | High | Medium | Low |
| --- | --- | --- | --- |
| Quality of the evidence | A person did a technical review and every result names its evidence | Programs and AI models did the reading | The code that runs could not be read, or less than 30% of a trading result is independent |
| Completeness | Coverage of at least 90% | At least 67% | Below that |
| Age of the evidence | Up to 90 days | Up to 180 days | Older |
| Open conflicts | None | Two source versions of one contract | Two answers that wait for a decision |

## What a final score needs

| Needed | Project Assessment | The three Full Service packages | When it is missing |
| --- | --- | --- | --- |
| The method gives a score | Yes | Yes | Provisional when enough areas count; Not Rated below that |
| Main contracts with one settled published source | 50%, when a contract is recorded | 50% | Not Rated |
| Pieces of source with a finished reading | Not in this package | 90% | Provisional; Not Rated when none was read |
| The code read is tied to the deployed contracts | Not in this package | Yes | Provisional |
| The method decided on evidence | 67% | 67% | Provisional |
| A written reason for every area score | Yes | Projects only | Provisional |
| Every Verified result has recorded evidence | Yes | Yes | Provisional |
| Worked sections of Full Service that are covered | Not in this package | 4 of the 8 worked sections, counted among those that apply, and none without evidence | Provisional |
| Every Not applicable has its reason | Yes | Yes | Provisional |
| Two answers about one point that still differ | None | None | Provisional |

## Provisional Score from a part of the areas

When only a part of the areas has a valid score, the Provisional Score is the mean of those areas, weighted by area and divided by the weight of those areas alone. An area without a valid score is not counted as zero, as a pass or as Not applicable: it is listed with its reason.

At least half of the areas that apply, and at least half of their weight, must count. Below that more is unknown than known, and the report is Not Rated.

The main contracts must have their published source. Without it the report is Not Rated.

**Projects** · An area counts when the reviewer gave it a number with a written reason, at least two thirds of its points are decided on evidence, that evidence has not changed since, and no two answers about it wait for a decision. A number that is only proposed does not count.

**Launchpads and trading platforms** · An area counts when at least two thirds of its weight and every key check in it are decided on evidence.

In a project the whole Provisional Score is held at 49 while a Critical finding is open and at 79 while a Major one is open, also when the finding is in an area that is not counted. The report names those findings beside the figure. An area with an open Critical finding counts for at most 49, and one with an open Major finding for at most 79. In a launchpad or trading platform an open Critical finding holds the whole figure at 49, and an open Major one in a core area at 79. A figure of 93 or more is held at 92.9 below an evidence coverage of 95%.

It has no grade and no place in a ranking. Evidence Coverage and Assessment Confidence stand beside it and are not part of it.

## Three states

| State | Meaning |
| --- | --- |
| Rated | Every minimum of the package is met. The score and its grade are final for this version. |
| Provisional | The main evidence is there, but another minimum is not met. The figure rests on the areas that could be assessed and can still change. It has no grade and no place in a ranking. |
| Not Rated | The main evidence is missing, or too few areas have a valid score. No figure is shown. |

## Not assessed, not applicable, out of scope

Not assessed: nobody could decide it on evidence. It earns no points and costs none. It lowers the coverage.

Not applicable: it cannot apply here, and the report says why. It leaves the count altogether, in the number that is covered and in the number that applies. It earns nothing and is no pass. Without a written reason it counts as not assessed.

Out of scope: it is not part of the package. It is listed, and it counts nowhere.

A limit of Meynord's own system lowers no score. It can still mean that no score is given.

## Final score and completeness

A final score of a Full Service package needs at least four worked parts that are covered, counted among the parts that apply. The four stay four when fewer than eight apply. When fewer than four apply, the score cannot become final.

A final score does not mean that all twelve parts are complete. How far each part got is a separate answer, and parts 9 to 12 are no condition for a score. An open part stays open beside a final score.

## Earlier reports

A published report keeps the score and the rules it was published with. It is not worked out again.

[Scoring methodology](https://github.com/Meynord/audit-methodology/blob/main/scoring-methodology.md) · [Standards](README.md)
