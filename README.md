# weekly-ledger

A public, append-only record of fingerprints. Each week, a set of captures of publicly available British Columbia government geospatial data, taken from the BC Geographic Warehouse, is fingerprinted, the fingerprints are combined into one value, and that value is published here and time-stamped twice.

**What the keeper states**, in every entry: the captures it covers are *unaltered since captured on this date*. The date is the date of capture.

**What the proofs here establish:** the captures' fingerprints existed, unchanged, by the time of the entry's DigiCert time-stamp, and the entry itself existed by the time of its Bitcoin block. A proof cannot reach back before its own stamp, so the keeper's statement is backed from the moment of the stamp onward. Each entry records both moments: the capture run in `frame_run_id`, and DigiCert's signing time in `digicert_gen_time`. For a weekly capture the gap is usually minutes; any longer gap is stated below.

**What an entry does not claim:** anything about whether a record is accurate, complete, current or lawful.

Nothing here contains the records themselves. Only SHA-256 fingerprints are published, never a capture or a list of what was captured.

## What is in this repository

| Folder | One file per | What it is |
|---|---|---|
| `entries/` | week, `<date>.json` | The week's entry (fields below) |
| `digicert/` | week, `<date>.tsr` | An RFC 3161 time-stamp over that week's manifest, from DigiCert's public time-stamping service |
| `ots/` | stamped entry, `<date>.json.ots` | An OpenTimestamps proof over the entry file. A proof is added here only once it carries a Bitcoin block attestation; a pending proof is never published. |
| `headers/` | Bitcoin block, `<height>.json` | The block headers those proofs rest on, each fetched from two public block explorers and checked byte-identical, and checked to meet its own proof of work |

**The manifest** is the keeper's private list of the week's captures: each capture's SHA-256 with where and when it was taken. It is not published. Its SHA-256 is, in the entry, and DigiCert's time-stamp is over that SHA-256.

## The fields of an entry

| Field | Meaning |
|---|---|
| `ledger`, `entry_version` | This ledger, and the entry format (version 2) |
| `claim` | The keeper's statement, above |
| `frame_run_id`, `production_date` | The capture run and its date |
| `manifest_sha256` | SHA-256 of the week's manifest file |
| `deterministic_payload_hash` | The manifest's own hash of its capture list, which the keeper checks before building the tree |
| `digicert_response_sha256`, `digicert_gen_time` | SHA-256 of `digicert/<date>.tsr`, and the time DigiCert signed it |
| `tree`, `leaf`, `leaf_count`, `merkle_root` | How the tree is built, what a leaf is, how many leaves, and the root |
| `prev_entry_sha256` | SHA-256 of the previous week's entry file (`null` for the first) |

## How the pieces fit

- **The tree.** Each capture's SHA-256 (32 bytes) is a leaf. The leaves are taken in ascending order of their SHA-256 value, one leaf per capture in the manifest, and form a Merkle tree built exactly as RFC 9162 (Certificate Transparency 2.0) section 2.1 specifies: a leaf hashes as SHA-256(0x00 || leaf), a node as SHA-256(0x01 || left || right). Given the same fingerprints, any independent implementation gives the same root.
- **The chain.** Each entry carries the SHA-256 of the previous week's entry file. Changing any past week changes every week after it.
- **Two witnesses.** DigiCert's time-stamp dates the manifest the root is computed from. The OpenTimestamps proof dates the entry, and with it the chain and the DigiCert receipt's fingerprint inside it. If DigiCert's certificate later expires or is revoked, the Bitcoin anchor still shows the receipt existed before then.

## How to check it yourself

You need none of the keeper's software.

1. **The chain:** the SHA-256 of `entries/<date>.json` is the `prev_entry_sha256` in the following week's entry.
2. **The DigiCert receipt:** the SHA-256 of `digicert/<date>.tsr` is the entry's `digicert_response_sha256`. Then:

   `openssl ts -verify -digest <manifest_sha256> -in digicert/<date>.tsr -CAfile <your trust store>`

   prints `Verification: OK`. The receipt carries DigiCert's signing certificates. They chain to **DigiCert Trusted Root G4** (SHA-256 `552F7BDCF1A7AF9E6CE672017F4F12ABF77240C78E761AC203D1D9D20AC89988`), which is in the standard operating-system and browser trust stores. `openssl ts -reply -in digicert/<date>.tsr -text` shows the signing time.
3. **The Bitcoin anchor:** the OpenTimestamps client (opentimestamps.org) verifies `ots/<date>.json.ots` against `entries/<date>.json`. The header it needs is in `headers/`; compare it with any Bitcoin node or explorer.
4. **One capture:** inclusion proofs are not published, because each names what was captured. If you hold a capture, the keeper will give, on request, an inclusion proof for it: its leaf index, the tree size and the audit path. Hash the capture, follow the path as RFC 9162 section 2.1.3.2 specifies, and compare with the entry's `merkle_root`. A single changed byte gives a different root.

## The back history

The first entries cover weekly captures from 2026-10-12 to 2026-12-07, published together on 2026-12-13. Their DigiCert receipts were signed on the dates each entry shows. Two were stamped late: the capture of 2026-10-12 on 2026-10-14, and the capture of 2026-10-19 on 2026-10-20. The other seven were stamped within 14 minutes of capture. One OpenTimestamps proof, over the entry of 2026-12-07, covers all nine through the chain. It is anchored in Bitcoin block 979821, mined 2026-12-12 at 13:46:40 UTC, and in two later blocks, 979827 and 979857.

Every entry so far covers BC Geographic Warehouse captures only. If other sources are added, this README will say so, with the date, and the earlier entries stay as they are.

## About the keeper

The ledger's keeper holds, buys and spends no cryptocurrency. OpenTimestamps anchors only a 32-byte fingerprint, as a second witness that does not expire. Both time-stamping services used are free and public.

Entries are added once a week and are never altered or removed. A correction would be a new entry, never a change to an old one.

## Added 2026-12-13: the evidence index of 2026-10-19

Beside the weekly entries stands one earlier record: the keeper's index of its evidence store, time-stamped by DigiCert on 2026-10-19 at 23:40:46 UTC. That index lists 671 captures, taken between 2026-05-23 and 2026-10-19 from sources including British Columbia government geospatial data (the BC Geographic Warehouse), the federal Impact Assessment Registry, British Columbia mineral assessment reports, published legal instruments, and company news releases distributed by a newswire.

| File | What it is |
|---|---|
| `index/2026-10-19.json` | The record: the index's SHA-256 (`index_sha256`), its build time, the number of captures, the first and last capture times, the DigiCert receipt's SHA-256 and signing time, and a Merkle root over the captures' SHA-256 |
| `index/2026-10-19.tsr` | DigiCert's RFC 3161 time-stamp over the index file |
| `ots/index-2026-10-19.json.ots` | An OpenTimestamps proof over the record, added once it carries a Bitcoin block attestation |

**What the record claims:** each listed capture existed, unaltered, by the time of that stamp. It makes no claim about when each was captured beyond the times the index lists.

**How it differs from the weekly entries:** it is not part of the weekly chain. Its tree is built exactly as above, its leaves being the captures' SHA-256 in ascending order, none repeated. The index itself is not published. Without it, a reader can verify the receipt and the record's fingerprint of the index, but cannot recompute the root from the 671 captures. An inclusion proof for a capture you hold is available on request, as for the weekly entries.

**To check it:** `openssl ts -verify -digest <index_sha256> -in index/2026-10-19.tsr -CAfile <your trust store>` prints `Verification: OK`; the receipt chains to the same DigiCert root as the weekly receipts.
