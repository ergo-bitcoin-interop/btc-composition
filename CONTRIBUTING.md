# Contributing

Contributions to `btc-composition` are welcome. This repository develops
reviewable Bitcoin-to-Ergo reference compositions, fixtures, and conformance
evidence. A contribution should keep reference behavior, production claims,
and off-chain operational assumptions clearly separated.

## Before Opening A Pull Request

- Search open and recently closed work for the same invariant or fixture.
- Keep the change focused on one reviewable behavior or evidence boundary.
- State the expected behavior and the failure prevented by the change.
- Do not include secrets, wallet material, private transaction data, local
  paths, machine metadata, or generated runtime state.
- Report a potential vulnerability through GitHub private vulnerability
  reporting instead of opening a public issue.

## Development Requirements

Protocol and contract changes must include evidence proportionate to their
effect. Where applicable, provide:

- an accepting control built from the same fixture as each negative;
- isolated negatives that change one semantic fact at a time;
- a mutation check for a load-bearing predicate;
- producer-to-consumer coverage for serialized or authenticated fields;
- deterministic fixture generation and a manifest of derived updates;
- exact source, artifact, and compiled-tree pins; and
- evaluation-cost or bounded-scan evidence for ErgoScript changes.

Do not hand-edit generated fixtures. Change the reviewed generator or source
description, regenerate the artifacts, and include the resulting manifest and
validation output.

## Pull Requests

Every pull request should include:

1. the invariant or behavior it implements;
2. the scope and explicit non-goals;
3. the affected specifications, contracts, fixtures, and consumers;
4. the exact commands used for validation and their results; and
5. any residual assumption, deferred gate, or compatibility consequence.

All required checks must pass. Approval and protected-decision requirements are
defined in [MAINTAINERS.md](MAINTAINERS.md).

## Developer Certificate Of Origin

Every commit must be signed off under the
[Developer Certificate of Origin 1.1](https://developercertificate.org/). The
sign-off certifies that you have the right to submit the contribution under the
applicable open-source license.

Create a signed-off commit with:

```text
git commit -s
```

This adds a trailer in the following form:

```text
Signed-off-by: Contributor Name <contributor@example.com>
```

Use an address appropriate for the public Git history. Each contributor remains
responsible for the provenance and accuracy of their submission.

## Licensing

By submitting a contribution, you agree that it may be distributed under the
license expression declared for the affected file or, where the file has no
separate notice, under the repository's default license declaration.

Do not remove or replace an existing copyright, SPDX identifier, attribution,
or third-party notice unless the pull request establishes the authority to do
so. Material derived from another project must identify its exact source,
revision, file or section, and license for inclusion in
`THIRD_PARTY_NOTICES.md`.
