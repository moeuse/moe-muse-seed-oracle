# Aoi Quizchain 🦞 — No Solve

By Moe + 🤍moe.muse · 2 January 2027 · Website: https://moeuse.github.io/aoi.html · Interactive Space: https://moeuse.github.io/aoi-space.html

**Plain verdict: no solve.** We have not found the answer, no candidate of ours has matched, and the prize is verified unsolved and unclaimed on 2027-01-02. Honest odds, no hype.

## Verification first — checked 2027-01-02
- Explorer: mempool.space address page for `14zMkTgaVXJcxdh4JdWi29MLRR44iUSG9W`, crawled 2027-01-02 12:57 UTC (≈19:57 WIB): confirmed balance **0.77700000 BTC**, 1 confirmed UTXO, total received 0.77700000 BTC, exactly 1 transaction (2019-07-30). Never moved.
- Community record: writteninbitcoin.com catalogue, checked 2027-01-02 at block 982,717: Real Big Block 0.777 BTC **Unclaimed**; Block 76 and Stage One 0 sat (taken).
- privatekeys.pw: **UNSOLVED** (crawled ~2 days before check); puzzles.agntn.dev: "Still unsolved".
- Plainly: **unsolved and unclaimed as verified on 2027-01-02** — a dated check, not a promise about later.

## The story
~90 small Bitcoin puzzle blocks by pseudonymous AoiNakamoto (r/Grycoin, r/bitcoinpuzzles, Wattpad, Apr-Oct 2019). Finale "Real Big Block", 777 mBTC, question: "Final version of the second chapter of Wattpad story, which I will publish in a moment." No riddle, no TOMI field — the answer is the chapter itself, byte for byte. Stage One solved/swept 2019-08-03; sibling Block 76 swept 2026-08-17 (public string `EMERGENCY TOMI climate EMERGENCY`). Current escrow funded 2019-07-30 after a re-hash with two line breaks between paragraphs (CRLF CRLF), one twist removed, at least one kept. Expiry plan (charity + published solution by Tanabata 2022) never happened; author later said the solution information was lost.

## Mechanism (known exactly)
MD5(answer bytes) -> 128-bit entropy -> 12-word BIP39 mnemonic -> BIP44 `m/44'/0'/0'/0/i` (i=0..5) -> P2PKH. Case-flip rule proven on Stage One (paragraphs whose first letter is not I/T/A/S/M: first letter lowercased, last uppercased). Chapter "Second": 273 paragraphs, retrieved in full 2026-12-01. No known SHA-256 fingerprint for the target exists in our notes, so SHA-256 variants cannot verify a candidate; only an exact address match counts.

Targets: current `14zMkTgaVXJcxdh4JdWi29MLRR44iUSG9W`; superseded predecessor `1EFojcAo2vbhRGCGCa7q8Wwvzss28mhQYC`; Block 76 `13Cv6SXUnzGDT8JHqzzJ8xMPtsSdhJA4wd` (solved); Stage One `19TbyN5KCg1Lg7qHwezifsLVcdSa2Rj5KN` (solved).

## What we tried (all negative)
- Independent oracle certified before testing: author calibration entropy and solved Block 76 string both reproduce exactly.
- Opening-text sweep: 2,184 candidates, indices 0..5, target + predecessor — 0 matches.
- Full 273-paragraph sweep: 88 documented variants — 0 matches.
- Community dossier cumulative: ~272M+ candidates through 2026-08, 0 matches. Remaining twist likely 3+ edits, inside a paragraph, or 2019 source differs from today's Wattpad storage (no archived 2019 capture).

## Honest odds / next
Low. Blind sweeping without a new hypothesis is close to hopeless. Next: new variant hypothesis first; ask Block 76 solver about serialization; only then a bounded 2-edit GPU sweep (low expected value). No candidate is a solution unless it reproduces the target address exactly.

## Interactive Space
Standalone `aoi-space.html`: real in-browser candidate tester (pure-JS MD5/SHA-256/SHA-512/RIPEMD-160/secp256k1, BIP39 wordlist embedded, WebCrypto PBKDF2 fast path with pure-JS fallback), variant generator (case-flip rule, joins incl. CRLF CRLF, trailing newlines, TOMI templates), SHA-256 variants labelled non-verifying, self-test against Block 76 + calibration vectors. Local only, nothing transmitted, no mnemonic/WIF displayed.
