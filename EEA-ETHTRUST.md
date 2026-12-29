# EEA EthTrust Security Levels

How Meynord maps the evidence in a report to EEA EthTrust.

> This is Meynord's own mapping of the evidence in this report. It is not a certificate or an approval by OWASP or the Enterprise Ethereum Alliance, and no level is claimed. A program or an AI that reads code is not a manual review.

| Item | Recorded |
| --- | --- |
| Version | Version 3, March 2025 |
| Note | Checked against the stable address of version 3. The 11 good practices are recommendations: they are not needed for a level. |
| Edition used by Meynord | `EthTrust-SL-v3` |
| Official text | [https://entethalliance.org/specs/ethtrust-sl/v3/](https://entethalliance.org/specs/ethtrust-sl/v3/) |
| Version used | [Source](https://entethalliance.org/specs/ethtrust-sl/v3/checklist.html) |
| Read on | 2026-12-29 |
| Covers | Smart contracts written in Solidity. Other languages, websites and servers are not covered. |
| Requirements | 81 |
| Licence of the standard | Apache 2.0 |

## Depth of each package

| What is done | Project Assessment | Project Full Security Audit | Launchpad Assessment | Trading Platform Assessment |
| --- | --- | --- | --- | --- |
| Checked by program | 29 | 0 | 0 | 0 |
| Only what the program can show; the reading is outside this package | 20 | 0 | 0 | 0 |
| Follows from the other results | 2 | 2 | 2 | 2 |
| Outside this package | 30 | 0 | 0 | 0 |
| Checked by program, then read by an AI and decided by a person | 0 | 49 | 49 | 49 |
| Read by an AI and decided by a person | 0 | 16 | 16 | 16 |
| Needs documents or tests of the team | 0 | 14 | 14 | 14 |
| **All requirements** | **81** | **81** | **81** | **81** |

Outside this package is not the same as not tested yet or not applicable. The counts describe the work, not a result. The three Full Service packages do the same work here; the contracts in scope differ.

The short wording below is Meynord's own. Follow the link of a group for the official text.

## Level S

[Official text](https://entethalliance.org/specs/ethtrust-sl/v3/)

| Id | What it asks | Level | What settles it | How far a program can go | Project Assessment | Full Service packages |
| --- | --- | --- | --- | --- | --- | --- |
| `1-eip155-chainid` | Transaction hashes include the chain id | S | The use of signatures, then the code that uses it | A program can only show that it does not apply; otherwise the code has to be read | Only what the program can show; the reading is outside this package | Checked by program, then read by an AI and decided by a person |
| `1-no-create2` | No CREATE2 | S | The use of CREATE2 | A program can decide it | Checked by program | Checked by program, then read by an AI and decided by a person |
| `1-no-tx.origin` | No tx.origin | S | The use of tx.origin | A program can decide it | Checked by program | Checked by program, then read by an AI and decided by a person |
| `1-exact-balance-check` | No test for an exact balance | S | The use of balances | A program can decide it | Checked by program | Checked by program, then read by an AI and decided by a person |
| `1-no-hashing-consecutive-variable-length-args` | No two variable-length values side by side in abi.encodePacked | S | The use of abi.encodePacked | A program can decide it | Checked by program | Checked by program, then read by an AI and decided by a person |
| `1-self-destruct` | No selfdestruct | S | The use of selfdestruct | A program can decide it | Checked by program | Checked by program, then read by an AI and decided by a person |
| `1-no-assembly` | No inline assembly | S | The use of inline assembly | A program can decide it | Checked by program | Checked by program, then read by an AI and decided by a person |
| `1-unicode-bdo` | No hidden text-direction characters | S | The use of hidden direction characters | A program can decide it | Checked by program | Checked by program, then read by an AI and decided by a person |
| `1-check-return` | The result of every low-level call is checked | S | The use of low-level calls | A program can decide it | Checked by program | Checked by program, then read by an AI and decided by a person |
| `1-use-c-e-i` | State is updated before external calls | S | The functions concerned, by file and line | The code has to be read | Outside this package | Read by an AI and decided by a person |
| `1-delegatecall` | No delegatecall | S | The use of delegatecall | A program can decide it | Checked by program | Checked by program, then read by an AI and decided by a person |
| `1-compiler-SOL-2023-3` | Compiler bug SOL-2023-3: verbatim in Yul | S | The compiler version and the use of verbatim | A program can decide it | Checked by program | Checked by program, then read by an AI and decided by a person |
| `1-compiler-SOL-2022-6` | Compiler bug SOL-2022-6: ABI encoding of calldata arrays | S | The compiler version and the use of calldata arguments | A program can decide it | Checked by program | Checked by program, then read by an AI and decided by a person |
| `1-compiler-SOL-2022-5-push` | Compiler bug SOL-2022-5: copying bytes with .push() | S | The compiler version and the use of .push() without a value | A program can decide it | Checked by program | Checked by program, then read by an AI and decided by a person |
| `1-compiler-SOL-2022-3` | Compiler bug SOL-2022-3: data location changed by inheritance | S | The compiler version and the use of calldata arguments | A program can decide it | Checked by program | Checked by program, then read by an AI and decided by a person |
| `1-compiler-SOL-2022-2` | Compiler bug SOL-2022-2: nested arrays | S | The compiler version and the use of nested arrays | A program can decide it | Checked by program | Checked by program, then read by an AI and decided by a person |
| `1-compiler-SOL-2022-1` | Compiler bug SOL-2022-1: bytesNN literals in abi.encodeCall | S | The compiler version and the use of abi.encodeCall | A program can decide it | Checked by program | Checked by program, then read by an AI and decided by a person |
| `1-compiler-sol-2021-4` | Compiler bug SOL-2021-4: short custom value types | S | The compiler version and the use of value types of its own | A program can decide it | Checked by program | Checked by program, then read by an AI and decided by a person |
| `1-compiler-SOL-2021-2` | Compiler bug SOL-2021-2: abi.decode from memory | S | The compiler version and the use of abi.decode | A program can decide it | Checked by program | Checked by program, then read by an AI and decided by a person |
| `1-compiler-SOL-2021-1` | Compiler bug SOL-2021-1: keccak with the optimizer | S | The compiler version and the use of inline assembly | A program can decide it | Checked by program | Checked by program, then read by an AI and decided by a person |
| `1-compiler-060` | Compiler 0.8.0 or newer | S | The compiler version | A program can decide it | Checked by program | Checked by program, then read by an AI and decided by a person |
| `1-no-ancient-compilers` | No compiler older than 0.3 | S | The compiler version | A program can decide it | Checked by program | Checked by program, then read by an AI and decided by a person |

Meynord's checks on the same subject. They are related evidence, not a result:

- Projects: Contracts verified and matching their source; Meynord detectors on every published contract
- Launchpads: SC-1 Source matches deployed code; SC-2 Value functions reviewed
- Trading platforms: TE-1 Where orders execute is disclosed

## Level M

[Official text](https://entethalliance.org/specs/ethtrust-sl/v3/)

| Id | What it asks | Level | What settles it | How far a program can go | Project Assessment | Full Service packages |
| --- | --- | --- | --- | --- | --- | --- |
| `2-pass-l1` | All level S items are met | M | The results of the other requirements | Follows from the results of other requirements | Follows from the other results | Follows from the other results |
| `2-enforce-eval-order` | Evaluation order cannot change a result | M | The functions concerned, by file and line | The code has to be read | Outside this package | Read by an AI and decided by a person |
| `2-verify-exact-balance-check` | Exact balance tests survive unexpected transfers | M | The use of balances, then the code that uses it | A program can only show that it does not apply; otherwise the code has to be read | Only what the program can show; the reading is outside this package | Checked by program, then read by an AI and decided by a person |
| `2-unicode-bdo` | Direction control characters, if any, do not mislead | M | The use of hidden direction characters, then the code that uses it | A program can only show that it does not apply; otherwise the code has to be read | Only what the program can show; the reading is outside this package | Checked by program, then read by an AI and decided by a person |
| `2-no-homoglyph-attack` | No look-alike characters that mislead | M | The use of letters outside the English alphabet | A program can decide it | Checked by program | Checked by program, then read by an AI and decided by a person |
| `2-external-calls` | External calls reach only reviewed code | M | The functions concerned, by file and line | The code has to be read | Outside this package | Read by an AI and decided by a person |
| `2-avoid-readonly-reentrancy` | Protected against read-only re-entrancy | M | The functions concerned, by file and line | The code has to be read | Outside this package | Read by an AI and decided by a person |
| `2-handle-return` | Failures of external calls are handled | M | The functions concerned, by file and line | The code has to be read | Outside this package | Read by an AI and decided by a person |
| `2-documented` | Special code (assembly, delegatecall and the like) is explained | M | The functions concerned, by file and line | The code has to be read | Outside this package | Read by an AI and decided by a person |
| `2-check-rounding` | Rounding cannot be exploited | M | The use of divisions, then the code that uses it | A program can only show that it does not apply; otherwise the code has to be read | Only what the program can show; the reading is outside this package | Checked by program, then read by an AI and decided by a person |
| `2-self-destruct` | Only authorised callers can destroy a contract | M | The use of selfdestruct, then the code that uses it | A program can only show that it does not apply; otherwise the code has to be read | Only what the program can show; the reading is outside this package | Checked by program, then read by an AI and decided by a person |
| `2-safe-assembly` | Assembly avoids the known attack patterns | M | The use of inline assembly, then the code that uses it | A program can only show that it does not apply; otherwise the code has to be read | Only what the program can show; the reading is outside this package | Checked by program, then read by an AI and decided by a person |
| `2-protect-create2` | CREATE2 deploys only reviewed code | M | The use of CREATE2, then the code that uses it | A program can only show that it does not apply; otherwise the code has to be read | Only what the program can show; the reading is outside this package | Checked by program, then read by an AI and decided by a person |
| `2-overflow-underflow` | No unguarded overflow or underflow | M | The compiler version, unchecked blocks and assembly | A program can decide it | Checked by program | Checked by program, then read by an AI and decided by a person |
| `2-random-enough` | Randomness is hard enough to predict | M | The use of random numbers, then the code that uses it | A program can only show that it does not apply; otherwise the code has to be read | Only what the program can show; the reading is outside this package | Checked by program, then read by an AI and decided by a person |
| `2-block-data-misuse` | Block time and number are not misused | M | The use of block data, then the code that uses it | A program can only show that it does not apply; otherwise the code has to be read | Only what the program can show; the reading is outside this package | Checked by program, then read by an AI and decided by a person |
| `2-signature-verification` | Signatures are verified properly | M | The use of signatures, then the code that uses it | A program can only show that it does not apply; otherwise the code has to be read | Only what the program can show; the reading is outside this package | Checked by program, then read by an AI and decided by a person |
| `2-malleable-signatures-for-replay` | A signature cannot be replayed | M | The use of signatures, then the code that uses it | A program can only show that it does not apply; otherwise the code has to be read | Only what the program can show; the reading is outside this package | Checked by program, then read by an AI and decided by a person |
| `2-compiler-SOL-2023-1` | Compiler bug SOL-2023-1: selector in compound expressions | M | The compiler version and the use of .selector | A program can decide it | Checked by program | Checked by program, then read by an AI and decided by a person |
| `2-compiler-SOL-2022-7` | Compiler bug SOL-2022-7: return or stop in assembly | M | The compiler version and the use of inline assembly | A program can decide it | Checked by program | Checked by program, then read by an AI and decided by a person |
| `2-compiler-SOL-2022-5-assembly` | Compiler bug SOL-2022-5: assembly reading copied bytes | M | The compiler version and the use of inline assembly | A program can decide it | Checked by program | Checked by program, then read by an AI and decided by a person |
| `2-compiler-SOL-2022-4` | Compiler bug SOL-2022-4: memory shared across assembly blocks | M | The compiler version and the use of inline assembly | A program can decide it | Checked by program | Checked by program, then read by an AI and decided by a person |
| `2-compiler-SOL-2021-3` | Compiler bug SOL-2021-3: signed immutables read in assembly | M | The compiler version and the use of short signed immutables | A program can decide it | Checked by program | Checked by program, then read by an AI and decided by a person |
| `2-compiler-060` | Payment checks if the compiler is older than 0.8.0 | M | The compiler version | A program can decide it | Checked by program | Checked by program, then read by an AI and decided by a person |

Meynord's checks on the same subject. They are related evidence, not a result:

- Projects: Admin powers: mint, pause, blacklist, tax, proxy, upgrade; Meynord detectors on every published contract
- Launchpads: SC-2 Value functions reviewed; AG-1 Contracts holding funds can't be replaced
- Trading platforms: WA-4 Withdrawals need the user and cannot be blocked unfairly; TE-1 Where orders execute is disclosed

## Level Q

[Official text](https://entethalliance.org/specs/ethtrust-sl/v3/)

| Id | What it asks | Level | What settles it | How far a program can go | Project Assessment | Full Service packages |
| --- | --- | --- | --- | --- | --- | --- |
| `3-pass-l2` | All level M items are met | Q | The results of the other requirements | Follows from the results of other requirements | Follows from the other results | Follows from the other results |
| `3-timelock-for-privileged-actions` | Sensitive actions wait behind a timelock | Q | The use of privileged accounts, then the code that uses it | A program can only show that it does not apply; otherwise the code has to be read | Only what the program can show; the reading is outside this package | Checked by program, then read by an AI and decided by a person |
| `3-linted` | No unused variables or reused names | Q | The functions concerned, by file and line | The code has to be read | Outside this package | Read by an AI and decided by a person |
| `3-enough-gas` | Growing data cannot run a function out of gas | Q | The functions concerned, by file and line | The code has to be read | Outside this package | Read by an AI and decided by a person |
| `3-protect-gas` | Others cannot waste or drain gas | Q | The functions concerned, by file and line | The code has to be read | Outside this package | Read by an AI and decided by a person |
| `3-check-oracles` | Safe when an oracle fails | Q | The use of an oracle or a price feed, then the code that uses it | A program can only show that it does not apply; otherwise the code has to be read | Only what the program can show; the reading is outside this package | Checked by program, then read by an AI and decided by a person |
| `3-block-front-running` | Protected against ordering attacks | Q | The functions concerned, by file and line | The code has to be read | Outside this package | Read by an AI and decided by a person |
| `3-block-mev` | Protected against MEV | Q | The functions concerned, by file and line | The code has to be read | Outside this package | Read by an AI and decided by a person |
| `3-protect-governance` | Governance cannot be taken over | Q | The use of voting or proposals, then the code that uses it | A program can only show that it does not apply; otherwise the code has to be read | Only what the program can show; the reading is outside this package | Checked by program, then read by an AI and decided by a person |
| `3-all-valid-inputs` | All inputs are validated | Q | The functions concerned, by file and line | The code has to be read | Outside this package | Read by an AI and decided by a person |
| `3-event-on-state-change` | State changes emit events | Q | The functions concerned, by file and line | The code has to be read | Outside this package | Read by an AI and decided by a person |
| `3-no-private-data` | No private data on chain | Q | The functions concerned, by file and line | The code has to be read | Outside this package | Read by an AI and decided by a person |
| `3-intended-replay` | Any reuse of a signature is intended and safe | Q | The use of signatures, then the code that uses it | A program can only show that it does not apply; otherwise the code has to be read | Only what the program can show; the reading is outside this package | Checked by program, then read by an AI and decided by a person |
| `3-documented` | The business logic is documented | Q | Documents, tests or a statement of the team | Documents, tests or a statement of the team | Outside this package | Needs documents or tests of the team |
| `3-document-system` | The system design is documented | Q | Documents, tests or a statement of the team | Documents, tests or a statement of the team | Outside this package | Needs documents or tests of the team |
| `3-document-threats` | Threat models are written down | Q | Documents, tests or a statement of the team | Documents, tests or a statement of the team | Outside this package | Needs documents or tests of the team |
| `3-annotate` | Public functions have NatSpec comments | Q | The functions concerned, by file and line | The code has to be read | Outside this package | Read by an AI and decided by a person |
| `3-implement-as-documented` | The code behaves as documented | Q | Documents, tests or a statement of the team | Documents, tests or a statement of the team | Outside this package | Needs documents or tests of the team |
| `3-access-control` | Privileged access is the least necessary | Q | The use of privileged accounts, then the code that uses it | A program can only show that it does not apply; otherwise the code has to be read | Only what the program can show; the reading is outside this package | Checked by program, then read by an AI and decided by a person |
| `3-revocable-permisions` | Permissions can be revoked and transferred | Q | The use of privileged accounts, then the code that uses it | A program can only show that it does not apply; otherwise the code has to be read | Only what the program can show; the reading is outside this package | Checked by program, then read by an AI and decided by a person |
| `3-no-single-admin-eoa` | No single key holds critical admin powers | Q | The use of privileged accounts, then the code that uses it | A program can only show that it does not apply; otherwise the code has to be read | Only what the program can show; the reading is outside this package | Checked by program, then read by an AI and decided by a person |
| `3-external-calls` | External calls are justified and documented | Q | The functions concerned, by file and line | The code has to be read | Outside this package | Read by an AI and decided by a person |
| `3-verify-tx.origin` | Each use of tx.origin is justified | Q | The use of tx.origin, then the code that uses it | A program can only show that it does not apply; otherwise the code has to be read | Only what the program can show; the reading is outside this package | Checked by program, then read by an AI and decided by a person |
| `3-consistent-solidity-output` | The pragma always gives the same compiled code | Q | The version line of every file, then the settings the code is built with | A program finds the places; a person or an AI has to judge them | Only what the program can show; the reading is outside this package | Checked by program, then read by an AI and decided by a person |

Meynord's checks on the same subject. They are related evidence, not a result:

- Projects: Admin powers: mint, pause, blacklist, tax, proxy, upgrade; Which reviews the team claims, and what they cover
- Launchpads: SC-2 Value functions reviewed; SC-3 Independent review covers this version; TR-2 Docs match the contracts
- Trading platforms: TE-1 Where orders execute is disclosed; IA-3 An independent security report covers it

## Recommended good practice

[Official text](https://entethalliance.org/specs/ethtrust-sl/v3/)

| Id | What it asks | Level | What settles it | How far a program can go | Project Assessment | Full Service packages |
| --- | --- | --- | --- | --- | --- | --- |
| `R-check-new-bugs` | Newly announced compiler bugs are checked | GP | Documents, tests or a statement of the team | Documents, tests or a statement of the team | Outside this package | Needs documents or tests of the team |
| `R-meet-all-possible` | Higher-level items are met where possible | GP | Documents, tests or a statement of the team | Documents, tests or a statement of the team | Outside this package | Needs documents or tests of the team |
| `R-use-latest-compiler` | The latest stable compiler is used | GP | Documents, tests or a statement of the team | Documents, tests or a statement of the team | Outside this package | Needs documents or tests of the team |
| `R-clean-code` | The code is easy to read | GP | Documents, tests or a statement of the team | Documents, tests or a statement of the team | Outside this package | Needs documents or tests of the team |
| `R-follow-erc-standards` | Final ERC standards are followed | GP | Documents, tests or a statement of the team | Documents, tests or a statement of the team | Outside this package | Needs documents or tests of the team |
| `R-define-license` | A software licence is declared | GP | The licence line of every file | A program can decide it | Checked by program | Checked by program, then read by an AI and decided by a person |
| `R-notify-news` | New weaknesses are reported responsibly | GP | Documents, tests or a statement of the team | Documents, tests or a statement of the team | Outside this package | Needs documents or tests of the team |
| `R-fuzzing-in-testing` | Fuzz testing is used | GP | Documents, tests or a statement of the team | Documents, tests or a statement of the team | Outside this package | Needs documents or tests of the team |
| `R-mutation-testing` | Mutation testing is used | GP | Documents, tests or a statement of the team | Documents, tests or a statement of the team | Outside this package | Needs documents or tests of the team |
| `R-formal-verification` | Formal verification is done | GP | Documents, tests or a statement of the team | Documents, tests or a statement of the team | Outside this package | Needs documents or tests of the team |
| `R-multisig-threshold` | Multisigs need enough signers | GP | The use of a multisig or a Safe guard, then the code that uses it | A program can only show that it does not apply; otherwise the code has to be read | Outside this package | Needs documents or tests of the team |

Meynord's checks on the same subject. They are related evidence, not a result:

- Projects: Public repository, age, commits and licence; Which reviews the team claims, and what they cover
- Launchpads: SC-3 Independent review covers this version; FE-4 Security contact and incident process
- Trading platforms: IA-3 An independent security report covers it; IA-4 Incidents and vulnerability reports are handled

[Standards](README.md)
