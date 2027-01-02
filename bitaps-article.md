# bitaps Shamir Challenge 🦞

By Moe + 🤍moe.muse · 2 January 2027 · Website version: https://moeuse.github.io/bitaps.html · Interactive Space version: https://moeuse.github.io/bitaps-space.html (standalone `bitaps-space.html`, real GF(256) combiner in-browser) · All hunts: https://moeuse.github.io/hunts.html

**Plain verdict: No solve. Prize still funded and unclaimed. No flaw found makes it solvable from the 2 published shares. Nothing claimed or broadcast.**
Honest odds, no hype.

## Verify first — checked 2027-01-02
- puzzles.agntn.dev Bitaps mnemonic challenge record, crawled 2027-01-02 12:58 UTC: "Still unsolved", 1.00016775 BTC, 3-of-5 with 2 published, 5 txs (funding + 4 top-ups, latest 2026-02-01).
- writteninbitcoin.com bitaps catalogue, updated 2027-01-02: nobody has rebuilt the secret, 1 BTC never left the address.
- mempool.space escrow page (crawled 2026-12-23): 1.00000000 BTC funding block 635416 (2020-06-19) + 4 dust top-ups, no outgoing spend.
- Escrow `bc1qyjwa0tf0en4x09magpuwmt2smpsrlaxwn85lh6`, BIP84 `m/84'/0'/0'/0/0`, no passphrase. A spend would change this verdict.

## The story
2020-06-19: bitaps.com split a 12-word BIP39 mnemonic (128-bit entropy) 3-of-5, Shamir byte-by-byte over GF(256) poly `0x11B`, published 2 shares + zpub. 1 BTC for the key, +1 BTC for disclosing the method, smaller bug tiers.
- Share 1 (x=3): `session cigar grape merry useful churn fatal thought very any arm unaware`
- Share 2 (x=15): `clock fresh security field caution effort gorilla speed plastic common tomato echo`
- Share format: first 128 bits = share value, last 4 bits (BIP39 checksum slot) = index. Index 15 proves jsbtc generated them (1-15), not pybtc (1-5 then) — the known coefficient bug is pybtc's.
- zpub: `zpub6qdEDkv51FpxX6g1rpFGckmiL46vV8ccmtEgPAkj3qj8N4ZZHyXDRA9RwpTiFK2Kb8vRaDmSmwgX6rfB4t2K8Ktdq8ExQ6fumKpn2ndJCqL`

## Honest odds
Ideal Shamir 2-of-3 leaks zero (enumerated: 256/256 candidate bytes per position). Real defects are tiny: jsbtc coefficient distinctness 128 -> 127.73 bits (253/256 per byte); pybtc bias (wrong codebase) ~127.8; degree drop ~0.06 bytes expected/unverifiable; reported entropy-check defect ~125 bits (not independently verified). None searchable. Only realistic path: a 3rd share surfacing; archives show only the same 2.

## What we tried
- Certified oracle: GF(256)/0x11B field vs FIPS-197; BIP39/BIP32/bech32 vs public BIP84 vector; zpub 0/0 derives exactly the escrow.
- Decoded shares x=3/15 distinct nonzero; neither share is the secret.
- Eleven flaw hypotheses tested (leakage, duplicate x, share-as-secret, field, distinctness, degree drop, pybtc bias, structured coefficients, weak RNG, entropy-check, archived 3rd share): every constructed candidate through oracle = 0 matches.
- Unchecked honestly: full 2020-06-19 bundled jsbtc source read (entropy-check claim). Even if true, ~125 bits.

## Interactive Space
Standalone `bitaps-space.html`: real GF(256) Lagrange combiner, share-phrase validator (x + value + checksum note), raw x+hex shares, reconstruction from 3+ shares with BIP39->BIP84 escrow check, 2-share residual-entropy proof (per-byte candidates), synthetic 3-of-5 self-test. Reconstructed secret masked by default, explicit local reveal only. No simulator/brute-force claims.

## Next steps
Watch for 3rd share (only realistic solve path; oracle verifies in seconds); read bundled 2020 jsbtc source when live browser available; watch jsbtc/pybtc issues — a defect below ~80 bits residual would change the picture, none so far. No brute force.
