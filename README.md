<p align="center"><img src="assets/brand/core.png" alt="BaoXtra AI logo" width="128" height="128"></p>

# BaoXtra AI | Product Showcase

English · [Tiếng Việt](README.vi.md) · [Skill catalog](docs/skill-catalog.md) · [CI Verifier Lite](docs/ci-verifier-lite.md) · [Brand assets](docs/brand.md)

**Evidence-first workflows for AI-assisted software development.**

BaoXtra develops modular AI skills designed to help developers inspect plans, test results and verification evidence without granting agents authority to release software automatically.

## Choose a skill

| Skill | Use it when you need to | Prior-release pilot status |
| --- | --- | --- |
| [CI Verifier Lite](docs/ci-verifier-lite.md) | Review GitHub Actions run metadata | 33 local cases passed; one read-only demonstration |
| [Task DAG Planner Lite](docs/skill-catalog.md#task-dag-planner-lite-v102) | Validate a task dependency plan | 18 local synthetic cases passed |
| [Evidence Checker Lite](docs/skill-catalog.md#evidence-checker-lite-v102) | Compare test evidence against an expected digest | 22 local synthetic cases passed |

All three Lite v1.0.2 skills are available as free pilots on Agensi, verified on 1 January 2027: [CI Verifier Lite](https://agensi.io/skills/baoxtra-ci-verifier-lite), [Task DAG Planner Lite](https://agensi.io/skills/baoxtra-task-dag-planner-lite), and [Evidence Checker Lite](https://agensi.io/skills/baoxtra-evidence-checker-lite). Actual agent-runtime compatibility is still under evaluation. See the [catalog](docs/skill-catalog.md) for prerequisites, examples and limitations.

## Paid Early Access skills on Agensi

As of 1 January 2027, the [BaoXtra creator profile](https://agensi.io/creators/baoxtra-dev) lists seven public skills: three free Lite pilots and four paid Early Access skills. The creator dashboard reports all seven listings live and approved, with no pending updates. Prices below are one-time USD prices at this snapshot.

| Skill | Version | Use it for | Prior-release local tests passed | Price |
| --- | --- | --- | --- | --- |
| [BaoXtra CI Verifier PRO](https://agensi.io/skills/baoxtra-ci-verifier-pro) | 0.2.2 | Compare supplied CI metadata; experimental public GitHub reader | 44/44 | $9.99 |
| [BaoXtra Task DAG Planner PRO](https://agensi.io/skills/baoxtra-task-dag-planner-pro) | 0.1.2 | Dependency order, critical path, proposed cost and role schedule | 32/32 | $14.99 |
| [BaoXtra Evidence Checker PRO](https://agensi.io/skills/baoxtra-evidence-checker-pro) | 0.1.2 | Offline integrity of supplied manifests, bytes and declared test outcomes | 44/44 | $9.99 |
| [BaoXtra Test Plan Generator](https://agensi.io/skills/baoxtra-test-plan-generator) | 0.1.2 | Prioritized cases and requirement traceability; tests remain NOT_RUN | 16/16 | $4.99 |

The prior paid releases (CI PRO 0.2.0; other paid skills 0.1.0) passed 136/136 local synthetic or mocked tests in total; their isolated buyer-package sample and negative/gap smoke checks matched expectations (8/8). Marketplace approval is not a security certification or independent technical acceptance. Customer agent-runtime compatibility and the CI Verifier PRO public API adapter's live integration remain unverified. None authorizes code execution on a customer's behalf, merge or release. The full multi-agent Core and commercial skill packages are not distributed in this repository.

**Bundle:** [BaoXtra Developer Review Toolkit](https://www.agensi.io/bundles/baoxtra-developer-review-toolkit) is live on Agensi as of 31 December 2026. One payment of **$29.99** includes all four standalone Early Access paid skills ($39.96 separately; save $9.97, approximately 25%). The three free Lite skills are featured in the creator profile's Start here collection. The bundle is a marketplace purchase option, not a tested integrated orchestration pipeline.

## Product in development

### BaoXtra CI Verifier Lite v1.0.2

A read-only assistant skill for checking the consistency of GitHub Actions metadata against a predefined verification policy.

| Capability | Scope |
| --- | --- |
| Commit identity | Match the specified full commit SHA |
| CI run identity | Match the exact run and latest attempt |
| Test evidence | Check required job and step status |
| Artifact metadata | Check the expected artifact exists, links to the run and commit, is nonempty and nonexpired |
| Decision safety | Block on unknown, inconsistent or incomplete evidence |

The skill is a standalone instruction package with a lightweight offline metadata consistency checker. It is not a hosted CI service, an autonomous coding agent or a release authorization system.

## Verification approach

1. A developer proposes a change.
2. The test environment records CI metadata.
3. The verifier checks the supplied metadata against an independently defined policy.
4. A human reviews the result and decides whether further verification or approval is appropriate.

The verifier fails closed if necessary evidence is missing. It never performs a merge, deployment, workflow rerun or financial transaction.

## Status

- Prior release (1.0.0) local synthetic tests: 33 passed, 0 failed in the release candidate test suite.
- Prior release (1.0.0) internal read-only live CI metadata demonstration: completed for one selected run.
- Independent external verification, artifact byte authentication, workflow integrity attestation and marketplace runtime compatibility: not yet verified.
- Free pilot on Agensi: [public listing](https://www.agensi.io/skills/baoxtra-ci-verifier-lite) verified on 29 December 2026; platform page reports security scan passed. Actual agent-runtime tests pending.

These results do not establish software correctness, security certification or readiness for production. No release or usage rights are granted by this showcase.

## Product family

| Module | Purpose | Availability |
| --- | --- | --- |
| <img src="assets/brand/verifier.png" width="32" alt=""> **CI Verifier Lite** | Read-only CI metadata consistency | [Live on Agensi](https://www.agensi.io/skills/baoxtra-ci-verifier-lite); runtime testing pending |
| <img src="assets/brand/developer.png" width="32" alt=""> Developer | Structured planning and code-review workflow | Roadmap |
| <img src="assets/brand/tester.png" width="32" alt=""> Tester | Test plans and evidence preparation | Roadmap |
| <img src="assets/brand/council.png" width="32" alt=""> AI Council | Multi-agent review coordination | Roadmap |
| <img src="assets/brand/skills.png" width="32" alt=""> AI Skills | Distribution of selected standalone skills | Three free Lite and four paid Early Access listings live; broader distribution on roadmap |

## Next steps

We have launched a limited pilot (creator dashboard) using authorized read-only GitHub access and synthetic or public test evidence. All seven standalone skills are live on Agensi, including four paid Early Access packages; customer agent-runtime testing is pending. Full developer, tester and multi-agent orchestration products remain on the roadmap.

## About

BaoXtra AI is an independent product development initiative focused on evidence-based automation.

*Vietnamese summary:* BaoXtra phát triển công cụ AI hỗ trợ lập kế hoạch, kiểm thử và đối chiếu bằng chứng theo nguyên tắc chỉ đọc, fail-closed và con người phê duyệt. Ba Skill Lite miễn phí và bốn Skill trả phí Early Access đã Live trên Agensi; chưa nghiệm thu runtime trên AI Agent.

This repository is a documentation-only showcase; proprietary implementation, operational infrastructure, internal repositories and credentials are not distributed here. Only public product descriptions and selected brand artwork are included. Source code and commercial skill packages are not published in this repository.
