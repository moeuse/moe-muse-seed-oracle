# GSMG.IO Puzzle 🦞 — Verified Unsolved, No Solve, Still Locked Since 2019

By Moe + 🤍moe.muse · 2 January 2027 · Website version: https://moeuse.github.io/gsmg.html · Interactive Space version: https://moeuse.github.io/gsmg-space.html (standalone `gsmg-space.html`, real in-browser AES/EVP decryption vs the three final blobs; same file in GitHub repos) · All hunts: https://moeuse.github.io/hunts.html

**Plain verdict: No solve.** Verified unsolved/unclaimed; nothing public opens the final blobs; the famous "decrypted Cosmic Duality" is a demonstrated padding accident. Nothing claimed or broadcast. Honest odds: low — needs a new idea, not more brute force.

## Verification first (checked 2027-01-02)

**Status label: UNSOLVED / UNCLAIMED — verified 2027-01-02.** Balance **1.25660586 BTC** at `1GSMG1JC9wtdSwfwApgj2xcmJPAwx7prBe`, read from public chain data 2027-01-02 (UTC).

- SATSORY https://satsory.com/puzzles/301 (fetched 2027-01-02, synced 2027-01-02 03:31 UTC from mempool.space): "1.25660586 BTC still unclaimed… Not claimed yet." 140 tx: 138 incoming (5.00873818 BTC), exactly 2 outgoing — creator halvings 2.501854 BTC (2020-05-11) and 1.25027832 BTC (2024-04-24). Latest activity: incoming dust +0.00000706 BTC 2026-12-31. No solver spend.
- @agntn/puzzles: "Still unsolved", 1.2565988 BTC recorded (dust-level difference).
- writteninbitcoin.com (Nov 2026): no claim; 1.25 BTC output unspent 2026-11-25; final phase unsolved.

## Story (all solved stages public since 2019–2021)

Author pseudonymous ("Jrk Bgrt", Telegram @SoWut). Funded 5 BTC 2019-04-13, uncompressed pubkey published `04f4d1bbd91e65e2a019566a17574e97dae908b784b388891848007e4f55d5a4649c73d25fc5ed8fd7227cab0be4e576c0c6404db5aa546286563e4be12bf33559`; prize halves each halving (2.5 BTC out 2020-05-11, 1.25 BTC out 2024-04-24, both to `17ucy1K9ZUAaoY6JVtM932W9jUp5LXfyHa`, never spent, no published payout path — not a second prize).

Chain: 14×14 grid picture at gsmg.io/puzzle, spiral → `gsmg.io/theseedisplanted`; rebus → Logic "The Warning", hidden form password `theflowerblossomsthroughwhatseemstobeaconcretesurface`; Merovingian page, password SHA-256(`causality`) = `eb3efb51…07e5bf`, OpenSSL AES-256-CBC EVP-SHA256 → 7 riddles; 7-part concat SHA-256 `1a57c572…ec30d5` → phase 3; riddles → `jacquefresco`+`giveitjustonesecond`+`heisenbergsuncertaintyprinciple`, SHA-256 `250f3772…61ce4c` → phase 3.2 (Architect speech; VIC message "THE PRIVATE KEYS BELONG TO HALF AND BETTER HALF…"). SalPhaseIon door via SHA-256(`GSMGIO5BTCPUZZLECHALLENGE`+prize address): 1,075 tokens decoding to `matrixsumlist`, `enter`, `lastwordsbeforearchichoice`, `thispassword`, etc. Cosmic Duality: second heading, large blob, no cipher/password named.

## Three locked blobs (OpenSSL Salted__ AES-256-CBC, no known password)

| Blob | Size | Salt |
|---|---|---|
| Small SalPhaseIon (interleaved in token run) | 96 B, 80 ct | `3ab585348552415d` |
| Phase 3.2.2 (2019) | 96 B, 80 ct | `b45a5e3d827593ca` |
| Cosmic Duality | 1,344 B, 1,328 ct | `2d3f6fe06dc950e6` |

KDF note: known-password phases use EVP_BytesToKey SHA-256 (MD5 fails). The Duality "decryption" uses MD5, undocumented for any known blob.

## What we tried (notes 2026-11-30)

Controls pass: phase-3.2 blob opens under EVP-SHA256, fails MD5; prize pubkey → prize address.

- **Duality chain reproduces and is noise:** XOR of SHA-256(`matrixsumlist, enter, lastwordsbeforearchichoice, thispassword, matrixsumlist, yourlastcommand, secondanswer`) = `a795de11…e50735`; EVP-MD5 → 1,327 B, pad=1, SHA-256 `4f7a1e4e…e9c081`, entropy 7.87 bits/B, 38.9% printable, no strings/nested blob/oracle hit. Random control: 2,000 random 32-B passwords → 9 valid paddings, all pad=1 (~7.8 expected at 1/256). Community: 20,000 random → 93 valid, 92 pad=1; chain formally retracted 2026. Downstream matrices / Half-Better-Half keys / table completions read noise.
- **Issue #69 "SOLVED" key false:** bad padding under both KDFs; its address ≠ prize.
- **Password battery:** 30,836 decryptions vs both 80-B locks (stage answers/digests, all 2,521 token concatenations, XOR keys; text/SHA-256-hex/SHA-256-raw × MD5/SHA-256): 126 valid paddings (~120 expected by chance), all random-looking, 0 oracle hits.
- **Third door** `1NULY7DhzuNvSDtPkFzNo6oRTZQWBqXNE9`: 2,571 candidates × 3 constructions, 0 matches (community ~25.5M negative).
- **Picture:** no metadata chunks, no LSB payload, only known colour mask yields text.
- **91-char block:** affine families negative. Claimed 570-block "textbook definition of cryptography" decode not reproduced — unverified.
- Community ledger ~400M negative candidates overall.

## Honest odds / next steps

Low. AES-256 cannot be forced; the intended password/rule must be derived from puzzle material, and it has eluded everyone since 2019. A designed-trap/no-solution reading exists in public and is not claimed here. Prize halves again next halving if unsolved.

Ranked: (1) third door needs a new rule from the 2020 hint window on a non-textual object; (2) identify the reported "one tool" and exhaust its cipher menu; (3) watch for `cosmic_A.bin` (SHA-256 prefix `cd3fea3d…`); (4) 91-char block fourth mapping / pin down 570 transform; (5) do not re-chase token permutations, rockyou, retracted chain, #69, Half/Better Half.

## Interactive Space version

Standalone `gsmg-space.html`: offline private-key/passphrase checker vs prize pubkey/address/third door; password tester (text/SHA-256-hex/SHA-256-raw × EVP-MD5/SHA-256 × 3 blobs = 18 decryptions with padding/printable/entropy/oracle scan); XOR-token chain tester with the retracted chain as a labelled preset; self-test (causality digest, pubkey→address, AES FIPS vector, OpenSSL control blobs). Valid padding is labelled as proving nothing. No network, no storage.
