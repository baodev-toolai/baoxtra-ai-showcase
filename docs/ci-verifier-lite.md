# BaoXtra CI Verifier Lite V1.0.0

[Back to Showcase](../README.md)

<img src="../assets/brand/verifier.png" alt="Verifier icon" width="96">

## What it does

Checks GitHub Actions metadata against a user-defined verification policy before human review. It is intended for developers reviewing CI results for a specific full commit SHA.

| Inputs | Checks |
| --- | --- |
| Repository, full commit SHA, run ID, run attempt | Exact identity and completed successful run |
| Expected workflow, job, required steps | Policy and required step states match |
| Expected artifact | Linked identity, presence, nonempty and nonexpired |
| Authorized read-only source | Confirm reported totals, completeness, stable run attempt |

The verifier blocks missing or inconsistent metadata. Offline matching does not authenticate provenance. Direct metadata review does not authenticate downloaded artifact bytes or establish workflow integrity.

## Evaluation status

- 33 local synthetic cases passed, none failed.
- A read-only internal metadata demonstration matched one selected run.
- Independent verification and marketplace runtime compatibility are not yet verified.

[Use the free pilot on Agensi](https://www.agensi.io/skills/baoxtra-ci-verifier-lite). The public listing was verified on 29 December 2026 and reports a passed platform security scan. The actual security scan report, independent security review and agent-runtime behavior remain unverified. No package download is provided here.

## Safety constraints

Human approval required. No auto-merge, deployment, workflow rerun, paid tool call or trading action. Does not certify correctness or authorize release.

This is a public product overview only; no internal policy, metadata, source code or credentials are provided.
