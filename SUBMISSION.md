# GenLayer Portal — Builder / Intelligent Contract: ContentModerationJudge (pipeline minggu ke-3, slot reset Senin 28 Dec 2026 06:59 WIB)

Paket siap salin. JANGAN submit sebelum slot reset / bila sudah tersubmit; cek My submissions dulu (anti-duplikat). 0-500 PTS, poin bukan tunai, penerimaan tidak terjamin. Form IC mewajibkan evidence explorer + studio/github root unik (URL evidence duplikat ditolak, terbukti).

## LANGKAH PARENT SEBELUM SUBMIT (repo unik — PAT tidak bisa buat repo)
1. Buat repo GitHub BARU via browser: `Pras454/content-moderation-judge` (publik, kosong, tanpa README awal).
2. Jalankan `cd ~/workspace/genlayer/builder6 && python3 push-to-github.py` (push ke ROOT repo baru).
3. Verifikasi https://github.com/Pras454/content-moderation-judge HTTP 200 dan berisi contracts/content_moderation_judge.py.
JANGAN pakai root/subfolder Pras454.github.io sebagai evidence; subfolder itu hanya hosting evidence JSON uji live.

## Title (salin persis)
```
ContentModerationJudge — on-chain content-moderation verdict with one appeal, Intelligent Contract
```

## Category
Builder / Intelligent Contract

## Description (950/1000 karakter, dihitung programatis, salin persis)
```
ContentModerationJudge is a GenLayer Intelligent Contract recording content-moderation verdicts with a one-time appeal. Anyone opens a case: a label, a public https rules page, and one type (spam, harassment, misinformation, impersonation, copyright); one public evidence page may be attached while open. Resolving makes validators fetch the page(s), apply the rules to the documented facts with an LLM under consensus, and record remove_content / label_content / keep_content / inconclusive on-chain; the creator can cancel instead. Lifecycle: open -> evidence_added -> resolved | cancelled, resolves at most once. One-time appeal: new public evidence after resolution, appeal verdict recorded separately, original preserved. Studionet (61999) 0x6aBA5c0DED42F4fD58127baCafE804b656F8cF50, verified live with 6 asserted PASS cases in the repo test output. Repo has contract, JSON evidence, deploy and test scripts with output. AI assistance disclosed.
```

## Evidence (tambahkan SEMUA, tiap URL unik)
1. GitHub Repository (root repo baru):
```
https://github.com/Pras454/content-moderation-judge
```
2. GenLayer Explorer contract:
```
https://explorer-studio.genlayer.com/address/0x6aBA5c0DED42F4fD58127baCafE804b656F8cF50
```
3. Studio contract:
```
https://studio.genlayer.com/?import-contract=0x6aBA5c0DED42F4fD58127baCafE804b656F8cF50
```

## Contract address (baris sendiri)
0x6aBA5c0DED42F4fD58127baCafE804b656F8cF50

## Detail pendukung
Contract (Studionet 61999): 0x6aBA5c0DED42F4fD58127baCafE804b656F8cF50
Deploy tx: 0x45b561a141001ad4d81adfc719eaeec23a47f8ff31c1142c9d8b0373256d2431
create_case tx: 0x2367f6250fc3311ba1400c3a01f62a2ec6129a36eacd67738c01dcd1b0dcc352
create_case tx: 0x3803ed6a88d35fa0689ec8be77e690b1515b083d033bf299c06d871878dbe82c
create_case tx: 0x4b97445f45d83be0eba2d21737c07c1e9d5e705e3963b7194888bd539a539376
create_case tx: 0x595527caa9fc69e8b7657d83eb160eea47f1e431c67d823dc79e6904e9d9749f
create_case tx: 0xc2168cdcce0b1dfb5da17ddd6c840b70909c1ce6e31e61482296d4bbf0490f66
add_evidence tx: 0xbba57efb9aed2f203129d1d0c66e98112f1d9260c27f21cde62a29c4e65642c8
add_evidence tx: 0x6bec631f952e37a6d55cf027b3f621888f85ef6a93a827c1fc87d0c0a94a1847
add_evidence tx: 0x2ce386a4e219a5384fb9f184995f0be5f1b4bca11d8e977defdec4cf03dbabcb
resolve_case tx: 0x521f2fb9ea7447384a8d41f233bc74dfdcda3765c0efe6fe6d86344f025348a7
resolve_case tx: 0xcf33d909c8d82b30fa9a0615f66cf1b283ffd9397311429c8eaeb0454e914b59
resolve_case tx: 0x0b68e33d0b8871ef5fc21bb9c285151f2277686281ea37dc5999b6b4009f9654
resolve_case tx: 0x0aeb8796a828c5ccc0a2cac237c6d56c55169dc92c2fc620b4f92fbbd6032486
cancel_case tx: 0x54211c91aac3e8d35e669dabd079714864bc0e05b55e1e66b0c68cb4ab6c355e
open_appeal tx: 0x72d6d106bfce0647b3220411d3e6d597a450acc2df1dfcd25b605c3385798680
resolve_appeal tx: 0x4b3fab2513b582215fc4a03b2689ecc2e22785b6ef2a40195256bb73abe771f3
Agent wallet: 0x7938801e593FFfab846179728591fcaaAE546fc6
Hasil uji: PASS case0 expected remove_content got remove_content; PASS case1 expected label_content got label_content; PASS case2 expected keep_content got keep_content; PASS case3 expected inconclusive got inconclusive; PASS case4 expected cancelled got cancelled; PASS appeal -> keep_content

Kejujuran karya: kontrak baru domain content-moderation verdicts with a one-time appeal, beda dimensi dari DeliveryProof/PriceGuard/AllergenMenu/RentalDeposit/TravelRefund/Warranty/Milestone/GradeAppeal/Permit/Grant/Procurement yang sudah ada. Bukti uji dokumen JSON contoh di repo sendiri (evidence/), dinyatakan di README. AI assistance disclosed di Description.
