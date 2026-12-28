# TP-1.1 · Trading platform standard

> **Code review scope**  
> Published source support means source may be retrieved. Function-level source review is a Solidity pilot on Ethereum, BNB Chain and Base. Cairo, Rust and Move are outside this pilot. Functions may be read by an AI model. Owner approval alone does not establish a human technical review. See the reading records for the actual scope.

| Area | Weight | Core area | Evidence |
| --- | --- | --- | --- |
| Wallet & asset security | 20% | Yes | Official statement of who holds keys · Independent evidence for withdrawals |
| Trading & execution integrity | 20% | Yes | Execution venues and fees in writing · Independent evidence of execution |
| Infrastructure & application security | 15% | Yes | Meynord readings of headers and domain · Independent reports |
| Cross-chain & settlement | 10% | — | Bridge and settlement documents |
| Token & market protection | 10% | — | Token warnings and market data |
| Social & performance integrity | 10% | — | Public accounts and performance claims |
| Ownership & transparency | 10% | — | Operator, terms and contact |
| Derivatives & risk management | 5% | — | Liquidation and risk documents |

## Independent evidence

Within each applicable module, divide the weight of determined checks backed by measurement or independent evidence by the total determined weight. Combine the shares using applicable module weights. A disclosure alone can establish what the operator says.

| Independent share | Confidence | Effect on eligible score |
| --- | --- | --- |
| 0% | Low | Not rated |
| Above 0%, below 30% | Low | Maximum 79 |
| 30% to below 60% | Medium | No additional evidence cap |
| 60% or higher | High | No additional evidence cap |

For a combined launchpad and trading product, shared checks count once. Core areas from both assessments apply, and trading evidence determines confidence.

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

[Complete methodology](https://github.com/Meynord/audit-methodology/blob/main/trading-platform-assessment/README.md) · [Score rules](MSE-1.0.md) · [Standards](README.md)
