# BaoXtra AI Skill Catalog / Danh mục Skill

[Home](../README.md) · [Tiếng Việt](../README.vi.md)

Choose a standalone skill by the job you need to do. All three Lite v1.0.2 skills are available as free pilots on Agensi, verified on 1 January 2027: [CI Verifier Lite](https://agensi.io/skills/baoxtra-ci-verifier-lite), [Task DAG Planner Lite](https://agensi.io/skills/baoxtra-task-dag-planner-lite), and [Evidence Checker Lite](https://agensi.io/skills/baoxtra-evidence-checker-lite). Marketplace agent-runtime compatibility still requires verification.

**Tiếng Việt:** Cả ba Skill Lite v1.0.2 đã có bản thử miễn phí trên Agensi. Chưa nghiệm thu khả năng chạy trên AI Agent.

| Skill | Input | Output | Prior-release status |
| --- | --- | --- | --- |
| [CI Verifier Lite](ci-verifier-lite.md) | GitHub Actions metadata and independent policy | Metadata consistency verdict | 33/33 local cases; one read-only demo |
| [Task DAG Planner Lite](#task-dag-planner-lite-v102) | Explicit task dependencies | Ordered tasks, parallel waves, or BLOCKED | 18/18 synthetic CLI cases |
| [Evidence Checker Lite](#evidence-checker-lite-v102) | Expected digest, observed metadata and supplied log bytes | Offline match or BLOCKED | 22/22 synthetic CLI cases |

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

**Tiếng Việt:** Bốn Skill trả phí đã Live; giá và phiên bản như bảng. Xem [README tiếng Việt](../README.vi.md) để biết mục đích và giới hạn. Chưa xác minh runtime thực tế hoặc nghiệm thu độc lập.

<a id="task-dag-planner-lite-v100"></a>

## Task DAG Planner Lite v1.0.2

[View the free pilot on Agensi](https://agensi.io/skills/baoxtra-task-dag-planner-lite)

<img src="../assets/brand/developer.png" width="72" alt="Planning icon">

**For:** developers and project coordinators who need to organize tasks before execution.

**Example (synthetic):** design → build → test, with documentation after design. Output waves: design; build and documentation; test. Cycles and unknown prerequisites are blocked.

**Requirements:** Python 3 standard library; a compatible agent with local execution permission; explicit dependency data.

**Limitations:** Validates the declared graph only. Does not prove requirements are complete, tasks are feasible, or parallel work is safe. Never dispatches agents or executes tasks.

**Tiếng Việt:** Kiểm tra quan hệ phụ thuộc, sắp xếp thứ tự công việc và nhóm có thể chạy song song theo đồ thị. Chỉ lập kế hoạch; cần con người duyệt.

<a id="evidence-checker-lite-v100"></a>

## Evidence Checker Lite v1.0.2

[View the free pilot on Agensi](https://agensi.io/skills/baoxtra-evidence-checker-lite)

<img src="../assets/brand/verifier.png" width="72" alt="Verification icon">

**For:** reviewers checking whether supplied test evidence matches a separately controlled expected task identity, commit SHA and log digest.

**Example (synthetic):** A supplied log hashes to the expected SHA-256. If bytes are changed, the checker returns BLOCKED. The reported PASS and exit code must also agree.

**Requirements:** Python 3 standard library; authorized local access to selected log bytes; independently supplied expected record.

**Limitations:** Offline consistency only. Does not authenticate the origin of the expected reference, test provenance, test correctness, or CI. Does not authorize releases. No arbitrary file access or network in the helper.

**Tiếng Việt:** So khớp định danh và SHA-256 của log được cung cấp. Không xác thực nguồn gốc CI hoặc kết luận phần mềm đạt nghiệm thu.

## Evaluation and distribution

The initial Lite 1.0.0 pilots were implemented as standalone helpers inspired by existing product capabilities. Their local synthetic CLI suites passed 18/18 and 22/22 respectively. Independent review and testing within an actual marketplace agent runtime are pending. The initial CI Verifier Lite 1.0.0 pilot passed 33 local synthetic cases and completed one read-only CI metadata demonstration; its evaluation scope is described separately. None of the three is a production certification.

This public repository contains descriptions, synthetic examples, and brand artwork only. No downloadable commercial package, implementation, private log, credentials, or private repository is provided. Marketplace links point to all seven published standalone skills: three free Lite pilots and four paid Early Access listings.

Full Developer, Tester, AI Council and orchestration modules remain in development or under evaluation, rather than being advertised as finished skills.
