# Third-Party Notices

This file records third-party material incorporated into this repository, and
the terms under which it is used. It is maintained per-source, from the
repository's actual history, and is not a summary or a reconstruction.

## Licensed material

### ross-weir/ergohack-sidechain (CC0 1.0 Universal)

Upstream repository: https://github.com/ross-weir/ergohack-sidechain

Revision used: `4181301181fb55a791a24bfdd3b7566e1f54b2b2` (commit subject "ergo
node wip3", authored 2025-06-10). Upstream ships CC0 1.0 Universal in its
`LICENSE` file at this revision.

Upstream source paths actually read, with their blob hashes at that revision:

| Upstream path | Blob at `4181301` |
| --- | --- |
| `src/test/scala/sidechain/relay/BitcoinMerkleProofSpec.scala` | `5ec8513f74a3626474d7827a5ab81457feb224db` |
| `src/test/scala/sidechain/relay/BitcoinRelaySpec.scala` | `54f9394600a36f5ce0eef55af680b7d0034e43b6` |
| `src/main/scala/relay.scala` | `fe97d663311c63cc3197d96bbefc536b87c42ed4` |

The relay contract sources at the same revision, `contracts/relay/BtcRelay.es`
(`58e03eedc95482ef6a4d1640476afa91373308f4`) and
`contracts/relay/BtcTxCheck.es` (`cd0fb7e9016b672bad2001d9db0d46a6a37c9b74`),
are recorded so the pin is complete. No text from either file appears in this
repository.

Downstream material derived from the above: `fixture-inventory-SCRATCH.md`,
which records the derivation at its head. The M1 Merkle-inclusion fixture
(header hex and height 93500, transaction bytes, sibling txids, proof shape)
comes from `BitcoinMerkleProofSpec.scala`; the header-chain height 566092
comes from `BitcoinRelaySpec.scala` and `relay.scala`, and 566093 from
`relay.scala`; the harness-translation and two-box composition notes come from
the two spec files.

The `fixtures/` tree carries no constant, hex string or text traceable to this
upstream source. The marker fixtures are built on the donor transaction
recorded in the next section, not on upstream material.

How the revision was established: this repository never recorded an upstream
commit at the time of the work, so the revision was recovered from the local
reference clone used for the derivation. That clone has a single reflog entry,
a clone of the upstream URL above on 2026-06-14, with no later fetch, pull or
checkout, so its tree has stood at `4181301` continuously. The fixture work was
opened on 2026-07-06 and first committed on 2026-07-07, both after that clone.
The clone's contents match the fixture inventory exactly, including the 80-byte
header hex, height 93500, the heights 566092 and 566093, and the 366-line
length that the inventory records for `BitcoinRelaySpec.scala`.

CC0 imposes no attribution requirement. This entry is recorded because the
provenance is worth preserving, not because it is compelled.

## Public data, not licensed work

### Bitcoin mainnet transaction b33c1252ddc2fdb5396c7dc3ceed3749c587e3310c6df2f3605a38cc3c129e1f

Raw transaction bytes from block 342,854 (February 2015), 239 bytes, legacy
serialization, one input and two outputs. Used as a parser and
Merkle-inclusion fixture, and as the donor transaction for the marker fixture
generator.

Retrieved from:
https://learnmeabitcoin.com/explorer/tx/b33c1252ddc2fdb5396c7dc3ceed3749c587e3310c6df2f3605a38cc3c129e1f

These bytes are recorded as factual Bitcoin transaction data, not as imported third-party software source. LearnMeABitcoin is cited only as the retrieval route; this entry does not assert a licence grant from the explorer.

The document records that the double-SHA256 of the raw bytes was verified
against the known txid, and that every offset in the map was derived by walking
the serialization rather than transcribed.

## Design references

The following are cited for analysis or compatibility reasoning. They are
listed separately so that the distinction from incorporated material is not
lost.

### Runes protocol, as implemented in `ord`

`marker-grammar-DRAFT.md` establishes that a Runes output, whose protocol form
is `OP_RETURN OP_13` (`0x6a 0x5d`), is disjoint from this repository's marker
grammar at byte 1, because `0x5d` is not a data-push opcode and so fails the
grammar's second rule. This is a compatibility observation about another
protocol's wire format.

No source code and no source text from `ord` was copied into this repository.
The citation exists only to support the compatibility observation above.

The `ord` revision is left unpinned here. It pins when the marker grammar
freezes.

## Material NOT presently in this repository

No MIT-licensed source is incorporated at the time of writing. This repository
contains fixtures, generators, specifications and design documents. It contains
no Scala, no ErgoScript, and no extracted contract sources.

The maintainers' prior work on Bitcoin relay, Merkle proofs, and transaction
parsing lives in forks of `ergoplatform/sigmastate-interpreter`, which is
MIT-licensed, and remains under that project's history and licensing. It is
pre-existing work and is not covered by this repository's licence.

Any imported source must be added under its actual upstream licence and mapped to its exact source, revision and destination files in the same change.

That requirement is recorded here so the absence of an MIT section today is a
stated fact rather than an omission.

## Maintenance

Each entry names a specific source, the material taken, and the terms. An entry
that cannot name all three does not belong in this file.

This file is updated in the same change that introduces the material it covers,
not afterwards.
