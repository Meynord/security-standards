# FS-1.1 · Full Service

> **Code review scope**  
> Published source support means source may be retrieved. Function-level source review is a Solidity pilot on Ethereum, BNB Chain and Base. Cairo, Rust and Move are outside this pilot. Functions may be read by an AI model. Owner approval alone does not establish a human technical review. See the reading records for the actual scope.

Full Service covers Project Full Security Audit, Launchpad Assessment and Trading Platform Assessment. The standard Project Assessment uses six areas without this additional checklist.

1.  The package is what was ordered. This checklist says what was really done, part by part.
2.  A part is covered only when evidence is recorded for it and nothing it needs is missing.
3.  A part that is not covered says what is missing. A part that does not apply says why.
4.  Only evidence that is available is used. Nobody searches for vulnerabilities or tests a live target for this checklist.
5.  AI helps with research and drafts. The owner checks it again and decides.
6.  Approving a report and publishing it are two separate steps, and only the owner does either.
7.  A first report can go out while fixes and retests are still to come. A fix the team reports never counts as verified before it was retested.

## How to read the twelve sections

Package, evidence coverage and approval are separate. An approval cannot turn missing evidence into completed work.

| Status | Interpretation |
| --- | --- |
| Covered | All required evidence is recorded for the agreed scope. |
| Partly covered | Some work is supported. Identify the portion that remains unverified. |
| Evidence missing | Required project evidence is unavailable. Explain what would resolve the gap. |
| Not applicable | The section does not apply. Record why. |
| Not due yet | The event or review date has not arrived. |
| Waiting for a fix | A recheck depends on a proposed fix. |
| Not yet supported | A Meynord capability is missing. This alone does not reduce a project score. |
| Failed | An attempted step failed. Repeat it before release. |
| Not assessed yet | The step is outstanding. Complete it before release. |

Missing project data, system limitations and follow-up work due after publication must be reported separately. “Failed” and “Not assessed yet” block completion. Other release checks still apply.

## Full Service · 12 sections

Read each section for the required records and scope. An ordered package alone does not establish completion.

### 1. Full Source Code Review

All code in the agreed scope, with a list of the repositories, versions and files and a record of the reading.<br><br>**Required records**<br>The agreed list of repositories, versions and files<br>The source files, with permission to read them<br>A reading record for every function, made by a person or an AI model<br>A match between the deployed code and the files read<br><br>**Project** · The contracts of the product and of the main token.<br>**Launchpad** · The contracts that create tokens, hold buyers' money, settle sales and move tokens to a market.<br>**Trading** · The contracts and published code for custody, orders, fees and settlement.

### 2. System Architecture

A diagram of the components, the contracts and the flow of money and data.<br><br>**Required records**<br>The components and contracts, with their addresses<br>Who calls, pays or controls whom, with a source<br><br>**Project** · The product, its contracts, its token and the accounts that hold money.<br>**Launchpad** · From a buyer's payment through allocation and settlement to graduation.<br>**Trading** · From a user's wallet or deposit through an order and its execution to a withdrawal.

### 3. Ownership & Governance

Who can change, pause, replace or move something, and what limits them.<br><br>**Required records**<br>The owner and admin roles as the chain shows them<br>What each key is: a wallet, several signers or a time lock<br>The company or people responsible, as they publish it<br><br>**Project** · The admin rights over the product, its contracts and the token.<br>**Launchpad** · The admin rights over the platform and over every launch made on it.<br>**Trading** · The admin rights over user funds, listings, fees and pausing.

### 4. Financial Transparency

The treasury, income, fees and payments, compared with what is recorded.<br><br>**Required records**<br>The treasury and fee addresses, named by the project<br>Income, fees and payments over a stated period<br>The published figures beside the recorded ones<br><br>**Project** · The project's treasury, income, fees and payments to users.<br>**Launchpad** · Money raised, platform fees, refunds and payments to projects.<br>**Trading** · Trading fees, reserves for user balances and payments out.

### 5. Token & Market Integrity

How the token was distributed, who holds it and how deep its market is.<br><br>**Required records**<br>The first distribution and the wallets behind it<br>The largest holders, with known accounts named<br>The pools, their size and who can take the liquidity out<br><br>**Project** · The main token: supply, first distribution, holders and liquidity.<br>**Launchpad** · The sample tokens: allocation, holders after the sale and liquidity after graduation.<br>**Trading** · The platform's own token, when it has one, and how listed markets are screened.

### 6. Website & Infrastructure Security

What the available security evidence shows about the website and its infrastructure.<br><br>**Required records**<br>The public security settings of the website<br>A security contact and a published way to report problems<br>Security reports the team shares, with who made them and when<br><br>**Project** · The official website, the app and its public interfaces.<br>**Launchpad** · The official website and the app that sends buyers to the sale contracts.<br>**Trading** · The app, sign-in, key handling and public interfaces.

### 7. Product & Team Research

Proof that the product exists and is used, who is behind it and which claims hold.<br><br>**Required records**<br>The product in use, with dates<br>Who runs it, as they publish it<br>The main claims, each with its evidence<br><br>**Project** · The product, its team and its main claims.<br>**Launchpad** · The platform, its operator and its record of past launches.<br>**Trading** · The app, its operator, its terms and its claims about price and speed.

### 8. Evidence & Verification

The source, date, limits and basis of every conclusion.<br><br>**Required records**<br>A source and a date for every conclusion<br>What was not checked, and why<br><br>**Project** · Every finding, figure and claim in the report.<br>**Launchpad** · Every check, finding and sample launch in the report.<br>**Trading** · Every check, finding and product function in the report.

### 9. Remediation Guidance

What should be changed for every finding, and why it has its severity.<br><br>**Required records**<br>A recommendation for every finding<br>The reason for its severity<br>What was not checked about it<br><br>**Project** · Every finding of the report.<br>**Launchpad** · Every finding on the platform and on the sample launches.<br>**Trading** · Every finding of the report.

### 10. Report Updates & Version History

Whether the whole report was read again in a later version, and what changed between the versions.<br><br>**Required records**<br>An earlier version to compare with<br>The changes between the versions<br><br>**Project** · The report as a whole. The retest of a single finding is part 12.<br>**Launchpad** · The report as a whole. The retest of a single finding is part 12.<br>**Trading** · The report as a whole. The retest of a single finding is part 12.

### 11. Premium PDF

The complete report as a PDF, with diagrams and technical appendices, in the same version as the web page. It shows the results of the other parts and adds none.<br><br>**Required records**<br>A diagram of the money or data flow<br>Technical appendices<br>The same version, score and logo as the web page<br><br>**Project** · The whole report.<br>**Launchpad** · The whole report, with the sample launches.<br>**Trading** · The whole report, with the trading checks.

### 12. Remediation & Retesting

For every finding: the team's answer, the reported fix with its version, the evidence before and after, the retest and the risk that remains.<br><br>**Required records**<br>The team's answer and the fix it reports, with a version, commit or transaction<br>The evidence before and after the fix<br>A retest with its date, who did it and the result<br>The risk that remains<br><br>**Project** · Every finding of the report.<br>**Launchpad** · Every finding on the platform and on the sample launches.<br>**Trading** · Every finding of the report.

## Vigil is separate

Vigil is an optional service with an order of its own. It is in no package, price, section or score, it is no condition for publishing, and publishing never starts it. Orders made under FS-1.0 keep the Vigil that was part of them. A report shows its real status and the time of the last completed reading. Vigil is not yet supported on Solana.

## Fixes and retests

| Status | Meaning |
| --- | --- |
| Waiting for a fix | The finding is open and the team has reported no fix. |
| Fix reported, not retested | The team reported a fix. It counts as a claim until it was retested. |
| Partly fixed | A retest shows that a part of the problem remains. |
| Fixed and verified | A retest shows with evidence that the problem is gone. |
| Reopened | A later check shows that the problem is there again. |
| Retest not needed | There is nothing to retest, with the reason. |

## Scope limits

Function-level descriptions record observed behavior and permissions. They do not establish comprehensive vulnerability testing, mathematical proof or a line-by-line manual audit.

[Meynord Vigil →](https://github.com/Meynord/vigil) · [Findings classification →](https://github.com/Meynord/audit-methodology/blob/main/findings-classification.md) · [Evidence framework →](https://github.com/Meynord/audit-methodology/blob/main/evidence-framework.md)
