# Maintainers

`btc-composition` is jointly maintained by:

| Maintainer | GitHub |
| --- | --- |
| A. Shannon | [@a-shannon](https://github.com/a-shannon) |
| Odiseus | [@odiseusme](https://github.com/odiseusme) |

Both maintainers are Owners of the GitHub organization that holds the
repository. Repository custody does not override contribution history,
copyright, or the licenses and notices recorded for pre-existing and
third-party material.

## Provenance Boundary

The shared composition builds on work that predates this repository:

- A. Shannon's relay and Merkle-proof work remains attributed through its
  original history and licensing; and
- Odiseus's Bitcoin transaction parser and hardened verification work,
  including the work developed for `sigmastate-interpreter` #1114, remains
  attributed through its original history and licensing.

The jointly maintained layer begins with the Bitcoin-to-Ergo composition and
includes its lifecycle design, branch oracle, ABI work, fixtures, conformance
evidence, and associated documentation. Exact imported sources and license
exceptions are recorded in `THIRD_PARTY_NOTICES.md`.

## Change Approval

All changes to the default branch go through a pull request. The author of a
pull request cannot supply its required approval.

Routine changes require:

- all required checks to pass; and
- approval from at least one maintainer who did not author the change.

The following protected decisions require explicit written approval from both
maintainers:

- changing project licensing or third-party licensing treatment;
- changing this maintainer policy or contribution governance;
- changing a frozen protocol invariant, state transition, contract ABI, wire
  format, or normative fixture verdict;
- publishing a release or making a security or production-readiness claim;
- transferring, renaming, archiving, or deleting the repository; and
- adding or removing an organization Owner or project maintainer.

An approval applies only to the reviewed commit. A material update after
approval requires renewed review.

## Protocol Changes

A change to protocol behavior must make its authority and consequences
reviewable. Its pull request must identify:

- the invariant or externally observable behavior being changed;
- the producers and consumers of every affected field;
- positive and isolated negative evidence for each affected branch;
- cost or evaluation-envelope effects where ErgoScript execution changes; and
- every frozen specification, fixture, manifest, digest, or generated artifact
  invalidated by the change.

Generated evidence must be reproducible from reviewed source. A generated file
must not be edited independently of its generator and manifest.

## Releases

One maintainer prepares a release candidate and the other approves the exact
candidate. Release notes must distinguish reference or feasibility evidence
from production deployment evidence. No release may imply live-funds readiness
without the validation required for that claim.

## Security

Potential vulnerabilities should be reported through GitHub private
vulnerability reporting rather than a public issue. Either maintainer may take
private, reversible containment steps, but public disclosure, normative fixes,
and releases follow the approval rules above.

## Maintainer Continuity

Maintainers should disclose extended unavailability when practical. A
protected decision is not made unilaterally because a maintainer is temporarily
unavailable. If the governance model can no longer operate, its replacement
must be documented and accepted before repository custody or release authority
changes.
