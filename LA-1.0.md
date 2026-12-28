# LA-1.0 · Launchpad standard

> **Code review scope**  
> Published source support means source may be retrieved. Function-level source review is a Solidity pilot on Ethereum, BNB Chain and Base. Cairo, Rust and Move are outside this pilot. Functions may be read by an AI model. Owner approval alone does not establish a human technical review. See the reading records for the actual scope.

| Area | Weight | Core area | Evidence |
| --- | --- | --- | --- |
| Smart contract & deployment | 20% | Yes | Address, code hash and verification link · Compiler settings · Reviewer notes per value function (SC-2 needs a person) |
| Funds, settlement & refund | 20% | Yes | Balances and amounts owed at one block · Fund-moving functions and who can call them |
| Admin, governance & upgrade | 15% | Yes | Proxy, owner and role settings on chain · Signer thresholds |
| Sale rules & allocation | 15% | — | Sale settings and setters · Sale page compared with the code |
| Distribution & vesting | 10% | — | Vesting and lock contracts · Claim events |
| Liquidity & launch mechanics | 10% | — | Migration code and graduation transaction · The contract that holds the liquidity |
| Frontend & operations | 5% | — | Public app code · Headers, security contact |
| Transparency & track record | 5% | — | Documents compared with the contracts · Incidents with a public source |

**Scope limits.** Standard launchpad intake covers up to eight contracts and up to three sample launches. For a new SC-2 verification the reviewer must record who read which value-moving functions and when. The record format alone cannot authenticate the reader. Bulk approval cannot substitute for the required human review.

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

[Complete methodology](https://github.com/Meynord/audit-methodology/blob/main/launchpad-assessment/README.md) · [Score rules](MSE-1.0.md) · [Standards](README.md)
