# moe-muse-seed-oracle 🦞

_Wallet-generator hypothesis harness by Moe + 🤍moe.muse._

**What this is:** a tool that tests how the Bitcoin puzzle wallet may have been
seeded. The puzzle creator said (BitcoinTalk, 2017-04-27, account
saatoshi_rising) the 160 puzzle keys are "consecutive keys from a deterministic
wallet (masked with leading 000...0001 to set difficulty)". If that is true,
the 83 solved puzzles leak the low bits of the original wallet keys:
3,767 known bits in total. Any guessed seed/scheme can be tested against all
of them at once — a real match would reveal the seed, and with it every
unsolved key. A miss kills the hypothesis in microseconds.

This is **not** a Kangaroo/ECDLP solver. It does not search for one key; it
tests wallet-generation hypotheses (passphrases, brainwallet schemes, BIP32
paths, Electrum-old, timestamps, weak PRNGs) against the leaked low bits.

## Layout

- `AUDIT-AND-PLAN.md` — audit of the original analysis (Qwen) + phased plan.
- `RESULTS-PHASE01.md` — Phase 0/1 results, coverage, running-job notes.
- `CATALOGUE.md` — catalogue of searched space (so ground is never repeated).
- `reproduce_checks.py`, `solved_keys_used.json` — audit reproduction checks.
- `harness/constraints.json` — the evidence: 83 solved puzzles, 3,767 low
  bits, cross-checked against a public source (83/83 agree), every key
  re-derived to its pubkey/address.
- `harness/harness.py` — reference checker (pure Python): secp256k1, BIP32,
  SHA-256-counter templates, Electrum-old. Single-index filter on puzzle
  #70's 69 low bits, then full 83-constraint verification; index offsets
  −1/0/+1. Planted tests pass (planted wallets recovered 83/83, wrong
  seed/offset rejected).
- `harness/scan.c` — fast C scanner (OpenSSL), checkpointed per chunk,
  cross-validated against the Python checker with a planted target.
- `harness/gen_curated.py` — generates the curated puzzle-specific corpus.
- `harness/electrum_curated.py` — Electrum-old subset scan.
- `harness/run_parallel.sh` — split a corpus into 4 chunks, scan, resume
  from checkpoints (reboot-safe; finished chunks skip).
- `harness/run_phase1_long.sh` — the Phase 1 long job (chain + BIP32 +
  Electrum-old), log in `harness/work/phase1_long.log`.
- `harness/corpora/` — wordlists (not in the light zip; public downloads:
  rockyou, english-words, BIP39 pairs, curated).
- `harness/work/` — chunk files, checkpoints, logs, hit files.

## Wordlists (big public corpora — source links)

The light zip excludes these; download into `harness/corpora/` and verify the
SHA-256 before scanning.

| File | Candidates | Size | Source |
|---|---:|---:|---|
| `rockyou.txt` | 14,344,391 | 134 MB | https://github.com/brannondorsey/naive-hashcat/releases/download/data/rockyou.txt (repo: https://github.com/brannondorsey/naive-hashcat) |
| `rockyou_top1m.txt` | 1,000,000 | 8.2 MB | Derived locally: first 1,000,000 lines of `rockyou.txt` above (`head -n 1000000 rockyou.txt`). A SecLists top-1M URL was tried first and 404'd, so the rockyou head was substituted. |
| `words_alpha.txt` | 370,105 | 4.1 MB | https://github.com/dwyl/english-words/raw/refs/heads/master/words_alpha.txt (repo: https://github.com/dwyl/english-words) |
| `bip39_english.txt` | 2,048 | 13 KB | https://raw.githubusercontent.com/bitcoin/bips/master/bip-0039/english.txt (repo: https://github.com/bitcoin/bips/blob/master/bip-0039/english.txt) |
| `bip39_pairs.txt` | 4,194,304 | 52 MB | Derived locally by `harness/gen_curated.py`: all ordered pairs of BIP39 English words, space-joined. |
| `curated.txt` | 72,584 | 1.1 MB | Generated locally by `harness/gen_curated.py`: creator-name/puzzle/bitcoin bases × case/separators/suffixes/years/dates, creator-quote phrases, date strings 2009–2017, BIP39 word combos. No download. |

Download commands:

```bash
cd harness/corpora
curl -L -o rockyou.txt https://github.com/brannondorsey/naive-hashcat/releases/download/data/rockyou.txt
curl -L -o words_alpha.txt https://github.com/dwyl/english-words/raw/refs/heads/master/words_alpha.txt
curl -L -o bip39_english.txt https://raw.githubusercontent.com/bitcoin/bips/master/bip-0039/english.txt
head -n 1000000 rockyou.txt > rockyou_top1m.txt
# bip39_pairs.txt and curated.txt: run python3 ../gen_curated.py
```

SHA-256 of the copies used in Phase 1:

```
6dfa76aa0e02303994fd1062d0ac983f0b69ece5474d85a5bba36362e19c1076  rockyou.txt
c66c6e4aa96de0e9d12130e8fcb1b6c7dbcb57d7f3947f84982cffb32996c18e  rockyou_top1m.txt
3ed0c94610d8bcf7c11bbb49c56aa49c7234d32b66824df91f554169e572da48  words_alpha.txt
2f5eed53a4727b4bf8880d8f3f199efc90e58503646d9ff8eff3a2ed3b24dbda  bip39_english.txt
82784c91dd3efd26515504c699ed23e8b07177d884e120ceeee5c1eb2ff8deb4  bip39_pairs.txt
1a9ecfbbc72e00fceac65cfd3cc52750950fedf0a5661c2213347208367ce937  curated.txt
```

Puzzle-data cross-check sources (small, not wordlists): roadhero
Bitcoin-Puzzle-Info `BTC-Solved-Unsolved.txt` and OnePiece-Bitcoin
`data/puzzles.json` on GitHub; see `AUDIT-AND-PLAN.md` sources.

## Hit definition

A scanner "near-hit" is a candidate matching puzzle #70's low 32 bits
(expected false rate 2^-32 per candidate-scheme-offset). A real hit must
match all 69 low bits of #70, then ≥64 bits across ≥2 puzzles, then the
full 83/83 constraints, then derive an unsolved puzzle's address/pubkey
before any claim is made.

**Private-first FOUND handling:** hit details stay in local
`harness/work/*.hits*` files (0600, fsync before any done marker);
logs/stdout carry counts only. A verified hit is reported to Moe only.
No coin movement or broadcast without Moe; any claim follows the
safe-claim playbook (private submission only).

## Scheme census (honest wired/unwired, 2027-01-01)

- **Implemented + tested + wired/complete/running:** SHA-256 counter ×8
  templates, iterated SHA-256 chain, BIP32 (9 paths × sha256/raw/sha512 seed
  sources), Electrum-old (formula corrected + external-vector verified
  2027-01-01, see `RESULTS-ADOPTION.md`) — Phase 1, 2a and 2b all
  complete, no hits; Phase 2c BIP32 full rockyou running since
  2027-01-01 21:48:46 WIB.
- **Implemented + tested, built-not-run:** Phase 3 Casascius C1/C2, BIP39 + Electrum-2 PBKDF2
  seed sources, Armory chain (+CKD-HMAC512 hypothesis variant), sliding
  offsets 0..128 + MSB mask (`harness/schemes_phase3.py`,
  `harness/phase3_scan.py`, `harness/run_phase3.sh`,
  `harness/test_phase3.py` 16/16 PASS); Phase 4 corpora + unsolved-side
  verification (below); Phase 5 full-2^32, Phase 6 stretch-at-scale,
  Phase 7 census schemes, Phase 8 sliding extended (below).
- **Planned only:** Blockchain.info/GreenAddress/Hive params (unverified),
  Bitcoin-Qt keypool, Q5b Electrum timestamp-seed claim. Rejected/unverified (do not
  import): Blockchain.info params, lowbit LCG labels, mnemonic helpers.

## Phases 9–15 + auto-expansion (built 2027-01-01, queued after Phase 8)

Detail in `RESULTS-PHASE9PLUS-BUILD.md`. Guardian order 9 → 10 → 11 →
12 (`--skip-milksad`) → 13 → 14 → 15 Verdict → 16+ generated one at a time.

- **Phase 9 script-style** (`run_phase9.sh`): 30 modes, keys 161–256 targets.
- **Phase 10 mega corpora** (`run_phase10.sh`): 4,412,226 novel lines.
- **Phase 11 census gaps** (`run_phase11.sh`): Electrum-native mnemonic
  external-vector verified, dice/coin hypotheses.
- **Phase 12 deep stretch** (`run_phase12.sh`): BIP39 passphrase matrix,
  bcrypt/scrypt, Warp bounds, Milk-Sad C deferred.
- **Phase 13 speed/GPU** (`run_phase13.sh`): scan_sliding2 identical ~2.3×,
  OpenCL kernel source (syntax only, no GPU on VM).
- **Phase 14 completeness** (`run_phase14.sh`): wider offsets, BIP32 delta/branch.
- **Phase 15 Verdict** (`run_phase15_verdict.sh`, Moe: "Auto by then"):
  auto completeness audit + FINAL-VERDICT.md + handoff + report with ZIP;
  verified hit supersedes (safe-claim, stop auto-advance).
- **Phase 16+ auto-expansion** (`gen_next_phase.py`, Moe:
  "Go 15,16,17,18,...mmmmmm1000"): 10-rung ladder cycling tier+1, caps
  Phase ≤1000 / ≤720 h per phase, dedupe + planted smoke + catalogue +
  brief report each. 1000 is asymptotic; Moe can stop anytime.

## Phases 5–8 (built 2027-01-01, queued after Phase 4)

Detail in `RESULTS-PHASE567-BUILD.md` (+ per-phase build records).
Guardian order Phase 5 → 6 → 7 (`--skip-milksad`) → 8; each resumable,
checkpoint 5,000, private-first 0600 hits.

- **Phase 5 full 32-bit** (`run_phase5.sh`, tests 31/31): timestamp +
  PRNG full 2^32 minus Phase 2 window, near ranges first (~72 min
  est.), far completeness ~81 h est.
- **Phase 6 stretch at scale** (`run_phase6.sh`, tests 20/20):
  BIP39/Electrum-2 extended paths, phrase combos, Electrum-old C
  stretch; ~22–30 CPU-h est.
- **Phase 7 census-targeted** (`run_phase7.sh`): MultiBit HD bug,
  Copay BIP45, minikey/WarpWallet/brainwallet variants, Milk-Sad
  deferred; hypothesis/unverified labels in build record.
- **Phase 8 sliding extended** (`run_phase8.sh`, `scan_sliding.c`):
  sha8/Casascius offsets 0..128 LSB+MSB, BIP32 sliding curated.

## Phase 4 data expansion (built 2027-01-01, queued after Phase 3)

Detail in `RESULTS-PHASE4-BUILD.md`. Runner `harness/run_phase4.sh`
(SHA-counter novel corpora → BIP32-fast subsets; checkpoint 5,000;
private-first 0600 hits; `ALL PHASE4 SCANS DONE`).

- **Corpora:** 11,705,827 novel lines vs SHA-searched union — curated_v2
  75,906 (`gen_curated_v2.py`), BTC slang 2014–2015, Indonesian KBBI +
  mangled, Malay, SecLists xato/phpbb/myspace/10k, phrase pairs.
  Sources/hashes/overlap in `PHASE4-CORPORA-NOTES.md`; generators
  `harness/gen_phase4_corpora.py`, `harness/gen_curated_v2.py`.
  Corpora excluded from ZIP (public downloads / regenerable).
- **Forensics:** `FORENSICS.md` — 2015 funding was 256 formula outputs
  (not 160), no change ever, round fees, custom-script inference
  (labelled). Cache in `forensics-cache/`.
- **Census:** `CENSUS.md` — era wallets, wired/built/planned, gaps Q1–Q8.
- **Unsolved verification:** `harness/unsolved_targets.json` (77 addrs,
  5 pubkeys, cross-checked), `harness/verify_unsolved.py`,
  `harness/test_verify_unsolved.py` 11/11 PASS. Post-hit only.

## Phase 2 build (ready to run, built 2027-01-01 in parallel with Phase 1)

Detail in `RESULTS-PHASE2-BUILD.md`. Build commands:

```bash
cd harness
gcc -O2 -o scan_ts scan_ts.c -lcrypto
cc -O2 -std=c11 -Wall -Wextra -o scan_prng scan_prng.c
gcc -O3 -march=native -o scan_fast scan_fast.c -lcrypto   # generic -O2 fallback ok
python3 prng_ref.py --test   # Phase 2b planted tests
```

- `harness/scan_ts.c` + `run_phase2a.sh` — timestamp seeds
  2014-01-01..2015-01-15 UTC × 4 encodings × 8 SHA templates × offsets
  −1/0/+1, checkpointed range chunks, `ALL PHASE2A SCANS DONE` marker.
- `harness/scan_prng.c` + `prng_ref.py` + `run_phase2b.sh` — era PRNGs
  (py-mt, mt-genrand, glibc rand, Java Random, PHP mt_rand), planted
  83/83 recovery per mode, `ALL PHASE2B SCANS DONE` marker.
- `harness/scan_fast.c` + `run_phase2c.sh` — BIP32 ~11× faster than
  `scan.c` (own secp256k1 fixed-base comb; validated identical output),
  full-rockyou ready, `ALL PHASE2C SCANS DONE` marker.

Guardian order 2a → 2b → 2c: Phase 1 completed 2027-01-01 20:55:25 WIB
(no hits) and 2a auto-started 20:55:55 WIB; each script is resumable
by re-running.

## Status (2027-01-01)

- Phase 0 complete: dataset, checker, planted tests all pass.
- Phase 1 SHA-256-counter family complete: 18,981,384 candidates
  (≈455M candidate-scheme-offset evaluations), zero hits, zero near-hits.
- **Phase 1 complete 2027-01-01 20:55:25 WIB, no hits** — chain, BIP32
  (curated+english+rockyou_top1m, plus curated sha512 seed) and
  Electrum-old (120 phrases / 240 stretches) all done, zero near-hits.
- **Phase 2a complete 2027-01-01 21:38:21 WIB, no verified hit**:
  timestamp seeds 2014-01-01..2015-01-15 UTC (32,745,600 seeds × 4
  encodings × 8 templates × 3 offsets = 3,143,577,600 evaluations);
  1 low-32 near-hit independently verified as an ordinary false
  positive (expected count 0.73).
- **Phase 2b complete 2027-01-01 21:48:40 WIB, no hits**: era PRNGs
  (py-mt, mt-genrand, glibc-rand-byte/31, java-random/long, php-mt-byte)
  × 32,745,600 seeds (2014-01-01..2015-01-15 UTC) = 229,219,200 seed
  evaluations, all hit files empty. **Phase 2c BIP32 full rockyou
  running since 21:48:46 WIB** (4 checkpointed chunks, est. ~2.2 h).
- **Auto-mode ON** (Moe, 2027-01-01): guardian hook `harness-guardian`
  polls every 60 s, resumes dead scans from checkpoints, verifies/reports
  hits immediately, and auto-advances the phase queue in `AUTO-MODE.md`
  (Phase 2a timestamp/32-bit seeds → 2b era PRNGs → 2c BIP32 full rockyou
  → Phase 3 gaps) without waiting for a go each time. Reports only on hit,
  phase completion, or unrecoverable failure. Kangaroo stays parked.

## Scope guard

Targets only the published puzzle constraints. No third-party wallets, no
sign-up/payment/submission, no coin movement. Kangaroo solvers parked by
Moe's instruction 2027-01-01 while this harness is the focus.
