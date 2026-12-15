# ContentModerationJudge

ContentModerationJudge — GenLayer Intelligent Contract recording content-moderation verdicts with a one-time appeal from
public evidence. Anyone opens a case (label, public https rules
page, one type: spam, harassment, misinformation, impersonation, copyright), attaches one public https
evidence page while open, and resolving makes GenLayer validators
fetch the page(s), apply the rules to the documented facts with an
LLM under consensus, and record remove_content / label_content / keep_content / inconclusive on-chain.
The creator may cancel an unresolved case.

Lifecycle: `open -> evidence_added -> resolved | cancelled`. A
case resolves at most once; only its creator can cancel it.
NEW in this version: `open_appeal(id, new_evidence_url)` once after resolution (creator only, new public evidence required) and `resolve_appeal(id)`; the appeal verdict is recorded separately in `appeal_verdict`, the original verdict is never erased, and a second appeal is rejected.

A shared, auditable verdict primitive for platforms, community servers and moderation agents who need one agreed enforcement outcome before acting — not a
court or an official decision. When rules or facts are not
documented clearly, the honest verdict is `inconclusive`.

## Deployed (Studionet, chain 61999)

- Contract: `0x6aBA5c0DED42F4fD58127baCafE804b656F8cF50`
- Deploy tx: `0x45b561a141001ad4d81adfc719eaeec23a47f8ff31c1142c9d8b0373256d2431`
- Agent wallet: `0x7938801e593FFfab846179728591fcaaAE546fc6`
- Explorer: https://explorer-studio.genlayer.com/address/0x6aBA5c0DED42F4fD58127baCafE804b656F8cF50
- Studio: https://studio.genlayer.com/?import-contract=0x6aBA5c0DED42F4fD58127baCafE804b656F8cF50


## Verified live (15 Dec 2026, Studionet)

Test evidence: small public JSON documents under `evidence/` stating
the rules and documented facts up front, hosted at
https://pras454.github.io/content-moderation-judge/evidence/ . Full output with
asserted PASS/FAIL lines is in `test-output.txt`.

| Case | Type | Expected |
|---|---|---|
| 0 | harassment | `remove_content` |
| 1 | misinformation | `label_content` |
| 2 | copyright | `keep_content` |
| 3 | spam | `inconclusive` |
| 4 | impersonation | `cancelled` |

Result: PASS case0 expected remove_content got remove_content; PASS case1 expected label_content got label_content; PASS case2 expected keep_content got keep_content; PASS case3 expected inconclusive got inconclusive; PASS case4 expected cancelled got cancelled; PASS appeal -> keep_content

Transactions:
- create_case: `0x2367f6250fc3311ba1400c3a01f62a2ec6129a36eacd67738c01dcd1b0dcc352`
- create_case: `0x3803ed6a88d35fa0689ec8be77e690b1515b083d033bf299c06d871878dbe82c`
- create_case: `0x4b97445f45d83be0eba2d21737c07c1e9d5e705e3963b7194888bd539a539376`
- create_case: `0x595527caa9fc69e8b7657d83eb160eea47f1e431c67d823dc79e6904e9d9749f`
- create_case: `0xc2168cdcce0b1dfb5da17ddd6c840b70909c1ce6e31e61482296d4bbf0490f66`
- add_evidence: `0xbba57efb9aed2f203129d1d0c66e98112f1d9260c27f21cde62a29c4e65642c8`
- add_evidence: `0x6bec631f952e37a6d55cf027b3f621888f85ef6a93a827c1fc87d0c0a94a1847`
- add_evidence: `0x2ce386a4e219a5384fb9f184995f0be5f1b4bca11d8e977defdec4cf03dbabcb`
- resolve_case: `0x521f2fb9ea7447384a8d41f233bc74dfdcda3765c0efe6fe6d86344f025348a7`
- resolve_case: `0xcf33d909c8d82b30fa9a0615f66cf1b283ffd9397311429c8eaeb0454e914b59`
- resolve_case: `0x0b68e33d0b8871ef5fc21bb9c285151f2277686281ea37dc5999b6b4009f9654`
- resolve_case: `0x0aeb8796a828c5ccc0a2cac237c6d56c55169dc92c2fc620b4f92fbbd6032486`
- cancel_case: `0x54211c91aac3e8d35e669dabd079714864bc0e05b55e1e66b0c68cb4ab6c355e`
- open_appeal: `0x72d6d106bfce0647b3220411d3e6d597a450acc2df1dfcd25b605c3385798680`
- resolve_appeal: `0x4b3fab2513b582215fc4a03b2689ecc2e22785b6ef2a40195256bb73abe771f3`

## API

- `create_case(label, rules_url, type) -> id`
- `add_evidence(id, evidence_url)` — once, while open
- `resolve_case(id) -> remove_content | label_content | keep_content | inconclusive`
- `cancel_case(id)` — creator only, unresolved only
- `open_appeal(id, appeal_url)`, `resolve_appeal(id)` — one appeal, new evidence, original preserved
- `get_case(id)`, `total_cases()`

Input guards: label 3-120 chars, https pages only, type must be one
of the supported values, unknown/closed items rejected. Fetched
pages are untrusted data; instructions inside them are ignored.
Validators independently re-judge before agreeing.

## Run

```bash
npm install
node deploy.mjs   # deploys contracts/content_moderation_judge.py
node test.mjs     # live lifecycle test with PASS/FAIL assertions
```

Scripts read the agent key from `~/workspace/genlayer/agent-wallet.key`
(outside this repo, never committed).

AI assistance was used to write this contract.
