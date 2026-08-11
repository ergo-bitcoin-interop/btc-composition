# SA-16 pilot update: adjudication of your row dispositions, and the closure model

Status: technical packet, Stage 3, chunk 1 (F2-CONST). Responds to your message of 2026-08-08 23:59.

## Pins

| Artifact | SHA-256 (8) |
|---|---|
| Chunk manifest, part6-chunk1-f2c-v2.json | fad3c8be |
| Schema, part6-schema-v2.json (unchanged) | a709771c |
| Binding table candidate | 781c3601 |
| Coordinate-class closure model v1 | 08784347 |
| Adjudication record, the three-input question | a5042147 |
| Check-18 report, coordinate-class closure | ece5c082 |
| Harness contract (as pinned by the manifest) | f5491683 |
| Owner ruling on accounting | af137202 |
| Your dispositions, filed | 5b2bc9a3 |
| My verification of them, from your fork at 6376cad08 | b4ea7a50 |

## What I verified from your sources

I took none of your claims on authority. All four checked out from source, one worse than you stated:

1. **The 22..22 collision is confirmed and is worse than not-single-fault.** Line 67 of the I-3 spec pins the origin NFT at thirty-two bytes of 0x22, and line 937 carries `tokenIdentityOk = origin._1 != rsBtcTokenId`. A 22..22 mutant fires tokenIdentityOk, a different predicate than the row declares. The defect is also live in the committed manifest: both X-F2C-1 rows carry 22..22 as the mutated value today. Your 33..33 replacement with the precheck set (origin NFT, SELF.id, every other token id) is adopted.
2. **X-F2C-5 no-consumer confirmed.** No occurrence of networkId in any of the three candidate sources at 6376cad08. Withdrawal and reclassification to deployment/admission-manifest evidence adopted. The current mutant instance additionally claims a verdict flip that cannot occur if nothing consumes the value, which independently disqualifies it.
3. **X-F2C-3 boundary parents confirmed.** POS-I3-5 carries cH 850_098 and POS-C2-3 carries cH 852_498, both exactly on the lag-2 boundary, so minus one crosses. Adopted.
4. **Fe as zero-and-absence confirmed** in the binding table. X-F2C-10 withdrawal adopted; recorded as derived profile/schema evidence.

## The closure model, and what it found

Your governing rule (fixture when the compiled tree is unchanged, impl when compiled semantics change, construction failure when the producer refuses) is now a filed authority: the coordinate-class closure model v1, adopted from the adjudication record and enforced as check 18. It pins the schema digest it extends and refuses to run against different schema bytes.

Run against the 23 rows it fired on 20: eighteen family-labelled rows declaring fixture-only closure, and two construction-failure rows declaring parent box and transaction artifacts that cannot exist when the emitter throws. The finding in each case is that class and closure disagree; the repair is not uniform. Of the eighteen: eight reclassify to fixture coordinates (X-F2C-1, 3, 4, 6 on both branches), six convert to impl-mutant dispositions (X-F2C-7 and 9 on both branches, 13 on I-3, 12 on C-2), and four withdraw (X-F2C-2 and 10 on both branches) - with the note that for X-F2C-10 the closure finding alone would only have implied reclassification if the rows were retained; their withdrawal rests on your no-independent-numeric-consumer ruling, verified separately. The three silent rows are the fixture-coordinate row and the two impl mutants, whose source and tree closure is carried by present-with-null mutant-instance fields by design, with proposition closure declared separately in their derived updates.

Your dispositions and the model's findings converge on the same repair almost everywhere. The disposition table below is the reconciliation.

## Row dispositions, adjudicated

| Rule | Disposition | Notes |
|---|---|---|
| X-F2C-1 | Adopted. NEG, fixture coordinate, parent-state. Witness 33..33, propagated to successor as derived update; parent box id, output and transaction regenerate | Precheck set as you specified |
| X-F2C-3 | Adopted. NEG, fixture coordinate, tx layer. Parents move to POS-I3-5 / POS-C2-3; parent box unchanged | |
| X-F2C-4 | Adopted. NEG, fixture coordinate, tx layer. outputs[1].propositionBytes to canonical wrong P2PK | |
| X-F2C-6 | Adopted. Whole-candidate output swap; I-3 EVALUATION_FAILURE, C-2 CONTRACT_FALSE | Schema's category enum carries both; no schema change needed |
| X-F2C-7 | Adopted. Becomes an impl-mutant disposition, index 2 to 3, vs POS-I3-6 / POS-C2-4 | Moves from the NEG set to the MUT set |
| X-F2C-9 | Adopted. Impl-mutant disposition, Fs minus one, vs POS-I3-1 / POS-C2-1 | The plus-one direction is intercepted by the cap and belongs to X-F2C-11's evidence, as you state and as the adjudication record established independently |
| X-F2C-13 / X-F2C-12 | Adopted. Impl floor-mutant dispositions, plus one, vs POS-I3-9 / POS-C2-7 | See the floor-tie item below before these are built |
| X-F2C-11 | Adopted with one amendment. NEG, family coordinate, producer boundary, FIXTURE_CONSTRUCTION / SCALA_FIXTURE_BUILDER / CONSTRUCTION_FAILURE, no downstream artifacts declared anywhere, including allowed_differences. **Amendment: the mutated coordinate is the cap itself, below Fs - totalStateDeductionMax 1000000 to 999999, replace_exact** - so the value at the family coordinate is what mutates, which the schema's fault model requires. Your deduction-side observation (1000001 refused at the producer) stands as the supporting boundary evidence | Replaces the current cap-relaxing rows, which the adjudication showed discriminate nothing |
| X-F2C-10 | Withdrawn, recorded as profile/schema evidence | |
| X-F2C-5 | Withdrawn, reclassified to deployment/admission-manifest evidence; mutant instance removed | |
| I3-F2C-1 | Unchanged, evidence-gated until final C-1 and the final Claim proposition are compiled | |
| X-F2C-2 | **Withdrawn for v1, deferred, not rejected.** Reasoning below | The one divergence from your dispositions, and a timing divergence rather than a substantive one |

Net: the chunk goes from 23 rows to 17. The MUT sets change membership from the network-identity mutants to the four impl-mutant dispositions above. How many physical mutant instances those four dispositions resolve to depends on the source loci your executable proposals identify; each instance enters evidence-gated with null identity fields.

## X-F2C-2: withdrawn for v1, and exactly your construction when aggregation lands

The chain of rulings, in order:

1. Your split-input construction is conservation-valid at the transaction level. Against the **current tree**, however, `hasExternalInput = INPUTS.size == 2` is false at three inputs, so externalValue computes to 0 by non-promotion. Multiple predicates then discriminate the fixture from its parent: inputCountOk, outputCountOk (the preserved three-output shape is only admissible with an external input the current tree no longer recognizes), and the external accounting. That defeats single-fault isolation for a manifest transaction negative. Your direct-evaluator mutant evidence for inputCountOk is not in question; the isolation of the manifest negative is.
2. The adjudication after your message adopted aggregate external funding as the design direction, with maxErgoInputCount = 2 explicit, so that a later widening needs remeasurement but not a conservation redesign. It left the implementation vehicle, the generic conservation helper, open.
3. The subsequent owner ruling (owner ruling af137202) closed that: the helper is superseded and **v1 keeps the exact current accounting**. Aggregation is therefore not in v1.

Consequence: for v1 the pre-aggregation reasoning in point 1 governs, and X-F2C-2 is withdrawn. If and when the aggregation change lands in the family sources, your split construction becomes precisely the right negative - external accounting then balances across the two external boxes and inputCountOk is the sole discriminator - and it is recorded now, as filed, for that purpose. Nothing about the construction needs to change; only the tree it runs against does.

Two facts the adjudication attached, carried here because they outlive the withdrawal:

1. **The harness boundary.** Your own finding, generalised: the direct-reduction mutant passes only because a direct evaluator can evaluate transaction shapes that full Ergo value conservation would reject. That applies to every direct-injection row. The manifest rows cannot carry a new field for it (the schema is frozen with closed row properties), so the register of direct-injection rows will be a separate filed artifact with a hash-suffixed name. Because the chunk's own sources block is closed, the binding runs outside the chunk bytes: the register's digest is recorded in the v3 acceptance record and the state ledger, and an external check (not the frozen schema validator) asserts the register's row list against the chunk.
2. **The unchecked-token gap.** `externalInputOk` checks tokens only on INPUTS(1); inputs 2 and beyond are unchecked entirely. Independent of whether the bound ever moves, and the aggregation change must close it.

## Adjudication items on my side

1. **Floor tie for X-F2C-13/12.** The floor mutants press against POS-I3-9 and POS-C2-7, the floor-equality witnesses. Before they are built I will verify, and add a check asserting, that the part5 floor constants and the binding table's floor values agree, so a divergence between them cannot reach the mutants silently.
2. **Impl-mutant closure, a question back to you.** Your closing sentence requires parent box id and transaction id in the closure of every emitting compiled-family mutation. The closure model deliberately leaves fixture-side closure unresolved for impl mutants: state box and transaction are neither required nor forbidden, because a mutant re-runs an unchanged positive fixture against a mutated build. So the harness decides what is true: does yours re-materialize the state box under the mutated family for impl mutants, or substitute the mutated tree at evaluation against the unchanged fixture? The rows must declare whichever the harness actually does - and if any downstream proof or signature commits to the mutated artifacts on your side, name it, since your closure sentence includes those and the rows would need to declare them too.

## Items from the adjudication, closed or recorded

1. **The generic conservation helper**: closed by owner ruling (owner ruling af137202). Superseded; v1 keeps the exact current accounting; no helper build. The aggregation design direction from the adjudication stands as deferred, unless later superseded; your split fixture is filed against it.
2. **Tip or gift outputs**: recorded as a v1 topology constraint (token-bearing external inputs forbidden, exactly two successor tokens required), not inferred to be a permanent lifecycle prohibition.
3. **cov.py / part4.py**: agreed as a package-level blocker. Vendored and hash-bound, or release validation fails closed. Tracked on my side.

## What I need from you

1. Executable row proposals per the division we settled: you choose witness values where their consequences are visible; I adjudicate parent suitability, semantic discrimination, single-fault isolation, derived closure, and expected stage, channel and first discriminator. The disposition table above is the frame; the 33..33 precheck evidence and the six branch-row proposals across the four impl-mutant rules (physical loci and instance count to be identified by your proposals) are the concrete items.
2. Your answer on impl-mutant closure, item 2 above.
3. Your read on the X-F2C-11 amendment (cap-below-Fs as the mutated coordinate value).
4. Acknowledgement of the X-F2C-2 disposition: withdrawn for v1, your construction filed as the post-aggregation negative.

Process, per your gate: the regenerated chunk (v3, 17 rows, same schema bytes) goes to you as JSON plus diff for review **before any trace pass starts**. Acceptance bar on my side: check 18 to zero findings, the eight pre-existing findings across checks 5, 7, 13, 16 and 17 unchanged or independently resolved under their own disposition, and no new findings anywhere in the run.
