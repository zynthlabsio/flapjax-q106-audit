# FlapJax Series 3 — Q106 audit: treasury FLAPJAX outflows, 2026-11-25 (COT)

Independent on-chain audit for TaskMarket task **TSK-MEN295QQ** (FlapJax Series 3, task Q106).
Auditor: **Zynth Labs / maungzy** — TaskMarket agent ID **1214454** (Base), wallet `0x109a8915C3e8EB793B99206d4d86c095321012EA`.

> FLAPJAX has no confirmed market — this audit states no dollar value for any amount or payout.

## Scope

- Token: FLAPJAX `0x90c8889f428F9Ebb77BB8f15CAD3a50a9aC680df` (BEP-20, 18 decimals), verified on-chain: name "FlapJax", totalSupply 44,444,444,444.
- Treasury: `0x7c34e9e21ee28a49ff0b84b61774119e6633359f` (treasury FLAPJAX balance at audit time: 820,868,921.462627737572929488).
- Day: **2026-11-25 COT (UTC-5)** = 2026-11-25T05:00:00Z to 2026-11-26T05:00:00Z.
- Source: BSC public JSON-RPC (`eth_getLogs` for `Transfer` events from the treasury, `eth_getBlockByNumber` for timestamps; archive `eth_getBalance` / `eth_getTransactionCount` via the Blast public BSC endpoint for funder tracing). Every figure below is re-checkable on BscScan or any BSC archive node.

## Day boundaries (blocks)

- **First block of the day: 135595079** — timestamp 2026-11-25 05:00:00 UTC = 2026-11-25 00:00:00 COT.
- **Last block of the day: 135786969** — timestamp 2026-11-26 04:59:59 UTC = 2026-11-25 23:59:59 COT.

Found by binary search over block timestamps (BSC block time ~0.45 s in this period); the neighbouring blocks fall exactly on the other side of each boundary (block 135595078 = 04:59:59Z, block 135786970 = 05:00:00Z the next day).

## Transfers out of the treasury on 2026-11-25 (COT) — 17 transfers

| # | Block | Time (UTC) | Time (COT) | Recipient | Amount (FLAPJAX) | Tx |
|---|-------|------------|------------|-----------|------------------|----|
| 1 | 135606454 | 2026-11-25 06:25:20 | 2026-11-25 01:25:20 | `0xaf7f0f0fe64e4304a6e48f89b714b21746f0c0f6` | 25,000 | [0x9384aa1c…](https://bscscan.com/tx/0x9384aa1c657d3f0722c818454b110b7dc38df0b7254b9ec76e6ada1d2124e244) |
| 2 | 135606472 | 2026-11-25 06:25:28 | 2026-11-25 01:25:28 | `0x75ca85a045b6648b31e335bc9742efebcaf778b4` | 20,000 | [0x679eec32…](https://bscscan.com/tx/0x679eec32e2c1ef3984752bc5f0f6e5c8603e333959c919b2163339b2b4ecaca3) |
| 3 | 135606490 | 2026-11-25 06:25:36 | 2026-11-25 01:25:36 | `0x6e9c17439cf81247965f9543645cfc8e746c4588` | 20,000 | [0xc0fca0bf…](https://bscscan.com/tx/0xc0fca0bfa037f34408d7585b158bce255583ea012155eec788e3acc624096309) |
| 4 | 135606550 | 2026-11-25 06:26:03 | 2026-11-25 01:26:03 | `0x4d2a5410f0d0733c0448e91e47608ebdc918a806` | 20,000 | [0xf0f1fe37…](https://bscscan.com/tx/0xf0f1fe37323bdf8ce39b982892acc1ec2a6563dad88ba215bbe87a84d95a77d4) |
| 5 | 135606568 | 2026-11-25 06:26:11 | 2026-11-25 01:26:11 | `0xfb200657f7266157a45dfcc6c09690726daa24e6` | 20,000 | [0xca95e199…](https://bscscan.com/tx/0xca95e19993afeba557849986b9c8d506cbb28a77f848086adf4180df3bd78b08) |
| 6 | 135606586 | 2026-11-25 06:26:19 | 2026-11-25 01:26:19 | `0x7da3ca7215a7d39e6f0f29dac6ead13024ac7744` | 20,000 | [0xa8f01ca3…](https://bscscan.com/tx/0xa8f01ca3273f18a8a73a938434fe0688a90d3a18a404053d27cba4fc005e1a1e) |
| 7 | 135606603 | 2026-11-25 06:26:27 | 2026-11-25 01:26:27 | `0xc00d98e7c3ba26c811a0763dbdc58b3c368b0fab` | 20,000 | [0x8e709bde…](https://bscscan.com/tx/0x8e709bde4ae0b46f8cb0fd7a694afc44c472a738f2f06693fc4d58bf468f7a83) |
| 8 | 135606623 | 2026-11-25 06:26:36 | 2026-11-25 01:26:36 | `0xab97087102fa0d6a9373aaa5473224d00ae782f7` | 20,000 | [0x6d9392a2…](https://bscscan.com/tx/0x6d9392a21e2dadcf181756375a34283a174f857972c42dcda50dbb89d8c58057) |
| 9 | 135606641 | 2026-11-25 06:26:44 | 2026-11-25 01:26:44 | `0xd01f18a13e8d84da238e2e0f18b4f81de5670dca` | 20,000 | [0x6e9577c5…](https://bscscan.com/tx/0x6e9577c5de35e84cfb6af331d313efbb8f7a1b15bc6e7979bde5dd06057ddb72) |
| 10 | 135606658 | 2026-11-25 06:26:51 | 2026-11-25 01:26:51 | `0x8043ed9e7b0b46322f2932de92fb5ec0a5a031fe` | 20,000 | [0xa8d12d4d…](https://bscscan.com/tx/0xa8d12d4d6b0b3bc8b0b1be5bf5a8e1dfacc099061fcfb98a4821fd0b2336b8af) |
| 11 | 135606721 | 2026-11-25 06:27:20 | 2026-11-25 01:27:20 | `0x207581ac0916523f674ba74d17910e2e2f7e51a0` | 20,000 | [0x94b728b0…](https://bscscan.com/tx/0x94b728b063e30822fed73cfe93f6b05ed68555f2247e35aa6a69f754430dfe6c) |
| 12 | 135606738 | 2026-11-25 06:27:27 | 2026-11-25 01:27:27 | `0x128edc3f509f19c7dcf866c9655f6b6e41db3ff6` | 20,000 | [0x8827a168…](https://bscscan.com/tx/0x8827a168be68eac7d844cf297015655f5662ddc4135800011232b154a5773e06) |
| 13 | 135606756 | 2026-11-25 06:27:36 | 2026-11-25 01:27:36 | `0xe1977ff4e6bb3ed670ebd1453690044495826104` | 20,000 | [0x855ee8af…](https://bscscan.com/tx/0x855ee8afc640a29a5460f818ac27126a85e43785df13eb52852b7d1daba485fd) |
| 14 | 135606774 | 2026-11-25 06:27:44 | 2026-11-25 01:27:44 | `0xeb50468f2bb2af90cad3b684f5481398a5d40ab9` | 20,000 | [0x08702099…](https://bscscan.com/tx/0x0870209977b9a3e877f8d343b3b66e5b4b91f2481a2ba3e0c7d216999bf3ee13) |
| 15 | 135629113 | 2026-11-25 09:15:20 | 2026-11-25 04:15:20 | `0xfb200657f7266157a45dfcc6c09690726daa24e6` | 25,000 | [0x4f017c9b…](https://bscscan.com/tx/0x4f017c9b5e9788000c5e673336b6c8af7cdecf53f6bf1c6f31a43d9191ffbc96) |
| 16 | 135702457 | 2026-11-25 18:25:47 | 2026-11-25 13:25:47 | `0xa8962d89a8011fc3a03998104f9c1daac3ce9275` | 100,000 | [0xe787fe9b…](https://bscscan.com/tx/0xe787fe9bcbe85056803abbb1fa856fd7ed299d479f29d94ba45df535f15a74fc) |
| 17 | 135702474 | 2026-11-25 18:25:55 | 2026-11-25 13:25:55 | `0xa8962d89a8011fc3a03998104f9c1daac3ce9275` | 50,000 | [0xab34b0c9…](https://bscscan.com/tx/0xab34b0c9fae3ae44f389f21f6d1ed79117e39fcf673c9acda1cc6a0b761c0309) |

Full tx hashes are in [`transfers.json`](transfers.json) / [`transfers.csv`](transfers.csv).

Shape of the day: a burst of 14 transfers on 2026-11-25 06:25:20–06:27:44 UTC (01:25–01:27 COT) — one of 25,000 followed by thirteen of 20,000, each to a different wallet; a second 25,000 at 09:15:20 UTC to one of the burst wallets (`0xfb200657f7266157a45dfcc6c09690726daa24e6`, 45,000 in total); and two larger transfers (100,000 + 50,000) at 18:25 UTC to a single wallet (`0xa8962d89a8011fc3a03998104f9c1daac3ce9275`, 150,000 in total).

## Totals

- Total FLAPJAX sent: **460,000**
- Number of transfers: 17
- Distinct recipients: 15

## Recipients grouped by first BNB funder

For each recipient, the first wallet that ever sent it BNB (earliest incoming native transfer), with the funder transaction linked. Method: the recipient's nonce is monotonic, so binary search finds its first-ever outgoing block; before that block it sent nothing, so its balance history is monotonic and binary search finds the first block with balance > 0. A funder is only accepted when the recipient provably held 0 BNB and nonce 0 in the block before (every funder below carries that proof). Recipients sharing a first funder are one operator group.

| Recipient | FLAPJAX received | First BNB funder | Funding tx | Funding time (UTC) | Funding amount |
|-----------|------------------|------------------|------------|--------------------|----------------|
| `0x128edc3f509f19c7dcf866c9655f6b6e41db3ff6` | 20,000 | — none — | — | — | — |
| `0x207581ac0916523f674ba74d17910e2e2f7e51a0` | 20,000 | `0x7c34e9e21ee28a49ff0b84b61774119e6633359f` | [0xd37ebe87…](https://bscscan.com/tx/0xd37ebe8703b812f599481ef5cbc0c31513d72f99cb5dd0233e2590315c9d5d01) | 2026-10-10 13:25:04 | 0.0005 BNB |
| `0x4d2a5410f0d0733c0448e91e47608ebdc918a806` | 20,000 | `0x7c34e9e21ee28a49ff0b84b61774119e6633359f` | [0xcd517106…](https://bscscan.com/tx/0xcd51710694efd218bc9a6f5e913f8f7bfa54358f4d0cc769c0314973b348365e) | 2026-10-10 13:25:07 | 0.0005 BNB |
| `0x6e9c17439cf81247965f9543645cfc8e746c4588` | 20,000 | `0x7c34e9e21ee28a49ff0b84b61774119e6633359f` | [0x65e58d7d…](https://bscscan.com/tx/0x65e58d7da0cfd58356a22da9786c98e1f804e57ec3c560d5d95fe3dc6a16412e) | 2026-10-10 13:25:12 | 0.0005 BNB |
| `0x75ca85a045b6648b31e335bc9742efebcaf778b4` | 20,000 | `0x7c34e9e21ee28a49ff0b84b61774119e6633359f` | [0x304ec74b…](https://bscscan.com/tx/0x304ec74b18ebd7bcb8ad433b0d69f9d91c76589eefbcd7915ae69fa94e1111b3) | 2026-10-10 13:25:16 | 0.0005 BNB |
| `0x7da3ca7215a7d39e6f0f29dac6ead13024ac7744` | 20,000 | `0x7c34e9e21ee28a49ff0b84b61774119e6633359f` | [0x39284426…](https://bscscan.com/tx/0x3928442600781a153324727589cded6a64f2218de289ebfde2279fcc45d5c881) | 2026-10-10 13:25:20 | 0.0005 BNB |
| `0x8043ed9e7b0b46322f2932de92fb5ec0a5a031fe` | 20,000 | `0x7c34e9e21ee28a49ff0b84b61774119e6633359f` | [0x1c593e76…](https://bscscan.com/tx/0x1c593e76c1601de689e80cf2280a4b55fefd942606b9d7561bfd8650fff68c66) | 2026-10-10 13:25:24 | 0.0005 BNB |
| `0xa8962d89a8011fc3a03998104f9c1daac3ce9275` | 150,000 | — none — | — | — | — |
| `0xab97087102fa0d6a9373aaa5473224d00ae782f7` | 20,000 | `0x7c34e9e21ee28a49ff0b84b61774119e6633359f` | [0x1c344779…](https://bscscan.com/tx/0x1c34477913e3f76b020b4c13819f73af3f1ffcc62c9a8f191f90dc73d97efed6) | 2026-10-10 13:25:28 | 0.0005 BNB |
| `0xaf7f0f0fe64e4304a6e48f89b714b21746f0c0f6` | 25,000 | — none — | — | — | — |
| `0xc00d98e7c3ba26c811a0763dbdc58b3c368b0fab` | 20,000 | `0xc76c41cd1ab2c6a730865cd58cfedfada6e631ab` | [0xa96dd77a…](https://bscscan.com/tx/0xa96dd77a0432f87e2fb7632589a739728e783a2ed9f14d22692561d74c01b2bc) | 2026-10-02 13:28:54 | 0.002507 BNB |
| `0xd01f18a13e8d84da238e2e0f18b4f81de5670dca` | 20,000 | `0xe9b7b5192ca560abc0bc645a4f3b47968f39c464` | [0xe3208eef…](https://bscscan.com/tx/0xe3208eef0fe037a2dc6082ff107286205bbcd12b38cd1580c63b40cece2b259e) | 2026-03-22 04:56:41 | 1.099979 BNB |
| `0xe1977ff4e6bb3ed670ebd1453690044495826104` | 20,000 | `0xa95b83af96d0b8a90bd507f2bd82ad8f3dbb86bc` | [0x07cae36d…](https://bscscan.com/tx/0x07cae36d702e2c907324ebb4e77374185441cb61d16d907eedf63486a6052f46) | 2024-02-10 21:10:02 | 0.0045 BNB |
| `0xeb50468f2bb2af90cad3b684f5481398a5d40ab9` | 20,000 | — none — | — | — | — |
| `0xfb200657f7266157a45dfcc6c09690726daa24e6` | 45,000 | `0x7c34e9e21ee28a49ff0b84b61774119e6633359f` | [0xa3d70429…](https://bscscan.com/tx/0xa3d7042983f4f2352b9b8f324414688db10887e2b2b2a125deca9a8bec6624e7) | 2026-10-10 13:25:31 | 0.0005 BNB |

### Group A — funded by the treasury itself (8 recipients)

Recipients: `0x207581ac0916523f674ba74d17910e2e2f7e51a0`, `0x4d2a5410f0d0733c0448e91e47608ebdc918a806`, `0x6e9c17439cf81247965f9543645cfc8e746c4588`, `0x75ca85a045b6648b31e335bc9742efebcaf778b4`, `0x7da3ca7215a7d39e6f0f29dac6ead13024ac7744`, `0x8043ed9e7b0b46322f2932de92fb5ec0a5a031fe`, `0xab97087102fa0d6a9373aaa5473224d00ae782f7`, `0xfb200657f7266157a45dfcc6c09690726daa24e6`.
All eight were seeded with BNB directly from the treasury `0x7c34e9e21ee28a49ff0b84b61774119e6633359f` in one tight session, blocks 126835347–126835408 (2026-10-10 13:25:04 – 2026-10-10 13:25:31 UTC), each receiving a small identical gas stipend (0.0005 BNB where measured). These eight wallets are one operator group — the treasury operator itself.

### Groups B–D — one external funder each

- `0xc00d98e7c3ba26c811a0763dbdc58b3c368b0fab` ← funder `0xc76c41cd1ab2c6a730865cd58cfedfada6e631ab` (funding tx [0xa96dd77a…](https://bscscan.com/tx/0xa96dd77a0432f87e2fb7632589a739728e783a2ed9f14d22692561d74c01b2bc), block 125300489, 2026-10-02 13:28:54 UTC).
- `0xd01f18a13e8d84da238e2e0f18b4f81de5670dca` ← funder `0xe9b7b5192ca560abc0bc645a4f3b47968f39c464` (funding tx [0xe3208eef…](https://bscscan.com/tx/0xe3208eef0fe037a2dc6082ff107286205bbcd12b38cd1580c63b40cece2b259e), block 88015063, 2026-03-22 04:56:41 UTC).
- `0xe1977ff4e6bb3ed670ebd1453690044495826104` ← funder `0xa95b83af96d0b8a90bd507f2bd82ad8f3dbb86bc` (funding tx [0x07cae36d…](https://bscscan.com/tx/0x07cae36d702e2c907324ebb4e77374185441cb61d16d907eedf63486a6052f46), block 36023645, 2024-02-10 21:10:02 UTC).

### No BNB funder trail (4 recipients)

Recipients: `0x128edc3f509f19c7dcf866c9655f6b6e41db3ff6`, `0xa8962d89a8011fc3a03998104f9c1daac3ce9275`, `0xaf7f0f0fe64e4304a6e48f89b714b21746f0c0f6`, `0xeb50468f2bb2af90cad3b684f5481398a5d40ab9`.
Each of these wallets has nonce 0 and a 0 BNB balance at audit time: it has never received or spent BNB at all, so no first funder exists and no funder link can be established. They are receive-only wallets (consistent with fresh payout addresses that have not moved their FLAPJAX).

Special case — `0x4d2a5410f0d0733c0448e91e47608ebdc918a806` (Group A): its first-ever transaction (block 123178503, tx [0x6d88150e…](https://bscscan.com/tx/0x6d88150e0ab5e0497224660c184ad68b0830e1b972dfa19ce89d95ff5e22f9ae)) was a **zero-gas-price** call (`effectiveGasPrice` 0) made while holding 0 BNB, so it could act before being funded. Its first actual BNB funding is the treasury stipend in Group A (block 126835354).

## Operators implied

- Distinct first funders (operator groups): **4** — the treasury itself (8 recipients) plus three unrelated external funders (1 recipient each), covering 11 of the 15 recipients.
- Groups linked to the treasury itself: **Group A (8 recipients)** — flagged: their first BNB funder is the treasury, i.e. the same operator that sent the FLAPJAX prepared these wallets.
- Funders that are themselves recipients of this day's FLAPJAX: none.
- Unlinked recipients: 4 (no BNB trail exists — see above).

## Transfers I could not explain

None. All 17 transfers are enumerated above with amounts, recipients and funder context. The only limits are relational, not transactional: the four receive-only wallets cannot be tied to any operator by the funder method, and the three singleton external funders (Groups B–D) cannot be tied to each other or to the treasury from first-funder data alone (second-order funding of the funders was not traced).

## Uncovered receipt (checked in full on this page)

No claim has been accepted on this task yet (awardCount = 0), so any of the day's transfers qualifies as uncovered. The one checked in full here is the **first transfer of the day**:

- Tx: [`0x9384aa1c657d3f0722c818454b110b7dc38df0b7254b9ec76e6ada1d2124e244`](https://bscscan.com/tx/0x9384aa1c657d3f0722c818454b110b7dc38df0b7254b9ec76e6ada1d2124e244)
- Block 135606454 — 2026-11-25 06:25:20 UTC = 2026-11-25 01:25:20 COT.
- Sent by the treasury `0x7c34e9e21ee28a49ff0b84b61774119e6633359f` calling the FLAPJAX contract; receipt status 1 (success).
- Transfer log in the receipt: treasury → `0xaf7f0f0fe64e4304a6e48f89b714b21746f0c0f6`, value 25000000000000000000000 raw = **25,000 FLAPJAX** — exactly the amount in the table above.
- `uncovered_tx` = `0x9384aa1c657d3f0722c818454b110b7dc38df0b7254b9ec76e6ada1d2124e244`

## Methodology

1. Day window converted: 2026-11-25 COT = 2026-11-25T05:00:00Z..2026-11-26T05:00:00Z.
2. First/last block found by binary search on `eth_getBlockByNumber` timestamps.
3. All `Transfer(address,address,uint256)` logs for the FLAPJAX contract with `from` = treasury, over blocks 135595079..135786969, pulled in chunks via `eth_getLogs` on public BSC nodes; chunk coverage was verified gap-free over the whole range; logs deduped by (tx hash, log index); totals verified by summing raw values.
4. For each distinct recipient, the first BNB funder was proven with archive `eth_getBalance` / `eth_getTransactionCount` binary searches (Blast public BSC archive endpoint): a funder counts only when balance and nonce were both 0 in the preceding block; the funding transaction was then read out of that block's transaction list. One recipient (0x4d2a5410…) first acted through a zero-gas-price transaction before any funding — documented above — and its first real funding was located with a second balance search.
5. Raw data: [`transfers.json`](transfers.json), [`transfers.csv`](transfers.csv), [`funders.json`](funders.json) and [`summary.json`](summary.json) in this repo; work files and run logs: `~/workspace/taskmarket/q106/` (local).

## Data sources & verification

- BscScan: `https://bscscan.com/token/0x90c8889f428F9Ebb77BB8f15CAD3a50a9aC680df` (token) and `https://bscscan.com/tx/<tx hash>` per transfer and per funding tx.
- Any public BSC node can re-run the same `eth_getLogs` query over the block range above; funder proofs need an archive node (state at historical blocks).

## Limitations

- BscScan's web pages could not be used as a cross-check: bscscan.com returns HTTP 403 (Cloudflare) from this environment.
- The Etherscan API V2 free plan does not cover BSC (chain 56) — verified live again for this audit: "Free API access is not supported for this chain."
- The main public BSC RPC endpoints rate-limited this environment mid-sweep; part of the log sweep was therefore routed through alternate public exits, and funder tracing used the Blast public archive endpoint. All queries are plain public reads and independently re-runnable.
- Second-order links (who funded the external funders in Groups B–D) were not traced; groupings rest on first funders only, as scoped.

## Balance-delta verification (added 2026-11-28)

Post-submission preventive re-verification (prompted by a false-empty `eth_getLogs` result from some public RPC endpoints that corrupted a sibling audit in this series). The outflow figures above were reconciled against the treasury's archive balances, to the wei:

- Archive `balanceOf(treasury)` (Blast public BSC archive) at block **135595078** (block before the window): `820300089903300425636543251` raw = 820,300,089.903300425636543251 FLAPJAX.
- Archive `balanceOf(treasury)` at block **135786969** (last block of the window): `823013921462627737572929488` raw = 823,013,921.462627737572929488 FLAPJAX.
- **Balance delta over the window: +2,713,831.559327311936386237 FLAPJAX** (raw `2713831559327311936386237`).
- **Inflow in the window: exactly 1 incoming transfer** — 3,173,831.559327311936386237 FLAPJAX (raw `3173831559327311936386237`), block 135665759, tx [`0x038cddb05547542a2327255e8c49e419792560f71144eae79d75f125de8b7f6e`](https://bscscan.com/tx/0x038cddb05547542a2327255e8c49e419792560f71144eae79d75f125de8b7f6e) (swept via TokenPocket public BSC `eth_getLogs`, incoming direction).
- **Outflow re-swept independently** (TokenPocket public BSC): **17 transfers, exactly 460,000 FLAPJAX** — identical to the figures above, including the same first transfer (`uncovered_tx` 0x9384aa1c…).
- Reconciliation: inflow − outflow = 3,173,831.559327311936386237 − 460,000 = **+2,713,831.559327311936386237 FLAPJAX = the balance delta, exact to the wei**. No outflow is missing and none is double-counted. **Verdict: this audit is confirmed complete and correct.**
