# OWASP Smart Contract Security Verification Standard

How Meynord maps the evidence in a report to OWASP SCSVS.

> This is Meynord's own mapping of the evidence in this report. It is not a certificate or an approval by OWASP or the Enterprise Ethereum Alliance, and no level is claimed. A program or an AI that reads code is not a manual review.

| Item | Recorded |
| --- | --- |
| Version | Official pages at commit fefd476 (SCSVS pages last changed on 9 February 2026) |
| Note | OWASP states two version numbers: 0.0.1 on the title page and 1.0 in its checklist file. The checklist file also has other ids (230). Meynord follows the 220 ids of the official control pages and records the commit. |
| Edition used by Meynord | `SCSVS-2026-02-09-fefd476` |
| Official text | [https://scs.owasp.org/SCSVS/](https://scs.owasp.org/SCSVS/) |
| Version used | [Source](https://github.com/OWASP/owasp-scs/tree/fefd476b83074666ada2d816f103436a18e1ece4/docs/SCSVS) |
| Read on | 2026-12-29 |
| Covers | Smart contracts for EVM networks. Websites, servers and other parts outside the chain are not covered. |
| Requirements | 220 |
| Licence of the standard | CC BY-SA 4.0 |

## Depth of each package

| What is done | Project Assessment | Project Full Security Audit | Launchpad Assessment | Trading Platform Assessment |
| --- | --- | --- | --- | --- |
| Checked by program | 3 | 0 | 0 | 0 |
| Only what the program can show; the reading is outside this package | 119 | 0 | 0 | 0 |
| Outside this package | 97 | 0 | 0 | 0 |
| Not used | 1 | 1 | 1 | 1 |
| Checked by program, then read by an AI and decided by a person | 0 | 122 | 122 | 122 |
| Read by an AI and decided by a person | 0 | 57 | 57 | 57 |
| Needs documents or tests of the team | 0 | 34 | 34 | 34 |
| Cannot be tested yet: it needs evidence from the live system | 0 | 6 | 6 | 6 |
| **All requirements** | **220** | **220** | **220** | **220** |

Outside this package is not the same as not tested yet or not applicable. The counts describe the work, not a result. The three Full Service packages do the same work here; the contracts in scope differ.

The short wording below is Meynord's own. Follow the link of a group for the official text.

## S1.1 Secure Design Patterns

[Official text](https://scs.owasp.org/SCSVS/controls/SCSVS-ARCH-1/)

| Id | What it asks | Level | What settles it | How far a program can go | Project Assessment | Full Service packages |
| --- | --- | --- | --- | --- | --- | --- |
| `S1.1.A1` | The code is split into separate modules | L2 L3 | The functions concerned, by file and line | The code has to be read | Outside this package | Read by an AI and decided by a person |
| `S1.1.A2` | Upgrades are controlled and secure | L2 L3 | The use of proxies or upgrades, then the code that uses it | A program can only show that it does not apply; otherwise the code has to be read | Only what the program can show; the reading is outside this package | Checked by program, then read by an AI and decided by a person |
| `S1.1.A3` | Borders between modules and their dependencies are clear | L2 L3 | The functions concerned, by file and line | The code has to be read | Outside this package | Read by an AI and decided by a person |
| `S1.1.A4` | A new version keeps the order and types of stored variables | L2 L3 | The use of proxies or upgrades, then the code that uses it | A program can only show that it does not apply; otherwise the code has to be read | Only what the program can show; the reading is outside this package | Checked by program, then read by an AI and decided by a person |
| `S1.1.A5` | Handing over a key role takes two steps | L3 | The functions concerned, by file and line | The code has to be read | Outside this package | Read by an AI and decided by a person |
| `S1.1.A6` | Data locations stay right when a function is overridden | L3 | The functions concerned, by file and line | The code has to be read | Outside this package | Read by an AI and decided by a person |
| `S1.1.B1` | Different jobs sit in different contracts | L2 L3 | The functions concerned, by file and line | The code has to be read | Outside this package | Read by an AI and decided by a person |
| `S1.1.B2` | Each module has one job and few dependencies | L2 L3 | The functions concerned, by file and line | The code has to be read | Outside this package | Read by an AI and decided by a person |
| `S1.1.B3` | Dependencies between modules bring no security risk | L2 L3 | The functions concerned, by file and line | The code has to be read | Outside this package | Read by an AI and decided by a person |
| `S1.1.B4` | The protocol keeps working while a role is handed over | L3 | The functions concerned, by file and line | The code has to be read | Outside this package | Read by an AI and decided by a person |
| `S1.1.B5` | Proxies use the right initialising modifier | L3 | The use of proxies or upgrades, then the code that uses it | A program can only show that it does not apply; otherwise the code has to be read | Only what the program can show; the reading is outside this package | Checked by program, then read by an AI and decided by a person |
| `S1.1.B6` | Storage layouts of the versions match | L3 | The use of proxies or upgrades, then the code that uses it | A program can only show that it does not apply; otherwise the code has to be read | Only what the program can show; the reading is outside this package | Checked by program, then read by an AI and decided by a person |
| `S1.1.B7` | Immutable values stay the same after an upgrade | L3 | The use of proxies or upgrades, then the code that uses it | A program can only show that it does not apply; otherwise the code has to be read | Only what the program can show; the reading is outside this package | Checked by program, then read by an AI and decided by a person |
| `S1.1.B8` | The same logic is written the same way everywhere | L3 | The functions concerned, by file and line | The code has to be read | Outside this package | Read by an AI and decided by a person |
| `S1.1.B9` | ETH and WETH are handled apart | L3 | The use of WETH, then the code that uses it | A program can only show that it does not apply; otherwise the code has to be read | Only what the program can show; the reading is outside this package | Checked by program, then read by an AI and decided by a person |
| `S1.1.B10` | A proxied contract uses an initialiser, not a constructor | L3 | The use of proxies or upgrades, then the code that uses it | A program can only show that it does not apply; otherwise the code has to be read | Only what the program can show; the reading is outside this package | Checked by program, then read by an AI and decided by a person |

Meynord's checks on the same subject. They are related evidence, not a result:

- Projects: Admin powers: mint, pause, blacklist, tax, proxy, upgrade
- Launchpads: AG-1 Contracts holding funds can't be replaced; AG-2 No key can change a running sale or block claims, refunds or sells
- Trading platforms: WA-1 Who controls funds and keys is stated

## S1.2 Proxy Patterns

[Official text](https://scs.owasp.org/SCSVS/controls/SCSVS-ARCH-2/)

| Id | What it asks | Level | What settles it | How far a program can go | Project Assessment | Full Service packages |
| --- | --- | --- | --- | --- | --- | --- |
| `S1.2.A1` | There is a mechanism for upgrades | L2 L3 | The use of proxies or upgrades, then the code that uses it | A program can only show that it does not apply; otherwise the code has to be read | Only what the program can show; the reading is outside this package | Checked by program, then read by an AI and decided by a person |
| `S1.2.A2` | Nobody without the right can upgrade | L2 L3 | The use of proxies or upgrades, then the code that uses it | A program can only show that it does not apply; otherwise the code has to be read | Only what the program can show; the reading is outside this package | Checked by program, then read by an AI and decided by a person |
| `S1.2.A3` | The upgrade mechanism is documented and reviewed | L2 L3 | The use of proxies or upgrades, then the code that uses it | A program can only show that it does not apply; otherwise the code has to be read | Outside this package | Needs documents or tests of the team |
| `S1.2.A4` | Immutable values are not misused across implementations | L3 | The use of proxies or upgrades, then the code that uses it | A program can only show that it does not apply; otherwise the code has to be read | Only what the program can show; the reading is outside this package | Checked by program, then read by an AI and decided by a person |
| `S1.2.A5` | Selfdestruct and delegatecall do no harm behind a proxy | L3 | The use of proxies or upgrades, then the code that uses it | A program can only show that it does not apply; otherwise the code has to be read | Only what the program can show; the reading is outside this package | Checked by program, then read by an AI and decided by a person |
| `S1.2.A6` | A UUPS implementation cannot be left uninitialised | L3 | The use of proxies or upgrades, then the code that uses it | A program can only show that it does not apply; otherwise the code has to be read | Only what the program can show; the reading is outside this package | Checked by program, then read by an AI and decided by a person |
| `S1.2.B1` | Old versions are marked and handled | L3 | The use of proxies or upgrades, then the code that uses it | A program can only show that it does not apply; otherwise the code has to be read | Only what the program can show; the reading is outside this package | Checked by program, then read by an AI and decided by a person |
| `S1.2.B2` | Access to old versions is limited or closed | L3 | The use of proxies or upgrades, then the code that uses it | A program can only show that it does not apply; otherwise the code has to be read | Only what the program can show; the reading is outside this package | Checked by program, then read by an AI and decided by a person |
| `S1.2.B3` | Moving from an old version to a new one is safe | L3 | The use of proxies or upgrades, then the code that uses it | A program can only show that it does not apply; otherwise the code has to be read | Only what the program can show; the reading is outside this package | Checked by program, then read by an AI and decided by a person |
| `S1.2.C1` | The kind of proxy suits the contract | L2 L3 | The use of proxies or upgrades, then the code that uses it | A program can only show that it does not apply; otherwise the code has to be read | Only what the program can show; the reading is outside this package | Checked by program, then read by an AI and decided by a person |
| `S1.2.C2` | The proxy pattern is built correctly | L2 L3 | The use of proxies or upgrades, then the code that uses it | A program can only show that it does not apply; otherwise the code has to be read | Only what the program can show; the reading is outside this package | Checked by program, then read by an AI and decided by a person |
| `S1.2.C3` | The choice of proxy is written down and explained | L2 L3 | The use of proxies or upgrades, then the code that uses it | A program can only show that it does not apply; otherwise the code has to be read | Outside this package | Needs documents or tests of the team |
| `S1.2.C4` | Nobody else can initialise and take over a contract | L3 | The use of proxies or upgrades, then the code that uses it | A program can only show that it does not apply; otherwise the code has to be read | Only what the program can show; the reading is outside this package | Checked by program, then read by an AI and decided by a person |
| `S1.2.C5` | The proxy handles selector clashes and odd calldata | L3 | The use of proxies or upgrades, then the code that uses it | A program can only show that it does not apply; otherwise the code has to be read | Only what the program can show; the reading is outside this package | Checked by program, then read by an AI and decided by a person |

Meynord's checks on the same subject. They are related evidence, not a result:

- Projects: Admin powers: mint, pause, blacklist, tax, proxy, upgrade
- Launchpads: AG-1 Contracts holding funds can't be replaced
- Trading platforms: WA-1 Who controls funds and keys is stated

## S1.3 Threat Modeling

[Official text](https://scs.owasp.org/SCSVS/controls/SCSVS-ARCH-3/)

| Id | What it asks | Level | What settles it | How far a program can go | Project Assessment | Full Service packages |
| --- | --- | --- | --- | --- | --- | --- |
| `S1.3.A1` | Possible threats are identified and written down | L1 L2 L3 | Documents, tests or a statement of the team | Documents, tests or a statement of the team | Outside this package | Needs documents or tests of the team |
| `S1.3.A2` | Security experts took part in finding threats | L2 L3 | Documents, tests or a statement of the team | Documents, tests or a statement of the team | Outside this package | Needs documents or tests of the team |
| `S1.3.A3` | Threats are ranked by impact and likelihood | L2 L3 | Documents, tests or a statement of the team | Documents, tests or a statement of the team | Outside this package | Needs documents or tests of the team |
| `S1.3.A4` | Governance proposals are protected against front-running | L3 | The use of voting or proposals, then the code that uses it | A program can only show that it does not apply; otherwise the code has to be read | Only what the program can show; the reading is outside this package | Checked by program, then read by an AI and decided by a person |
| `S1.3.B1` | The risk of each threat is assessed | L2 L3 | Documents, tests or a statement of the team | Documents, tests or a statement of the team | Outside this package | Needs documents or tests of the team |
| `S1.3.B2` | Risks have an order of priority | L2 L3 | Documents, tests or a statement of the team | Documents, tests or a statement of the team | Outside this package | Needs documents or tests of the team |
| `S1.3.B3` | Risk assessments are written down and reviewed | L2 L3 | Documents, tests or a statement of the team | Documents, tests or a statement of the team | Outside this package | Needs documents or tests of the team |
| `S1.3.C1` | The highest risks are mitigated | L2 L3 | Documents, tests or a statement of the team | Documents, tests or a statement of the team | Outside this package | Needs documents or tests of the team |
| `S1.3.C2` | Mitigations are documented and tested | L2 L3 | Documents, tests or a statement of the team | Documents, tests or a statement of the team | Outside this package | Needs documents or tests of the team |
| `S1.3.C3` | It is checked that mitigations work | L2 L3 | Documents, tests or a statement of the team | Documents, tests or a statement of the team | Outside this package | Needs documents or tests of the team |

Meynord's checks on the same subject. They are related evidence, not a result:

- Projects: Which reviews the team claims, and what they cover
- Launchpads: SC-3 Independent review covers this version; FE-4 Security contact and incident process
- Trading platforms: IA-3 An independent security report covers it; IA-4 Incidents and vulnerability reports are handled

## S2.1 Development Policies

[Official text](https://scs.owasp.org/SCSVS/controls/SCSVS-CODE-1/)

| Id | What it asks | Level | What settles it | How far a program can go | Project Assessment | Full Service packages |
| --- | --- | --- | --- | --- | --- | --- |
| `S2.1.A1` | The compiler version is not outdated | L2 L3 | The functions concerned, by file and line | The code has to be read | Outside this package | Read by an AI and decided by a person |
| `S2.1.A2` | No deprecated functions are used | L2 L3 | The use of deprecated functions | A program can decide it | Checked by program | Checked by program, then read by an AI and decided by a person |
| `S2.1.B1` | Two independent developers review every change | L2 L3 | Documents, tests or a statement of the team | Documents, tests or a statement of the team | Outside this package | Needs documents or tests of the team |
| `S2.1.B2` | Reviews use static analysis and its results are dealt with | L2 L3 | Documents, tests or a statement of the team | Documents, tests or a statement of the team | Outside this package | Needs documents or tests of the team |
| `S2.1.B3` | Reviews look for the known kinds of vulnerability | L2 L3 | Documents, tests or a statement of the team | Documents, tests or a statement of the team | Outside this package | Needs documents or tests of the team |
| `S2.1.B4` | Reviews check the development standards | L2 L3 | Documents, tests or a statement of the team | Documents, tests or a statement of the team | Outside this package | Needs documents or tests of the team |
| `S2.1.B5` | Reviews follow a list of common vulnerabilities | L2 L3 | Documents, tests or a statement of the team | Documents, tests or a statement of the team | Outside this package | Needs documents or tests of the team |

Meynord's checks on the same subject. They are related evidence, not a result:

- Projects: Meynord detectors on every published contract
- Launchpads: SC-2 Value functions reviewed; SC-3 Independent review covers this version
- Trading platforms: IA-3 An independent security report covers it

## S2.2 Code Clarity

[Official text](https://scs.owasp.org/SCSVS/controls/SCSVS-CODE-2/)

| Id | What it asks | Level | What settles it | How far a program can go | Project Assessment | Full Service packages |
| --- | --- | --- | --- | --- | --- | --- |
| `S2.2.A1` | Functions and key code are explained in comments | L2 L3 | The functions concerned, by file and line | The code has to be read | Outside this package | Read by an AI and decided by a person |
| `S2.2.A2` | The structure is logical and easy to follow | L2 L3 | The functions concerned, by file and line | The code has to be read | Outside this package | Read by an AI and decided by a person |
| `S2.2.A3` | There is an overview of what the contract does and needs | L2 L3 | Documents, tests or a statement of the team | Documents, tests or a statement of the team | Outside this package | Needs documents or tests of the team |
| `S2.2.A4` | Names follow one convention | L2 L3 | The functions concerned, by file and line | The code has to be read | Outside this package | Read by an AI and decided by a person |
| `S2.2.B1` | A linter for smart contracts is part of the work | L2 L3 | Documents, tests or a statement of the team | Documents, tests or a statement of the team | Outside this package | Needs documents or tests of the team |
| `S2.2.B2` | The code passes the linter before it is saved | L2 L3 | Documents, tests or a statement of the team | Documents, tests or a statement of the team | Outside this package | Needs documents or tests of the team |
| `S2.2.B3` | A formatter keeps the code consistent | L2 L3 | Documents, tests or a statement of the team | Documents, tests or a statement of the team | Outside this package | Needs documents or tests of the team |
| `S2.2.B4` | Linter and formatter settings are kept up to date | L2 L3 | Documents, tests or a statement of the team | Documents, tests or a statement of the team | Outside this package | Needs documents or tests of the team |
| `S2.2.B5` | These tools change nothing by accident | L2 L3 | Documents, tests or a statement of the team | Documents, tests or a statement of the team | Outside this package | Needs documents or tests of the team |

Meynord's checks on the same subject. They are related evidence, not a result:

- Projects: Contracts verified and matching their source
- Launchpads: SC-1 Source matches deployed code

## S2.3 Test Coverage

[Official text](https://scs.owasp.org/SCSVS/controls/SCSVS-CODE-3/)

| Id | What it asks | Level | What settles it | How far a program can go | Project Assessment | Full Service packages |
| --- | --- | --- | --- | --- | --- | --- |
| `S2.3.A1` | Critical functions have unit tests, edge cases included | L2 L3 | Documents, tests or a statement of the team | Documents, tests or a statement of the team | Outside this package | Needs documents or tests of the team |
| `S2.3.A2` | Integration tests cover the links to other contracts | L2 L3 | Documents, tests or a statement of the team | Documents, tests or a statement of the team | Outside this package | Needs documents or tests of the team |
| `S2.3.A3` | Tests run by themselves on every change | L2 L3 | Documents, tests or a statement of the team | Documents, tests or a statement of the team | Outside this package | Needs documents or tests of the team |
| `S2.3.A4` | Test coverage is measured and high | L2 L3 | Documents, tests or a statement of the team | Documents, tests or a statement of the team | Outside this package | Needs documents or tests of the team |
| `S2.3.A5` | Tests can imitate outside dependencies | L2 L3 | Documents, tests or a statement of the team | Documents, tests or a statement of the team | Outside this package | Needs documents or tests of the team |
| `S2.3.B1` | There are tests aimed at security | L2 L3 | Documents, tests or a statement of the team | Documents, tests or a statement of the team | Outside this package | Needs documents or tests of the team |
| `S2.3.B2` | Tests cover access rights | L2 L3 | Documents, tests or a statement of the team | Documents, tests or a statement of the team | Outside this package | Needs documents or tests of the team |
| `S2.3.B3` | Fuzz tests are run | L2 L3 | Documents, tests or a statement of the team | Documents, tests or a statement of the team | Outside this package | Needs documents or tests of the team |
| `S2.3.B4` | Wrong input and edge cases are tested | L2 L3 | Documents, tests or a statement of the team | Documents, tests or a statement of the team | Outside this package | Needs documents or tests of the team |

Meynord's checks on the same subject. They are related evidence, not a result:

- Projects: Public repository, age, commits and licence
- Launchpads: SC-3 Independent review covers this version
- Trading platforms: IA-3 An independent security report covers it

## S3.1 Economic Models

[Official text](https://scs.owasp.org/SCSVS/controls/SCSVS-GOV-1/)

| Id | What it asks | Level | What settles it | How far a program can go | Project Assessment | Full Service packages |
| --- | --- | --- | --- | --- | --- | --- |
| `S3.1.A1` | Users collect their own withdrawals | L1 L2 L3 | The use of payments to users, then the code that uses it | A program can only show that it does not apply; otherwise the code has to be read | Only what the program can show; the reading is outside this package | Checked by program, then read by an AI and decided by a person |
| `S3.1.A2` | A falling cbETH rate is handled | L2 L3 | The use of cbETH, then the code that uses it | A program can only show that it does not apply; otherwise the code has to be read | Only what the program can show; the reading is outside this package | Checked by program, then read by an AI and decided by a person |
| `S3.1.A3` | Validator penalties behind rETH are taken into account | L2 L3 | The use of rETH or Rocket Pool, then the code that uses it | A program can only show that it does not apply; otherwise the code has to be read | Only what the program can show; the reading is outside this package | Checked by program, then read by an AI and decided by a person |
| `S3.1.A4` | A changing ETH to rETH rate is handled | L2 L3 | The use of rETH or Rocket Pool, then the code that uses it | A program can only show that it does not apply; otherwise the code has to be read | Only what the program can show; the reading is outside this package | Checked by program, then read by an AI and decided by a person |

Meynord's checks on the same subject. They are related evidence, not a result:

- Projects: Liquidity positions and who can withdraw them
- Launchpads: FD-1 Funds held cover what is owed; FD-3 Refund works when a sale fails or is cancelled
- Trading platforms: WA-4 Withdrawals need the user and cannot be blocked unfairly

## S3.2 Tokenomics

[Official text](https://scs.owasp.org/SCSVS/controls/SCSVS-GOV-2/)

| Id | What it asks | Level | What settles it | How far a program can go | Project Assessment | Full Service packages |
| --- | --- | --- | --- | --- | --- | --- |
| `S3.2.A1` | A Merkle proof cannot be used twice | L2 L3 | The use of a Merkle tree, then the code that uses it | A program can only show that it does not apply; otherwise the code has to be read | Only what the program can show; the reading is outside this package | Checked by program, then read by an AI and decided by a person |
| `S3.2.A2` | Tokens that shrink balances are handled | L2 L3 | The functions concerned, by file and line | The code has to be read | Outside this package | Read by an AI and decided by a person |
| `S3.2.A3` | Users get the rewards they are due | L2 L3 | The use of rewards, then the code that uses it | A program can only show that it does not apply; otherwise the code has to be read | Only what the program can show; the reading is outside this package | Checked by program, then read by an AI and decided by a person |
| `S3.2.A4` | Transfer fees and transfers behave as expected | L2 L3 | The functions concerned, by file and line | The code has to be read | Outside this package | Read by an AI and decided by a person |
| `S3.2.A5` | The claiming address is part of each Merkle leaf | L2 L3 | The use of a Merkle tree, then the code that uses it | A program can only show that it does not apply; otherwise the code has to be read | Only what the program can show; the reading is outside this package | Checked by program, then read by an AI and decided by a person |

Meynord's checks on the same subject. They are related evidence, not a result:

- Projects: Holder spread and growth; Launch buys and where the funds went
- Launchpads: DV-1 Tokens for buyers are in the contract; DV-2 Claim pays each buyer exactly once; DV-3 Buyer vesting follows the published schedule

## S3.3 Preventing Reentrancy and Logic Flaws

[Official text](https://scs.owasp.org/SCSVS/controls/SCSVS-GOV-3/)

| Id | What it asks | Level | What settles it | How far a program can go | Project Assessment | Full Service packages |
| --- | --- | --- | --- | --- | --- | --- |
| `S3.3.A1` | Break and continue leave no loop half done | L2 L3 | The use of break or continue, then the code that uses it | A program can only show that it does not apply; otherwise the code has to be read | Only what the program can show; the reading is outside this package | Checked by program, then read by an AI and decided by a person |
| `S3.3.A2` | Sending to oneself causes no error | L2 L3 | The functions concerned, by file and line | The code has to be read | Outside this package | Read by an AI and decided by a person |
| `S3.3.A3` | The re-entrancy guard comes before other modifiers | L2 L3 | The order of the modifiers of every guarded function | A program can decide it | Checked by program | Checked by program, then read by an AI and decided by a person |
| `S3.3.A4` | State changes before outside calls | L2 L3 | The functions concerned, by file and line | The code has to be read | Outside this package | Read by an AI and decided by a person |
| `S3.3.A5` | Calls built from user input are handled safely | L2 L3 | The use of low-level calls, then the code that uses it | A program can only show that it does not apply; otherwise the code has to be read | Only what the program can show; the reading is outside this package | Checked by program, then read by an AI and decided by a person |
| `S3.3.B1` | What may happen once cannot happen twice | L2 L3 | The functions concerned, by file and line | The code has to be read | Outside this package | Read by an AI and decided by a person |
| `S3.3.B2` | Deposit and withdrawal mirror each other | L2 L3 | The use of deposits or withdrawals, then the code that uses it | A program can only show that it does not apply; otherwise the code has to be read | Only what the program can show; the reading is outside this package | Checked by program, then read by an AI and decided by a person |

Meynord's checks on the same subject. They are related evidence, not a result:

- Projects: Meynord detectors on every published contract
- Launchpads: SC-2 Value functions reviewed; FD-4 Holders can sell back to the curve
- Trading platforms: TE-1 Where orders execute is disclosed

## S4.1 Role-Based Access Control (RBAC)

[Official text](https://scs.owasp.org/SCSVS/controls/SCSVS-AUTH-1/)

| Id | What it asks | Level | What settles it | How far a program can go | Project Assessment | Full Service packages |
| --- | --- | --- | --- | --- | --- | --- |
| `S4.1.A1` | Every function has the right visibility | L2 L3 | The functions concerned, by file and line | The code has to be read | Outside this package | Read by an AI and decided by a person |
| `S4.1.B1` | Unexpected addresses, also its own, do no harm | L2 L3 | The functions concerned, by file and line | The code has to be read | Outside this package | Read by an AI and decided by a person |
| `S4.1.B2` | A null address from ecrecover is refused | L2 L3 | The use of signatures, then the code that uses it | A program can only show that it does not apply; otherwise the code has to be read | Only what the program can show; the reading is outside this package | Checked by program, then read by an AI and decided by a person |
| `S4.1.C1` | Rights are checked with msg.sender | L2 L3 | The functions concerned, by file and line | The code has to be read | Outside this package | Read by an AI and decided by a person |
| `S4.1.C2` | Addresses that cannot receive tokens are handled | L2 L3 | The functions concerned, by file and line | The code has to be read | Outside this package | Read by an AI and decided by a person |
| `S4.1.C3` | The checks of a Safe guard are really run | L2 L3 | The use of a multisig or a Safe guard, then the code that uses it | A program can only show that it does not apply; otherwise the code has to be read | Only what the program can show; the reading is outside this package | Checked by program, then read by an AI and decided by a person |
| `S4.1.C4` | Only the right accounts can use protected functions | L2 L3 | The functions concerned, by file and line | The code has to be read | Outside this package | Read by an AI and decided by a person |

Meynord's checks on the same subject. They are related evidence, not a result:

- Projects: Admin powers: mint, pause, blacklist, tax, proxy, upgrade; Multisig, timelock and single-wallet powers
- Launchpads: AG-2 No key can change a running sale or block claims, refunds or sells; AG-3 Admin roles are held by a multisig
- Trading platforms: WA-1 Who controls funds and keys is stated; IA-1 Access to systems and keys is described

## S4.2 Authorization Mechanisms

[Official text](https://scs.owasp.org/SCSVS/controls/SCSVS-AUTH-2/)

| Id | What it asks | Level | What settles it | How far a program can go | Project Assessment | Full Service packages |
| --- | --- | --- | --- | --- | --- | --- |
| `S4.2.A1` | tx.origin gives nobody any rights | L2 L3 | The use of tx.origin | A program can decide it | Checked by program | Checked by program, then read by an AI and decided by a person |
| `S4.2.A2` | Functions that change state are protected | L2 L3 | The functions concerned, by file and line | The code has to be read | Outside this package | Read by an AI and decided by a person |
| `S4.2.B1` | The sender is checked when a Merkle tree is used | L2 L3 | The use of a Merkle tree, then the code that uses it | A program can only show that it does not apply; otherwise the code has to be read | Only what the program can show; the reading is outside this package | Checked by program, then read by an AI and decided by a person |
| `S4.2.B2` | A whitelist limits who can interact, where needed | L2 L3 | The functions concerned, by file and line | The code has to be read | Outside this package | Read by an AI and decided by a person |
| `S4.2.B3` | Sensitive operations have access control | L2 L3 | The functions concerned, by file and line | The code has to be read | Outside this package | Read by an AI and decided by a person |

Meynord's checks on the same subject. They are related evidence, not a result:

- Projects: Admin powers: mint, pause, blacklist, tax, proxy, upgrade; Multisig, timelock and single-wallet powers
- Launchpads: AG-2 No key can change a running sale or block claims, refunds or sells; AG-4 Pause stops new buys only
- Trading platforms: WA-4 Withdrawals need the user and cannot be blocked unfairly; IA-1 Access to systems and keys is described

## S4.3 Decentralized Identity

[Official text](https://scs.owasp.org/SCSVS/controls/SCSVS-AUTH-3/)

| Id | What it asks | Level | What settles it | How far a program can go | Project Assessment | Full Service packages |
| --- | --- | --- | --- | --- | --- | --- |
| `S4.3.A1` | Decentralized identifiers follow the current standard | L2 L3 | The use of decentralized identities or credentials, then the code that uses it | A program can only show that it does not apply; otherwise the code has to be read | Only what the program can show; the reading is outside this package | Checked by program, then read by an AI and decided by a person |
| `S4.3.A2` | Identity records cannot be changed without the right | L2 L3 | The use of decentralized identities or credentials, then the code that uses it | A program can only show that it does not apply; otherwise the code has to be read | Only what the program can show; the reading is outside this package | Checked by program, then read by an AI and decided by a person |
| `S4.3.A3` | Identity documents are stored safely and can be found | L2 L3 | The use of decentralized identities or credentials, then the code that uses it | A program can only show that it does not apply; otherwise the code has to be read | Only what the program can show; the reading is outside this package | Checked by program, then read by an AI and decided by a person |
| `S4.3.A4` | Identifiers resolve reliably, conflicts included | L2 L3 | The use of decentralized identities or credentials, then the code that uses it | A program can only show that it does not apply; otherwise the code has to be read | Only what the program can show; the reading is outside this package | Checked by program, then read by an AI and decided by a person |
| `S4.3.A5` | Identity data stays private | L2 L3 | The use of decentralized identities or credentials, then the code that uses it | A program can only show that it does not apply; otherwise the code has to be read | Only what the program can show; the reading is outside this package | Checked by program, then read by an AI and decided by a person |
| `S4.3.B1` | Credentials are proven to be real | L2 L3 | The use of decentralized identities or credentials, then the code that uses it | A program can only show that it does not apply; otherwise the code has to be read | Only what the program can show; the reading is outside this package | Checked by program, then read by an AI and decided by a person |
| `S4.3.B2` | Issuing a credential checks the identity first | L2 L3 | The use of decentralized identities or credentials, then the code that uses it | A program can only show that it does not apply; otherwise the code has to be read | Only what the program can show; the reading is outside this package | Checked by program, then read by an AI and decided by a person |
| `S4.3.B3` | A credential is proven without showing private data | L2 L3 | The use of decentralized identities or credentials, then the code that uses it | A program can only show that it does not apply; otherwise the code has to be read | Only what the program can show; the reading is outside this package | Checked by program, then read by an AI and decided by a person |
| `S4.3.B4` | A credential can be revoked safely | L2 L3 | The use of decentralized identities or credentials, then the code that uses it | A program can only show that it does not apply; otherwise the code has to be read | Only what the program can show; the reading is outside this package | Checked by program, then read by an AI and decided by a person |
| `S4.3.B5` | Credentials follow the relevant standards | L2 L3 | The use of decentralized identities or credentials, then the code that uses it | A program can only show that it does not apply; otherwise the code has to be read | Only what the program can show; the reading is outside this package | Checked by program, then read by an AI and decided by a person |

## S5.1 Contract Interactions

[Official text](https://scs.owasp.org/SCSVS/controls/SCSVS-COMM-1/)

| Id | What it asks | Level | What settles it | How far a program can go | Project Assessment | Full Service packages |
| --- | --- | --- | --- | --- | --- | --- |
| `S5.1.A1` | LayerZero is used through its recommended functions | L2 L3 | The use of LayerZero, then the code that uses it | A program can only show that it does not apply; otherwise the code has to be read | Only what the program can show; the reading is outside this package | Checked by program, then read by an AI and decided by a person |
| `S5.1.A2` | The sender stays the same across contract calls | L2 L3 | The functions concerned, by file and line | The code has to be read | Outside this package | Read by an AI and decided by a person |
| `S5.1.A3` | Calls to unknown contracts give no double payout | L2 L3 | The functions concerned, by file and line | The code has to be read | Outside this package | Read by an AI and decided by a person |
| `S5.1.A4` | Pools are checked before they are used | L2 L3 | The use of liquidity pools, then the code that uses it | A program can only show that it does not apply; otherwise the code has to be read | Only what the program can show; the reading is outside this package | Checked by program, then read by an AI and decided by a person |
| `S5.1.A5` | The result of delegatecall is understood and handled | L2 L3 | The use of delegatecall, then the code that uses it | A program can only show that it does not apply; otherwise the code has to be read | Only what the program can show; the reading is outside this package | Checked by program, then read by an AI and decided by a person |
| `S5.1.B1` | The contract trusts as little as possible | L2 L3 | The functions concerned, by file and line | The code has to be read | Outside this package | Read by an AI and decided by a person |
| `S5.1.B2` | Counterparties are checked before sensitive steps | L2 L3 | The functions concerned, by file and line | The code has to be read | Outside this package | Read by an AI and decided by a person |
| `S5.1.B3` | Outside data cannot compromise the contract | L2 L3 | The functions concerned, by file and line | The code has to be read | Outside this package | Read by an AI and decided by a person |
| `S5.1.B4` | A failing outside call does not spread | L2 L3 | The functions concerned, by file and line | The code has to be read | Outside this package | Read by an AI and decided by a person |
| `S5.1.B5` | Interactions are watched for unusual activity | L2 L3 | Records of the live system | Evidence from the live system | Outside this package | Cannot be tested yet: it needs evidence from the live system |

Meynord's checks on the same subject. They are related evidence, not a result:

- Projects: Meynord detectors on every published contract
- Launchpads: SC-2 Value functions reviewed; LQ-1 Promised liquidity is added by the contract
- Trading platforms: TE-1 Where orders execute is disclosed

## S5.2 Oracle Integrations

[Official text](https://scs.owasp.org/SCSVS/controls/SCSVS-COMM-2/)

| Id | What it asks | Level | What settles it | How far a program can go | Project Assessment | Full Service packages |
| --- | --- | --- | --- | --- | --- | --- |
| `S5.2.A1` | The oracle gives data that is hard to tamper with | L2 L3 | The use of an oracle or a price feed, then the code that uses it | A program can only show that it does not apply; otherwise the code has to be read | Only what the program can show; the reading is outside this package | Checked by program, then read by an AI and decided by a person |
| `S5.2.A2` | Oracle data is validated before use | L2 L3 | The use of an oracle or a price feed, then the code that uses it | A program can only show that it does not apply; otherwise the code has to be read | Only what the program can show; the reading is outside this package | Checked by program, then read by an AI and decided by a person |
| `S5.2.A3` | There is a fallback when an oracle fails | L2 L3 | The use of an oracle or a price feed, then the code that uses it | A program can only show that it does not apply; otherwise the code has to be read | Only what the program can show; the reading is outside this package | Checked by program, then read by an AI and decided by a person |
| `S5.2.A4` | The oracle is connected in a secure way | L2 L3 | The use of an oracle or a price feed, then the code that uses it | A program can only show that it does not apply; otherwise the code has to be read | Only what the program can show; the reading is outside this package | Checked by program, then read by an AI and decided by a person |
| `S5.2.A5` | Different answers from sources are resolved | L2 L3 | The use of an oracle or a price feed, then the code that uses it | A program can only show that it does not apply; otherwise the code has to be read | Only what the program can show; the reading is outside this package | Checked by program, then read by an AI and decided by a person |
| `S5.2.B1` | The oracle does not depend on one party | L2 L3 | The use of an oracle or a price feed, then the code that uses it | A program can only show that it does not apply; otherwise the code has to be read | Only what the program can show; the reading is outside this package | Checked by program, then read by an AI and decided by a person |
| `S5.2.B2` | The majority of the oracles is checked | L2 L3 | The use of an oracle or a price feed, then the code that uses it | A program can only show that it does not apply; otherwise the code has to be read | Only what the program can show; the reading is outside this package | Checked by program, then read by an AI and decided by a person |
| `S5.2.B3` | Delays in oracle data are taken into account | L2 L3 | The use of an oracle or a price feed, then the code that uses it | A program can only show that it does not apply; otherwise the code has to be read | Only what the program can show; the reading is outside this package | Checked by program, then read by an AI and decided by a person |
| `S5.2.B4` | Collusion of oracles is made hard | L2 L3 | The use of an oracle or a price feed, then the code that uses it | A program can only show that it does not apply; otherwise the code has to be read | Only what the program can show; the reading is outside this package | Checked by program, then read by an AI and decided by a person |
| `S5.2.B5` | The use of several oracles follows a standard | L2 L3 | The use of an oracle or a price feed, then the code that uses it | A program can only show that it does not apply; otherwise the code has to be read | Only what the program can show; the reading is outside this package | Checked by program, then read by an AI and decided by a person |

Meynord's checks on the same subject. They are related evidence, not a result:

- Launchpads: LQ-3 Graduation can't be blocked or mispriced
- Trading platforms: DR-2 The price used for margin is disclosed

## S5.3 Cross-Chain Interactions

[Official text](https://scs.owasp.org/SCSVS/controls/SCSVS-COMM-3/)

| Id | What it asks | Level | What settles it | How far a program can go | Project Assessment | Full Service packages |
| --- | --- | --- | --- | --- | --- | --- |
| `S5.3.A1` | The settings of Chainlink VRF are validated | L2 L3 | The use of Chainlink VRF, then the code that uses it | A program can only show that it does not apply; otherwise the code has to be read | Only what the program can show; the reading is outside this package | Checked by program, then read by an AI and decided by a person |
| `S5.3.A2` | Messages between chains are checked for rights | L2 L3 | The use of messages between chains, then the code that uses it | A program can only show that it does not apply; otherwise the code has to be read | Only what the program can show; the reading is outside this package | Checked by program, then read by an AI and decided by a person |
| `S5.3.A3` | Contracts made with CREATE survive a chain reorganisation | L2 L3 | The use of contracts that create contracts, then the code that uses it | A program can only show that it does not apply; otherwise the code has to be read | Only what the program can show; the reading is outside this package | Checked by program, then read by an AI and decided by a person |
| `S5.3.A4` | A signature for one chain fails on another | L2 L3 | The use of signatures, then the code that uses it | A program can only show that it does not apply; otherwise the code has to be read | Only what the program can show; the reading is outside this package | Checked by program, then read by an AI and decided by a person |
| `S5.3.B1` | An atomic swap happens whole or not at all | L2 L3 | The use of atomic swaps between chains, then the code that uses it | A program can only show that it does not apply; otherwise the code has to be read | Only what the program can show; the reading is outside this package | Checked by program, then read by an AI and decided by a person |
| `S5.3.B2` | The conditions of an atomic swap are checked | L2 L3 | The use of atomic swaps between chains, then the code that uses it | A program can only show that it does not apply; otherwise the code has to be read | Only what the program can show; the reading is outside this package | Checked by program, then read by an AI and decided by a person |
| `S5.3.B3` | A failed atomic swap is handled fairly | L2 L3 | The use of atomic swaps between chains, then the code that uses it | A program can only show that it does not apply; otherwise the code has to be read | Only what the program can show; the reading is outside this package | Checked by program, then read by an AI and decided by a person |
| `S5.3.B4` | Atomic swaps are tested thoroughly | L2 L3 | The use of atomic swaps between chains, then the code that uses it | A program can only show that it does not apply; otherwise the code has to be read | Outside this package | Needs documents or tests of the team |

Meynord's checks on the same subject. They are related evidence, not a result:

- Trading platforms: XS-1 The bridge or cross-chain provider is disclosed; XS-2 Balances and settlement across chains are explained; XS-3 Failed transfers have a written outcome

## S5.4 Bridges

[Official text](https://scs.owasp.org/SCSVS/controls/SCSVS-COMM-4/)

| Id | What it asks | Level | What settles it | How far a program can go | Project Assessment | Full Service packages |
| --- | --- | --- | --- | --- | --- | --- |
| `S5.4.A1` | Transactions from another chain are verified | L2 L3 | The use of messages between chains, then the code that uses it | A program can only show that it does not apply; otherwise the code has to be read | Only what the program can show; the reading is outside this package | Checked by program, then read by an AI and decided by a person |
| `S5.4.A2` | Nothing is spent or replayed twice across chains | L2 L3 | The use of messages between chains, then the code that uses it | A program can only show that it does not apply; otherwise the code has to be read | Only what the program can show; the reading is outside this package | Checked by program, then read by an AI and decided by a person |
| `S5.4.A3` | Data between chains stays whole | L2 L3 | The use of messages between chains, then the code that uses it | A program can only show that it does not apply; otherwise the code has to be read | Only what the program can show; the reading is outside this package | Checked by program, then read by an AI and decided by a person |
| `S5.4.A4` | A failed cross-chain transfer can be recovered | L2 L3 | The use of messages between chains, then the code that uses it | A program can only show that it does not apply; otherwise the code has to be read | Only what the program can show; the reading is outside this package | Checked by program, then read by an AI and decided by a person |

Meynord's checks on the same subject. They are related evidence, not a result:

- Trading platforms: XS-1 The bridge or cross-chain provider is disclosed; XS-2 Balances and settlement across chains are explained; XS-3 Failed transfers have a written outcome

## S6.1 Key Management

[Official text](https://scs.owasp.org/SCSVS/controls/SCSVS-CRYPTO-1/)

| Id | What it asks | Level | What settles it | How far a program can go | Project Assessment | Full Service packages |
| --- | --- | --- | --- | --- | --- | --- |
| `S6.1.A1` | ecrecover handles malformed input | L2 L3 | The use of signatures, then the code that uses it | A program can only show that it does not apply; otherwise the code has to be read | Only what the program can show; the reading is outside this package | Checked by program, then read by an AI and decided by a person |
| `S6.1.A2` | Signatures cannot be altered or replayed | L2 L3 | The use of signatures, then the code that uses it | A program can only show that it does not apply; otherwise the code has to be read | Only what the program can show; the reading is outside this package | Checked by program, then read by an AI and decided by a person |
| `S6.1.A3` | Contract signatures handle edge cases | L2 L3 | The use of signatures, then the code that uses it | A program can only show that it does not apply; otherwise the code has to be read | Only what the program can show; the reading is outside this package | Checked by program, then read by an AI and decided by a person |
| `S6.1.A4` | Every signature is checked in full | L2 L3 | The use of signatures, then the code that uses it | A program can only show that it does not apply; otherwise the code has to be read | Only what the program can show; the reading is outside this package | Checked by program, then read by an AI and decided by a person |
| `S6.1.A5` | Signature code uses no outdated library | L2 L3 | The use of signatures, then the code that uses it | A program can only show that it does not apply; otherwise the code has to be read | Only what the program can show; the reading is outside this package | Checked by program, then read by an AI and decided by a person |
| `S6.1.B1` | A multisig needs its set number of signers | L2 L3 | The use of a multisig or a Safe guard, then the code that uses it | A program can only show that it does not apply; otherwise the code has to be read | Only what the program can show; the reading is outside this package | Checked by program, then read by an AI and decided by a person |
| `S6.1.B2` | Multisig transactions cannot be replayed | L2 L3 | The use of a multisig or a Safe guard, then the code that uses it | A program can only show that it does not apply; otherwise the code has to be read | Only what the program can show; the reading is outside this package | Checked by program, then read by an AI and decided by a person |
| `S6.1.B3` | Adding or removing a signer is controlled | L2 L3 | The use of a multisig or a Safe guard, then the code that uses it | A program can only show that it does not apply; otherwise the code has to be read | Only what the program can show; the reading is outside this package | Checked by program, then read by an AI and decided by a person |

Meynord's checks on the same subject. They are related evidence, not a result:

- Projects: Multisig, timelock and single-wallet powers
- Launchpads: AG-3 Admin roles are held by a multisig
- Trading platforms: WA-1 Who controls funds and keys is stated; WA-2 Key export and recovery are documented

## S6.2 Signature Verification

[Official text](https://scs.owasp.org/SCSVS/controls/SCSVS-CRYPTO-2/)

| Id | What it asks | Level | What settles it | How far a program can go | Project Assessment | Full Service packages |
| --- | --- | --- | --- | --- | --- | --- |
| `S6.2.A1` | Signature algorithms are secure | L2 L3 | The use of signatures, then the code that uses it | A program can only show that it does not apply; otherwise the code has to be read | Only what the program can show; the reading is outside this package | Checked by program, then read by an AI and decided by a person |
| `S6.2.B1` | ECDSA handling refuses altered signature forms | L2 L3 | The use of signatures, then the code that uses it | A program can only show that it does not apply; otherwise the code has to be read | Only what the program can show; the reading is outside this package | Checked by program, then read by an AI and decided by a person |

Meynord's checks on the same subject. They are related evidence, not a result:

- Projects: Meynord detectors on every published contract
- Launchpads: SC-2 Value functions reviewed
- Trading platforms: WA-4 Withdrawals need the user and cannot be blocked unfairly

## S6.3 Secure Random Number Generation

[Official text](https://scs.owasp.org/SCSVS/controls/SCSVS-CRYPTO-3/)

| Id | What it asks | Level | What settles it | How far a program can go | Project Assessment | Full Service packages |
| --- | --- | --- | --- | --- | --- | --- |
| `S6.3.A1` | Randomness comes from a secure source | L2 L3 | The use of random numbers, then the code that uses it | A program can only show that it does not apply; otherwise the code has to be read | Only what the program can show; the reading is outside this package | Checked by program, then read by an AI and decided by a person |
| `S6.3.A2` | Randomness cannot be steered or predicted | L2 L3 | The use of random numbers, then the code that uses it | A program can only show that it does not apply; otherwise the code has to be read | Only what the program can show; the reading is outside this package | Checked by program, then read by an AI and decided by a person |

## S7.1 Preventing Overflow/Underflow

[Official text](https://scs.owasp.org/SCSVS/controls/SCSVS-ORACLE-1/)

| Id | What it asks | Level | What settles it | How far a program can go | Project Assessment | Full Service packages |
| --- | --- | --- | --- | --- | --- | --- |
| `S7.1.A1` | Casting a number does not overflow | L2 L3 | The use of number conversions, then the code that uses it | A program can only show that it does not apply; otherwise the code has to be read | Only what the program can show; the reading is outside this package | Checked by program, then read by an AI and decided by a person |
| `S7.1.A2` | Calculations stay within their limits | L2 L3 | The functions concerned, by file and line | The code has to be read | Outside this package | Read by an AI and decided by a person |
| `S7.1.A3` | Calculations with time do not overflow | L2 L3 | The use of block time or block numbers, then the code that uses it | A program can only show that it does not apply; otherwise the code has to be read | Only what the program can show; the reading is outside this package | Checked by program, then read by an AI and decided by a person |
| `S7.1.A4` | Division by zero is handled | L2 L3 | The use of divisions, then the code that uses it | A program can only show that it does not apply; otherwise the code has to be read | Only what the program can show; the reading is outside this package | Checked by program, then read by an AI and decided by a person |
| `S7.1.A5` | Values stay in range, so nothing reverts by surprise | L2 L3 | The functions concerned, by file and line | The code has to be read | Outside this package | Read by an AI and decided by a person |
| `S7.1.A6` | Unchecked blocks cannot overflow by accident | L2 L3 | The use of unchecked blocks, then the code that uses it | A program can only show that it does not apply; otherwise the code has to be read | Only what the program can show; the reading is outside this package | Checked by program, then read by an AI and decided by a person |
| `S7.1.A7` | Assembly handles division by zero and overflow | L2 L3 | The use of inline assembly, then the code that uses it | A program can only show that it does not apply; otherwise the code has to be read | Only what the program can show; the reading is outside this package | Checked by program, then read by an AI and decided by a person |
| `S7.1.A8` | Loss of precision and rounding are handled | L2 L3 | The use of divisions, then the code that uses it | A program can only show that it does not apply; otherwise the code has to be read | Only what the program can show; the reading is outside this package | Checked by program, then read by an AI and decided by a person |
| `S7.1.B1` | Fixed-point calculations are safe | L2 L3 | The use of divisions, then the code that uses it | A program can only show that it does not apply; otherwise the code has to be read | Only what the program can show; the reading is outside this package | Checked by program, then read by an AI and decided by a person |

Meynord's checks on the same subject. They are related evidence, not a result:

- Projects: Meynord detectors on every published contract
- Launchpads: SR-4 Price and allocation math is correct

## S7.2 Arithmetic Integrity

[Official text](https://scs.owasp.org/SCSVS/controls/SCSVS-ORACLE-2/)

| Id | What it asks | Level | What settles it | How far a program can go | Project Assessment | Full Service packages |
| --- | --- | --- | --- | --- | --- | --- |
| `S7.2.A1` | A price based on balances cannot be manipulated | L2 L3 | The use of prices or rates, then the code that uses it | A program can only show that it does not apply; otherwise the code has to be read | Only what the program can show; the reading is outside this package | Checked by program, then read by an AI and decided by a person |
| `S7.2.A2` | Structs and arrays are stored without damage | L2 L3 | The functions concerned, by file and line | The code has to be read | Outside this package | Read by an AI and decided by a person |
| `S7.2.A3` | Types are not converted by accident | L2 L3 | The functions concerned, by file and line | The code has to be read | Outside this package | Read by an AI and decided by a person |
| `S7.2.A4` | Zero and dust amounts are refused where needed | L2 L3 | The functions concerned, by file and line | The code has to be read | Outside this package | Read by an AI and decided by a person |
| `S7.2.A5` | One large or many small operations give the same result | L2 L3 | The functions concerned, by file and line | The code has to be read | Outside this package | Read by an AI and decided by a person |
| `S7.2.A6` | Shares are rounded in the right direction | L2 L3 | The use of shares, then the code that uses it | A program can only show that it does not apply; otherwise the code has to be read | Only what the program can show; the reading is outside this package | Checked by program, then read by an AI and decided by a person |
| `S7.2.A7` | Comparisons are right at the limits | L2 L3 | The functions concerned, by file and line | The code has to be read | Outside this package | Read by an AI and decided by a person |
| `S7.2.A8` | Decoding respects the limits of the types | L2 L3 | The use of abi.decode, then the code that uses it | A program can only show that it does not apply; otherwise the code has to be read | Only what the program can show; the reading is outside this package | Checked by program, then read by an AI and decided by a person |
| `S7.2.A9` | Logical operators are used correctly | L2 L3 | The functions concerned, by file and line | The code has to be read | Outside this package | Read by an AI and decided by a person |
| `S7.2.B1` | Multiplication comes before division | L2 L3 | The use of divisions, then the code that uses it | A program can only show that it does not apply; otherwise the code has to be read | Only what the program can show; the reading is outside this package | Checked by program, then read by an AI and decided by a person |
| `S7.2.B2` | Enough confirmations are asked for | L2 L3 | The use of Chainlink VRF, then the code that uses it | A program can only show that it does not apply; otherwise the code has to be read | Only what the program can show; the reading is outside this package | Checked by program, then read by an AI and decided by a person |
| `S7.2.B3` | Loops are not off by one | L2 L3 | The use of loops, then the code that uses it | A program can only show that it does not apply; otherwise the code has to be read | Only what the program can show; the reading is outside this package | Checked by program, then read by an AI and decided by a person |
| `S7.2.B4` | Unsigned numbers never stand for negative values | L2 L3 | The functions concerned, by file and line | The code has to be read | Outside this package | Read by an AI and decided by a person |
| `S7.2.B5` | Long calculations hold at the smallest and largest values | L2 L3 | The functions concerned, by file and line | The code has to be read | Outside this package | Read by an AI and decided by a person |

Meynord's checks on the same subject. They are related evidence, not a result:

- Projects: Meynord detectors on every published contract
- Launchpads: SR-4 Price and allocation math is correct; LQ-3 Graduation can't be blocked or mispriced
- Trading platforms: TE-3 Slippage can be controlled

## S8.1 Gas Limits

[Official text](https://scs.owasp.org/SCSVS/controls/SCSVS-BLOCK-1/)

| Id | What it asks | Level | What settles it | How far a program can go | Project Assessment | Full Service packages |
| --- | --- | --- | --- | --- | --- | --- |
| `S8.1.A1` | Too little gas cannot be used to cause harm | L2 L3 | The use of calls that hand over gas, then the code that uses it | A program can only show that it does not apply; otherwise the code has to be read | Only what the program can show; the reading is outside this package | Checked by program, then read by an AI and decided by a person |
| `S8.1.A2` | A failing Rocket Pool burn is handled | L2 L3 | The use of rETH or Rocket Pool, then the code that uses it | A program can only show that it does not apply; otherwise the code has to be read | Only what the program can show; the reading is outside this package | Checked by program, then read by an AI and decided by a person |
| `S8.1.A3` | Loops and functions use gas sparingly | L2 L3 | The functions concerned, by file and line | The code has to be read | Outside this package | Read by an AI and decided by a person |
| `S8.1.A4` | The block gas limit cannot block the contract | L2 L3 | The functions concerned, by file and line | The code has to be read | Outside this package | Read by an AI and decided by a person |
| `S8.1.B1` | Try and catch get enough gas | L2 L3 | The use of try and catch, then the code that uses it | A program can only show that it does not apply; otherwise the code has to be read | Only what the program can show; the reading is outside this package | Checked by program, then read by an AI and decided by a person |

Meynord's checks on the same subject. They are related evidence, not a result:

- Projects: Meynord detectors on every published contract
- Launchpads: SC-2 Value functions reviewed

## S8.2 Resilience Against Resource Exhaustion

[Official text](https://scs.owasp.org/SCSVS/controls/SCSVS-BLOCK-2/)

| Id | What it asks | Level | What settles it | How far a program can go | Project Assessment | Full Service packages |
| --- | --- | --- | --- | --- | --- | --- |
| `S8.2.A1` | Nobody can block the contract for others | L2 L3 | The functions concerned, by file and line | The code has to be read | Outside this package | Read by an AI and decided by a person |
| `S8.2.A2` | ERC-165 checks survive very large answers | L2 L3 | The use of ERC-165, then the code that uses it | A program can only show that it does not apply; otherwise the code has to be read | Only what the program can show; the reading is outside this package | Checked by program, then read by an AI and decided by a person |
| `S8.2.A3` | Assertions cannot stop the service | L2 L3 | The use of assert, then the code that uses it | A program can only show that it does not apply; otherwise the code has to be read | Only what the program can show; the reading is outside this package | Checked by program, then read by an AI and decided by a person |
| `S8.2.A4` | Return values of outside calls are checked | L2 L3 | The functions concerned, by file and line | The code has to be read | Outside this package | Read by an AI and decided by a person |
| `S8.2.A5` | An unexpected revert does not stop the service | L2 L3 | The functions concerned, by file and line | The code has to be read | Outside this package | Read by an AI and decided by a person |
| `S8.2.A6` | ERC-165 checks do not use up resources | L2 L3 | The use of ERC-165, then the code that uses it | A program can only show that it does not apply; otherwise the code has to be read | Only what the program can show; the reading is outside this package | Checked by program, then read by an AI and decided by a person |

Meynord's checks on the same subject. They are related evidence, not a result:

- Projects: Meynord detectors on every published contract
- Launchpads: DV-2 Claim pays each buyer exactly once; LQ-3 Graduation can't be blocked or mispriced

## S9.1 State Management

[Official text](https://scs.owasp.org/SCSVS/controls/SCSVS-BRIDGE-1/)

| Id | What it asks | Level | What settles it | How far a program can go | Project Assessment | Full Service packages |
| --- | --- | --- | --- | --- | --- | --- |
| `S9.1.A1` | ETH that comes in can also go out | L2 L3 | The use of functions that take ETH, then the code that uses it | A program can only show that it does not apply; otherwise the code has to be read | Only what the program can show; the reading is outside this package | Checked by program, then read by an AI and decided by a person |
| `S9.1.A2` | Deleting a nested structure clears all of it | L2 L3 | The use of delete, then the code that uses it | A program can only show that it does not apply; otherwise the code has to be read | Only what the program can show; the reading is outside this package | Checked by program, then read by an AI and decided by a person |
| `S9.1.A3` | Small types in storage are encoded without damage | L2 L3 | The functions concerned, by file and line | The code has to be read | Outside this package | Read by an AI and decided by a person |
| `S9.1.A4` | Stored arrays of structs are read correctly | L2 L3 | The use of structs, then the code that uses it | A program can only show that it does not apply; otherwise the code has to be read | Only what the program can show; the reading is outside this package | Checked by program, then read by an AI and decided by a person |
| `S9.1.A5` | Copying empty byte arrays leaves no damage | L2 L3 | The use of .push() without a value, then the code that uses it | A program can only show that it does not apply; otherwise the code has to be read | Only what the program can show; the reading is outside this package | Checked by program, then read by an AI and decided by a person |
| `S9.1.B1` | Changes to a memory copy reach the real state | L2 L3 | The functions concerned, by file and line | The code has to be read | Outside this package | Read by an AI and decided by a person |

Meynord's checks on the same subject. They are related evidence, not a result:

- Projects: Meynord detectors on every published contract
- Launchpads: SC-2 Value functions reviewed

## S9.2 Data Privacy

[Official text](https://scs.owasp.org/SCSVS/controls/SCSVS-BRIDGE-2/)

| Id | What it asks | Level | What settles it | How far a program can go | Project Assessment | Full Service packages |
| --- | --- | --- | --- | --- | --- | --- |
| `S9.2.A1` | No secret is kept in a private variable | L2 L3 | The use of private variables, then the code that uses it | A program can only show that it does not apply; otherwise the code has to be read | Only what the program can show; the reading is outside this package | Checked by program, then read by an AI and decided by a person |
| `S9.2.B1` | Zero-knowledge proofs reveal nothing | L2 L3 | The use of zero-knowledge proofs, then the code that uses it | A program can only show that it does not apply; otherwise the code has to be read | Only what the program can show; the reading is outside this package | Checked by program, then read by an AI and decided by a person |
| `S9.2.B2` | Making and checking proofs is correct | L2 L3 | The use of zero-knowledge proofs, then the code that uses it | A program can only show that it does not apply; otherwise the code has to be read | Only what the program can show; the reading is outside this package | Checked by program, then read by an AI and decided by a person |
| `S9.2.B3` | Proofs work on the chain without weakening it | L2 L3 | The use of zero-knowledge proofs, then the code that uses it | A program can only show that it does not apply; otherwise the code has to be read | Only what the program can show; the reading is outside this package | Checked by program, then read by an AI and decided by a person |
| `S9.2.C1` | Private transactions stay confidential | L2 L3 | The use of confidential transactions or state, then the code that uses it | A program can only show that it does not apply; otherwise the code has to be read | Only what the program can show; the reading is outside this package | Checked by program, then read by an AI and decided by a person |
| `S9.2.C2` | Private transactions stay valid | L2 L3 | The use of confidential transactions or state, then the code that uses it | A program can only show that it does not apply; otherwise the code has to be read | Only what the program can show; the reading is outside this package | Checked by program, then read by an AI and decided by a person |
| `S9.2.D1` | Confidential contracts hide their state | L2 L3 | The use of confidential transactions or state, then the code that uses it | A program can only show that it does not apply; otherwise the code has to be read | Only what the program can show; the reading is outside this package | Checked by program, then read by an AI and decided by a person |
| `S9.2.D2` | Only allowed parties can read confidential data | L2 L3 | The use of confidential transactions or state, then the code that uses it | A program can only show that it does not apply; otherwise the code has to be read | Only what the program can show; the reading is outside this package | Checked by program, then read by an AI and decided by a person |

Meynord's checks on the same subject. They are related evidence, not a result:

- Projects: Committed secrets and vulnerable dependencies
- Trading platforms: IA-1 Access to systems and keys is described

## S9.3 Event Logging

[Official text](https://scs.owasp.org/SCSVS/controls/SCSVS-BRIDGE-3/)

| Id | What it asks | Level | What settles it | How far a program can go | Project Assessment | Full Service packages |
| --- | --- | --- | --- | --- | --- | --- |
| `S9.3.A1` | Critical changes emit an event | L2 L3 | The functions concerned, by file and line | The code has to be read | Outside this package | Read by an AI and decided by a person |
| `S9.3.A2` | Events show the changes correctly | L2 L3 | The functions concerned, by file and line | The code has to be read | Outside this package | Read by an AI and decided by a person |
| `S9.3.B1` | Event logs are analysed for anomalies | L2 L3 | Records of the live system | Evidence from the live system | Outside this package | Cannot be tested yet: it needs evidence from the live system |
| `S9.3.B2` | Unusual events raise an alert | L2 L3 | Records of the live system | Evidence from the live system | Outside this package | Cannot be tested yet: it needs evidence from the live system |

Meynord's checks on the same subject. They are related evidence, not a result:

- Projects: Meynord detectors on every published contract
- Launchpads: AG-5 Admin changes emit events and are documented
- Trading platforms: IA-4 Incidents and vulnerability reports are handled

## S9.4 Decentralized Storage

[Official text](https://scs.owasp.org/SCSVS/controls/SCSVS-BRIDGE-4/)

| Id | What it asks | Level | What settles it | How far a program can go | Project Assessment | Full Service packages |
| --- | --- | --- | --- | --- | --- | --- |
| `S9.4.A1` | Data on IPFS or Arweave is encrypted and access-controlled | L2 L3 | The use of data on IPFS or Arweave, then the code that uses it | A program can only show that it does not apply; otherwise the code has to be read | Outside this package | Cannot be tested yet: it needs evidence from the live system |
| `S9.4.A2` | Data on IPFS or Arweave has backups | L2 L3 | The use of data on IPFS or Arweave, then the code that uses it | A program can only show that it does not apply; otherwise the code has to be read | Outside this package | Cannot be tested yet: it needs evidence from the live system |

## S10.1 Optimizing Gas Usage

[Official text](https://scs.owasp.org/SCSVS/controls/SCSVS-DEFI-1/)

| Id | What it asks | Level | What settles it | How far a program can go | Project Assessment | Full Service packages |
| --- | --- | --- | --- | --- | --- | --- |
| `S10.1.A1` | Gas use is kept low | L2 L3 | The functions concerned, by file and line | The code has to be read | Outside this package | Read by an AI and decided by a person |
| `S10.1.B1` | The number of confirmations covers a reorganisation | L2 L3 | The use of Chainlink VRF, then the code that uses it | A program can only show that it does not apply; otherwise the code has to be read | Only what the program can show; the reading is outside this package | Checked by program, then read by an AI and decided by a person |

## S10.2 Efficient Contract Design

[Official text](https://scs.owasp.org/SCSVS/controls/SCSVS-DEFI-2/)

| Id | What it asks | Level | What settles it | How far a program can go | Project Assessment | Full Service packages |
| --- | --- | --- | --- | --- | --- | --- |
| `S10.2.A1` | Layer 2 scaling is considered | L2 L3 | Documents, tests or a statement of the team | Documents, tests or a statement of the team | Outside this package | Needs documents or tests of the team |
| `S10.2.A2` | The security of a layer 2 is checked before use | L2 L3 | Documents, tests or a statement of the team | Documents, tests or a statement of the team | Outside this package | Needs documents or tests of the team |

## S11.1 Tokens (ERC20, ERC721, ERC1155)

[Official text](https://scs.owasp.org/SCSVS/controls/SCSVS-COMP-1/)

| Id | What it asks | Level | What settles it | How far a program can go | Project Assessment | Full Service packages |
| --- | --- | --- | --- | --- | --- | --- |
| `S11.1.A1` | The total supply stays right while tokens are minted | L2 L3 | The use of the creation of tokens, then the code that uses it | A program can only show that it does not apply; otherwise the code has to be read | Only what the program can show; the reading is outside this package | Checked by program, then read by an AI and decided by a person |
| `S11.1.A2` | Tokens with more than one address are handled | L2 L3 | The functions concerned, by file and line | The code has to be read | Outside this package | Read by an AI and decided by a person |
| `S11.1.A3` | Transfers of zero are handled | L2 L3 | The functions concerned, by file and line | The code has to be read | Outside this package | Read by an AI and decided by a person |
| `S11.1.A4` | Transfers of zero are handled (the source lists it twice) | L2 L3 | The functions concerned, by file and line | The code has to be read | Outside this package | Read by an AI and decided by a person |
| `S11.1.A5` | Tokens that refuse a transfer of zero are handled | L2 L3 | The functions concerned, by file and line | The code has to be read | Outside this package | Read by an AI and decided by a person |
| `S11.1.A6` | Tokens that do not follow ERC-20 are handled | L2 L3 | The functions concerned, by file and line | The code has to be read | Outside this package | Read by an AI and decided by a person |

Meynord's checks on the same subject. They are related evidence, not a result:

- Projects: Admin powers: mint, pause, blacklist, tax, proxy, upgrade; Meynord detectors on every published contract
- Launchpads: SC-5 Token on sale has no harmful powers
- Trading platforms: TM-1 Token listing or screening rules are stated

## S11.2 NFT Security

[Official text](https://scs.owasp.org/SCSVS/controls/SCSVS-COMP-2/)

| Id | What it asks | Level | What settles it | How far a program can go | Project Assessment | Full Service packages |
| --- | --- | --- | --- | --- | --- | --- |
| `S11.2.A1` | NFTs are made and moved by the standards | L2 L3 | The use of NFTs, then the code that uses it | A program can only show that it does not apply; otherwise the code has to be read | Only what the program can show; the reading is outside this package | Checked by program, then read by an AI and decided by a person |
| `S11.2.A2` | NFT data is intact and minting is protected | L2 L3 | The use of NFTs, then the code that uses it | A program can only show that it does not apply; otherwise the code has to be read | Only what the program can show; the reading is outside this package | Checked by program, then read by an AI and decided by a person |
| `S11.2.A3` | Royalties and burning cannot be abused | L2 L3 | The use of NFTs, then the code that uses it | A program can only show that it does not apply; otherwise the code has to be read | Only what the program can show; the reading is outside this package | Checked by program, then read by an AI and decided by a person |

## S11.3 Vaults

[Official text](https://scs.owasp.org/SCSVS/controls/SCSVS-COMP-3/)

| Id | What it asks | Level | What settles it | How far a program can go | Project Assessment | Full Service packages |
| --- | --- | --- | --- | --- | --- | --- |
| `S11.3.A1` | Withdrawal queues of stETH are handled | L2 L3 | The use of stETH or wstETH, then the code that uses it | A program can only show that it does not apply; otherwise the code has to be read | Only what the program can show; the reading is outside this package | Checked by program, then read by an AI and decided by a person |
| `S11.3.A2` | stETH and wstETH are converted correctly | L2 L3 | The use of stETH or wstETH, then the code that uses it | A program can only show that it does not apply; otherwise the code has to be read | Only what the program can show; the reading is outside this package | Checked by program, then read by an AI and decided by a person |

## S11.4 Liquid Staking

[Official text](https://scs.owasp.org/SCSVS/controls/SCSVS-COMP-4/)

| Id | What it asks | Level | What settles it | How far a program can go | Project Assessment | Full Service packages |
| --- | --- | --- | --- | --- | --- | --- |
| `S11.4.A1` | Detaching sfrxETH from frxETH is robust | L2 L3 | The use of sfrxETH or frxETH, then the code that uses it | A program can only show that it does not apply; otherwise the code has to be read | Only what the program can show; the reading is outside this package | Checked by program, then read by an AI and decided by a person |
| `S11.4.A2` | Users are warned when the sfrxETH rate may change | L2 L3 | The use of sfrxETH or frxETH, then the code that uses it | A program can only show that it does not apply; otherwise the code has to be read | Outside this package | Cannot be tested yet: it needs evidence from the live system |

## S11.5 Liquidity Pools (AMMs)

[Official text](https://scs.owasp.org/SCSVS/controls/SCSVS-COMP-5/)

| Id | What it asks | Level | What settles it | How far a program can go | Project Assessment | Full Service packages |
| --- | --- | --- | --- | --- | --- | --- |
| `S11.5.A1` | Marked by OWASP as unfinished and to be removed | – | Not used | Marked by the standard as to be removed | Not used | Not used |

Meynord's checks on the same subject. They are related evidence, not a result:

- Projects: Liquidity depth in every pool
- Launchpads: LQ-1 Promised liquidity is added by the contract

## S11.6 Uniswap V4 Hook

[Official text](https://scs.owasp.org/SCSVS/controls/SCSVS-COMP-6/)

| Id | What it asks | Level | What settles it | How far a program can go | Project Assessment | Full Service packages |
| --- | --- | --- | --- | --- | --- | --- |
| `S11.6.A1` | Uniswap's math libraries are used correctly | L2 L3 | The use of Uniswap's math libraries, then the code that uses it | A program can only show that it does not apply; otherwise the code has to be read | Only what the program can show; the reading is outside this package | Checked by program, then read by an AI and decided by a person |

Meynord's checks on the same subject. They are related evidence, not a result:

- Projects: Liquidity depth in every pool
- Launchpads: LQ-1 Promised liquidity is added by the contract; LQ-3 Graduation can't be blocked or mispriced

[Standards](README.md)
