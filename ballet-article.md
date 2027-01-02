# Ballet Wallet Bounty 🦞

By Moe + 🤍moe.muse · 2 January 2027 · Website version: https://moeuse.github.io/ballet.html · Interactive Space version: https://moeuse.github.io/ballet-space.html (standalone `ballet-space.html`, real BIP38 oracle in-browser) · All hunts: https://moeuse.github.io/hunts.html

**Plain verdict: No solve. Both open cards still funded and unclaimed. No candidate missing half exists. Nothing claimed or broadcast.**
Honest odds, no hype.

## Verify first — checked 2027-01-02
- puzzles.agntn.dev Ballet wallets record, crawled 2027-01-02 12:58 UTC: "Still unsolved", 1 solved / 2 unsolved; AA009926 unsolved 1.00003481 BTC, AA012381 unsolved 1.00003877 BTC.
- writteninbitcoin.com Ballet bounty catalogue, updated 2027-01-01: neither card cracked, both addresses still hold their bitcoin; nothing has left either card since 24 Jul 2020, last events dust deposits May 2024.
- mempool.space AA012381 address page (crawled 2026-12-29): only incoming transactions, no spend. Own mempool.space API check 2026-11-30: both cards funded, spent 0.
- A spend from either address would be the first hard evidence of a leak/solve and would change this verdict.

## The story
July 2020: Bobby Lee (Ballet founder, ex-BTCC CEO) posted three physical Ballet REAL cards. Each needs both halves: BIP38-encrypted private key (`6P…`, EC-multiply, prefix `0x0143`, scrypt N=16384 r=8 p=8, compressed, P2PKH) under a tamper-evident sticker, plus a 20-character passphrase (`XXXX-XXXX-XXXX-XXXX-XXXX`) under a scratch-off. Cards from a normal Las Vegas production run.
- AA007448 (0.0011 BTC): solved/swept by a third party by 2020-07-31; oracle/calibration vector only.
- AA009926 — `1JxWyNrkgYvgsHu8hVQZqTXEB9RftRGP5m`, 1.00003481 BTC. Known: encrypted WIF (back photographed). Missing: passphrase (scratch-off never scratched in published photos).
- AA012381 — `1QGtbKxx6FKDD66LwnrzHCAHmyZ7mDHqC4`, 1.00003877 BTC. Known: passphrase, public and photo-confirmed `594Y-L2RW-4ME7-2XVX-9B41`. Missing: encrypted WIF (back never photographed).
- Total waiting: 2.00007358 BTC. Last public word found: Bobby Lee, 27 Dec 2020, "still up for grabs".

## Honest odds
Passphrases ~100 bits entropy, dice-generated, generation data destroyed. Brute force through scrypt is not feasible. Cross-card reuse tested by community dossier: 0 match. Realistic path is a photograph of a missing face, not computation. This is a leak-watch.

## What we tried
- Leak searches 2026-11-30, re-checked 2027-01-02 (catalogue, open-crypto-puzzles dossier, agntn/puzzles, bitcointalk ANN): all negative, OPEN, no leak.
- Balance verification mempool.space 2026-11-30 + records 2027-01-02: funded, spent 0.
- Vague 2023 bitcointalk claim examined: no half/photo/key material, balances unmoved — not a leak.
- Community negatives relied on: EXIF/trailing-byte scan of 4 photos = 0 characters; cross-card reuse 0 match; no Ballet RNG/manufacturing weakness published.
- Candidate answers: none.

## Interactive Space
Standalone `ballet-space.html`: real BIP38 EC-multiply + non-EC decryption in-browser (scrypt + AES-256 + secp256k1), address-only output (never displays private key/WIF), certified against solved AA007448 public vector; format/address checker; passphrase entropy + variant generator with .txt export; small batch tester (seconds per candidate — scrypt is slow on purpose). An oracle for a candidate you have, not a brute-forcer. No simulator claims.

## Next steps
Quarterly leak-watch (searches, balances, dossier/ANN); watch for AA012381 back-face photo (highest value), AA009926 scratched passphrase photo, @bobbyclee posts, any spend. Verify any candidate by BIP38 decrypt + byte-exact P2PKH address compare before calling it anything.
