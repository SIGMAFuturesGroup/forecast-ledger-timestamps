# SIGMA Forecast Ledger — Public Timestamp Record

This repository is the **public proof-of-record** for the SIGMA Forecast Ledger, a pre-registered geopolitical conflict-forecasting product from SIGMA Futures Group.

It holds the cryptographic timestamps for the SIGMA Forecast Ledger's frozen snapshots — **not** the ledger's contents. The forecasts themselves are members-only ([sigmafutures.group](https://sigmafutures.group)). What this repository proves to anyone, without their having to trust SIGMA, is that each snapshot existed, complete, no later than the Bitcoin block its proof names — so no forecast in it can have been added or altered after that block. The dates below are the snapshots' own dates. For five of them the block is later; see Known issues.

## What the ledger is

The SIGMA Forecast Ledger records probabilistic forecasts for active geopolitical flashpoints. Every entry is **pre-registered**: a full probability distribution over defined outcomes, an explicit resolution date, and an objective resolution criterion, all fixed *before* the outcome is known — and each is scored on resolution with a multi-category Brier score against a stated benchmark. The ledger is append-only; a revised view is a new dated entry, never an edit.

- **Engine:** UCPF v2.7.6 (frozen)
- **Latest snapshot:** 24 December 2026
- **Method:** pre-registered · scored · benchmarked — see [sigmafutures.group](https://sigmafutures.group)

## The record

Each snapshot is an independent, self-contained freeze of the ledger, with its own fingerprint and proof. Snapshots accumulate; none is ever overwritten.

| Snapshot | File | SHA-256 | Timestamp proof |
|----------|------|---------|-----------------|
| 16 Jun 2026 | `SIGMA-Forecast-Ledger-PUBLIC-20260616.csv` | `106eeeae204a93b992b2ea276028a2eafadfd5a360a9a439958c003a537938fd` | `SIGMA-Forecast-Ledger-PUBLIC-20260616.csv.ots` |
| 16 Jun 2026 | `SIGMA-Forecast-Ledger-PUBLIC-20260616.xlsx` | `2dccd811eaea9c4ff05d2596360410c35a2330778d10a5cb19d8bdadd0c23be2` | `SIGMA-Forecast-Ledger-PUBLIC-20260616.xlsx.ots` |
| 19 Jun 2026 | `SIGMA-Forecast-Ledger-PUBLIC-20260619.csv` | `a4cce4a2e2e2ca3d57f8b38020eb2e973d69a5c7c1904389b29be1d2b89693c4` | `SIGMA-Forecast-Ledger-PUBLIC-20260619.csv.ots` |
| 19 Jun 2026 | `SIGMA-Forecast-Ledger-PUBLIC-20260619.xlsx` | `4301a71d542e75338915889ddea2ef0b94bcd5db13253a6b12347ba26d3e78d3` | `SIGMA-Forecast-Ledger-PUBLIC-20260619.xlsx.ots` |
| 22 Jun 2026 | `SIGMA-Forecast-Ledger-PUBLIC-20260622.csv` | `ed0b079e981dc779e18a83156d72ef499426e99528e5d6a71ba4867eb8d8a061` | `SIGMA-Forecast-Ledger-PUBLIC-20260622.csv.ots` |
| 22 Jun 2026 | `SIGMA-Forecast-Ledger-PUBLIC-20260622.xlsx` | `e089ef7b1c5dc8c17c318a1192e90b6c411617f4aa75533d3e54dbeafab368f9` | `SIGMA-Forecast-Ledger-PUBLIC-20260622.xlsx.ots` |
| 23 Jun 2026 | `SIGMA-Forecast-Ledger-PUBLIC-20260623.csv` | `35457ded71b34c2a39ca5284dd8ad8abc48caf75e3311751f30ea701bb1aca79` | `SIGMA-Forecast-Ledger-PUBLIC-20260623.csv.ots` |
| 23 Jun 2026 | `SIGMA-Forecast-Ledger-PUBLIC-20260623.xlsx` | `5be53258261b4e7559283d169db769c02c6dce940c1dfeaea551dd47c5ae386c` | `SIGMA-Forecast-Ledger-PUBLIC-20260623.xlsx.ots` |
| 15 Jul 2026 | `SIGMA-Forecast-Ledger-PUBLIC-20260715.csv` | `cb960f3fb3bd4b358ccc28d79ad57af62a47c7a041f2419f972e99c294492fb9` | `SIGMA-Forecast-Ledger-PUBLIC-20260715.csv.ots` |
| 15 Jul 2026 | `SIGMA-Forecast-Ledger-PUBLIC-20260715.xlsx` | `09e4c6e133cc02adb8a619656f4000361d1753557ba6830b1ab92665d355e16a` | `SIGMA-Forecast-Ledger-PUBLIC-20260715.xlsx.ots` |
| 18 Jul 2026 | `SIGMA-Forecast-Ledger-PUBLIC-20260718.csv` | `dceff519055addacf8885ab8bcb644fa469ee0b6e9497ebcbd8aacc4087c9af7` | `SIGMA-Forecast-Ledger-PUBLIC-20260718.csv.ots` |
| 18 Jul 2026 | `SIGMA-Forecast-Ledger-PUBLIC-20260718.xlsx` | `97d48c241a2d3bb81a92211e616eff63c83826ceb414bcdcf4bd2069183e7e46` | `SIGMA-Forecast-Ledger-PUBLIC-20260718.xlsx.ots` |
| 21 Jul 2026 | `SIGMA-Forecast-Ledger-PUBLIC-20260721.csv` | `f54731e4a53bd26ff5f227114e8c227142d9928eac498655938834f7192021a0` | `SIGMA-Forecast-Ledger-PUBLIC-20260721.csv.ots` |
| 21 Jul 2026 | `SIGMA-Forecast-Ledger-PUBLIC-20260721.xlsx` | `11718f58c018f6300f70d30a9715fe08532cd62d7ef52ddeda133a5f8d792da0` | `SIGMA-Forecast-Ledger-PUBLIC-20260721.xlsx.ots` |
| 29 Jul 2026 | `SIGMA-Forecast-Ledger-PUBLIC-20260729.csv` | `80d8711c3013961260f3c08029c9dac61cd8ab0c13aaff5408d0cba3d715c4a5` | `SIGMA-Forecast-Ledger-PUBLIC-20260729.csv.ots` |
| 29 Jul 2026 | `SIGMA-Forecast-Ledger-PUBLIC-20260729.xlsx` | `ba82de36477e0e24fa3314b5ea024a2367982495557b51452c94ca66dc1673f8` | `SIGMA-Forecast-Ledger-PUBLIC-20260729.xlsx.ots` |
| 30 Jul 2026 | `SIGMA-Forecast-Ledger-PUBLIC-20260730.csv` | `a013a7869e073212ffe9fd99819398e309103fcb9a2f11a70255f92225a0110f` | `SIGMA-Forecast-Ledger-PUBLIC-20260730.csv.ots` |
| 30 Jul 2026 | `SIGMA-Forecast-Ledger-PUBLIC-20260730.xlsx` | `b9501050f788b73beaa041c1cd3bf0a9855883c9cea0868e3004eef87b9c64af` | `SIGMA-Forecast-Ledger-PUBLIC-20260730.xlsx.ots` |
| 31 Jul 2026 | `SIGMA-Forecast-Ledger-PUBLIC-20260731.csv` | `12f0a040be6a2765fd3086a3b7cef0f39dfa644c5bc950707eac8e6e34857f65` | `SIGMA-Forecast-Ledger-PUBLIC-20260731.csv.ots` |
| 31 Jul 2026 | `SIGMA-Forecast-Ledger-PUBLIC-20260731.xlsx` | `597e3f08952a2bec12a6224a951a747d8a9b5537e855de98cdf9306fbcc1089d` | `SIGMA-Forecast-Ledger-PUBLIC-20260731.xlsx.ots` |
| 4 Aug 2026 | `SIGMA-Forecast-Ledger-PUBLIC-20260804.csv` | `492dcd5dd42968bc2b9b1017e93bcdf0eee2f9cda72cbdb4930bee3ea08a4517` | `SIGMA-Forecast-Ledger-PUBLIC-20260804.csv.ots` |
| 4 Aug 2026 | `SIGMA-Forecast-Ledger-PUBLIC-20260804.xlsx` | `009d71a7d99830ae9d9fe14ca9ba3b51082b25cde8ee375e94441ae93b75fe06` | `SIGMA-Forecast-Ledger-PUBLIC-20260804.xlsx.ots` |
| 14 Aug 2026 | `SIGMA-Forecast-Ledger-PUBLIC-20260814.csv` | `cd31db04c8677e28e7634fd5507e4a4d74bb381b2cc6b05f275c47e2a544057d` | `SIGMA-Forecast-Ledger-PUBLIC-20260814.csv.ots` |
| 14 Aug 2026 | `SIGMA-Forecast-Ledger-PUBLIC-20260814.xlsx` | `b5b658bfac48e42e3883728a6bdf867f05a54ca1fb6cf14d90b6307453a50dd3` | `SIGMA-Forecast-Ledger-PUBLIC-20260814.xlsx.ots` |
| 31 Aug 2026 | `SIGMA-Forecast-Ledger-PUBLIC-20260831.csv` | `8057ac53dc8814e2cd10f2e8d4b4ba418cf0b772069c16ee873b54d066ea0e21` | `SIGMA-Forecast-Ledger-PUBLIC-20260831.csv.ots` |
| 31 Aug 2026 | `SIGMA-Forecast-Ledger-PUBLIC-20260831.xlsx` | `9140a2cb52d4c44e0adb5af67759dc018636c764e20bbe0047bd7063d747cc28` | `SIGMA-Forecast-Ledger-PUBLIC-20260831.xlsx.ots` |
| 22 Nov 2026 | `SIGMA-Forecast-Ledger-PUBLIC-20261122.csv` | `579db1155a49f632049cf11833f47467b7b7d51aea69ebe8bf03be9ce04ea81c` | `SIGMA-Forecast-Ledger-PUBLIC-20261122.csv.ots` |
| 22 Nov 2026 | `SIGMA-Forecast-Ledger-PUBLIC-20261122.xlsx` | `3b7ed7e5e3d2d65121b68a2445dfca6161a6ac4abc54925515a3feef0c23faa2` | `SIGMA-Forecast-Ledger-PUBLIC-20261122.xlsx.ots` |
| 28 Nov 2026 | `SIGMA-Forecast-Ledger-PUBLIC-20261128.csv` | `cde1bdad2d88e68340e203ef0ff49d28260723459cf29a2c137db4e7a4a6914c` | `SIGMA-Forecast-Ledger-PUBLIC-20261128.csv.ots` |
| 28 Nov 2026 | `SIGMA-Forecast-Ledger-PUBLIC-20261128.xlsx` | `6c958bc8ff168bc983c11caaa043dfe799f3cf57057c1daf110524a4b542216c` | `SIGMA-Forecast-Ledger-PUBLIC-20261128.xlsx.ots` |
| 7 Dec 2026 | `SIGMA-Forecast-Ledger-PUBLIC-20261207.csv` | `abbdc0255cb6a15ed7581fc23f1cba159a6cd648273c79704e9f681d1a5d247c` | `SIGMA-Forecast-Ledger-PUBLIC-20261207.csv.ots` |
| 7 Dec 2026 | `SIGMA-Forecast-Ledger-PUBLIC-20261207.xlsx` | `4367030f92eb1f183f8398d3217fc02a34b02afc4c453f59972a62a295566a26` | `SIGMA-Forecast-Ledger-PUBLIC-20261207.xlsx.ots` |
| 14 Dec 2026 | `SIGMA-Forecast-Ledger-PUBLIC-20261214.csv` | `2a67aa96012a2dd9e17a74d5dfd2f93a7f0d4c7c5f7509b390338affdaae725f` | `SIGMA-Forecast-Ledger-PUBLIC-20261214.csv.ots` |
| 14 Dec 2026 | `SIGMA-Forecast-Ledger-PUBLIC-20261214.xlsx` | `131f4651a4433e27995e85ac891059a4d12c6222c4fb6902620a0fe351e89406` | `SIGMA-Forecast-Ledger-PUBLIC-20261214.xlsx.ots` |
| 19 Dec 2026 | `SIGMA-Forecast-Ledger-PUBLIC-20261219.csv` | `11893be52c118d7dc884bed1a53407a008c6bc64f53fed5012825b97c5c1d44f` | `SIGMA-Forecast-Ledger-PUBLIC-20261219.csv.ots` |
| 19 Dec 2026 | `SIGMA-Forecast-Ledger-PUBLIC-20261219.xlsx` | `795ef2ff0c7c7e7afb235b709fa05d287a2bb7eeac02bd99fa5c1e07eef15cc3` | `SIGMA-Forecast-Ledger-PUBLIC-20261219.xlsx.ots` |
| 23 Dec 2026 | `SIGMA-Forecast-Resolutions-PUBLIC-20261223.csv` | `1c3ba48fb9bbf3853206fa59309f7dca05412e66331b57bf80c396ac573d1a39` | `SIGMA-Forecast-Resolutions-PUBLIC-20261223.csv.ots` |
| 23 Dec 2026 | `SIGMA-Forecast-Resolutions-PUBLIC-20261223.xlsx` | `5d2c07c76a6e7fdde5a2d425b9130d4aae2f5aef6c5545e00c6744d3b74c8eac` | `SIGMA-Forecast-Resolutions-PUBLIC-20261223.xlsx.ots` |
| 24 Dec 2026 | `SIGMA-Forecast-Ledger-PUBLIC-20261224.csv` | `e4ce86bbf9c998a02d2c1a6d204cd008b911b07fa0badf0a7f3f98837c5a991a` | `SIGMA-Forecast-Ledger-PUBLIC-20261224.csv.ots` |
| 24 Dec 2026 | `SIGMA-Forecast-Ledger-PUBLIC-20261224.xlsx` | `f6daae899955269372887cd1d2c97b9554e664aa98fb27e20dfa1b39635a69f9` | `SIGMA-Forecast-Ledger-PUBLIC-20261224.xlsx.ots` |

A SHA-256 is a content fingerprint: it depends only on a file's bytes, not its name, and changes completely if even one character changes. The `.ots` files are [OpenTimestamps](https://opentimestamps.org) proofs that anchor these fingerprints to a Bitcoin block.

## How to verify

**1 — Confirm the timestamp (anyone, now).** The `.ots` proofs show that the fingerprints above were committed to Bitcoin no later than a specific block, and therefore that the ledger they fingerprint was fixed by that block's date.

- *Web:* at [opentimestamps.org](https://opentimestamps.org), drop in a `.ots` file; it reports the Bitcoin block and date.
- *Command line:* `pip install opentimestamps-client`, then `ots verify SIGMA-Forecast-Ledger-PUBLIC-20260619.csv.ots` (with the original file in the same folder).

*This repository holds the proofs, not the files, so a full file-plus-proof check needs the file, which members can request.*

**2 — Confirm that a file matches (members).** Members can request any snapshot. To confirm that it is the exact one timestamped here, compute its SHA-256 and check it against the table above:

```
shasum -a 256 SIGMA-Forecast-Ledger-PUBLIC-20260619.csv               # macOS / Linux
certutil -hashfile SIGMA-Forecast-Ledger-PUBLIC-20260619.csv SHA256   # Windows
```

A match means the file is byte-identical to the one anchored to Bitcoin in the block its proof names — unaltered, in full.

## What this does and does not establish

- It **does** establish that a specific ledger existed, complete and unaltered, no later than the date of its Bitcoin block — the guarantee against anything being added or edited after that date.
- It **does not** disclose the forecasts. The contents are members-only; this record commits to them without revealing them, and individual entries are released by SIGMA as they resolve.

## Known issues

- **SF-025 (29 Jul 2026)** carries a §9.7.5 overlay four-way that should read `n/a` under its active-war classification (as SF-007/015/019 do). The discrepancy is diagnostic-only — no published probability is affected — and is recorded here rather than altered, since snapshots are immutable.
- **SF-033 (28 Nov 2026)** carries three wording errors in its key drivers that were corrected after the snapshot was stamped. The armies are massed near the border, not “on three fronts”. Fire around Badme was reported by conflict monitors, not confirmed as “exchanged”. Outside pressure makes restraint costlier to abandon; it does not “hold” it. The remaining corrections, in the key drivers, dominant pathway and resolution criterion, are punctuation only. No probability, marker or resolution test is affected. The errors are recorded here rather than altered, since snapshots are immutable.
- **Five snapshots were anchored after the date in their name** (times in UTC): 31 Jul 2026 in block 960500, 1 Aug 03:13; 4 Aug 2026 in block 962127, 12 Aug; 14 Aug 2026 in block 962741, 16 Aug; 31 Aug 2026 in block 965599, 5 Sep; 22 Nov 2026 in block 977307, 24 Nov. The proofs show that these files existed by the block date. They do not show it for any earlier date. The other eleven were anchored on the date in their name. Until 29 November 2026 this page said that every snapshot was anchored on its own date, which was wrong for these five.

---

*SIGMA Futures Group · [sigmafutures.group](https://sigmafutures.group)*
