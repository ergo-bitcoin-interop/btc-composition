# Third-Party Notices

This file records third-party material incorporated into this repository, and
the terms under which it is used. It is maintained per-source, from the
repository's actual history, and is not a summary or a reconstruction.

## Licensed material

### ross-weir/ergohack-sidechain — CC0 1.0 Universal

Test fixtures and reference material for Bitcoin relay and transaction-check
composition were derived from this source, which is dedicated to the public
domain under CC0 1.0 Universal.

Used in: `fixture-inventory-SCRATCH.md`, which records the derivation at its
head, and the fixture material downstream of it.

CC0 imposes no attribution requirement. This entry is recorded because the
provenance is worth preserving, not because it is compelled.

## Public data, not licensed work

### Bitcoin mainnet transaction b33c1252ddc2fdb5396c7dc3ceed3749c587e3310c6df2f3605a38cc3c129e1f

Raw transaction bytes from block 342,854 (February 2015), 239 bytes, legacy
serialization, one input and two outputs. Used as a parser and Merkle-inclusion
fixture.

This is public blockchain data and carries no licence. The bytes were retrieved
via the learnmeabitcoin explorer; the explorer is the retrieval route rather
than a rights holder. The document records that the double-SHA256 of the raw
bytes was verified against the known txid, and that every offset in the map was
derived by walking the serialization rather than transcribed.

## Design references

The following are cited for analysis or compatibility reasoning. No code or
copyrighted material from them is incorporated, and they carry no licence
obligation here. They are listed separately so that this distinction is not
lost.

### Runes protocol, as implemented in `ord`

`marker-grammar-DRAFT.md` establishes that a Runes output, whose protocol form
is `OP_RETURN OP_13` (`0x6a 0x5d`), is disjoint from this repository's marker
grammar at byte 1, because `0x5d` is not a data-push opcode and so fails the
grammar's second rule. This is a compatibility observation about another
protocol's wire format. The document notes it should be re-pinned at freeze.

## Material NOT presently in this repository

No MIT-licensed source is incorporated at the time of writing. This repository
contains fixtures, generators, specifications and design documents. It contains
no Scala, no ErgoScript, and no extracted contract sources.

The maintainers' prior work on Bitcoin relay, Merkle proofs, and transaction
parsing lives in forks of `ergoplatform/sigmastate-interpreter`, which is
MIT-licensed, and remains under that project's history and licensing. It is
pre-existing work and is not covered by this repository's licence.

IF CONTRACT SOURCES ARE IMPORTED HERE, this file must gain an MIT section
mapping each imported file to its upstream source and commit, before or with
the import. That requirement is recorded here so the absence of an MIT section
today is a stated fact rather than an omission.

## Maintenance

Each entry names a specific source, the material taken, and the terms. An entry
that cannot name all three does not belong in this file.

This file is updated in the same change that introduces the material it covers,
not afterwards.
