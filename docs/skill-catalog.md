# BaoXtra AI Skill Catalog / Danh mục Skill

[Home](../README.md) · [Tiếng Việt](../README.vi.md)

Choose a standalone skill by the job you need to do. All three Lite v1.0.0 skills are available as free pilots on Agensi, verified on 30 December 2026: [CI Verifier Lite](https://agensi.io/skills/baoxtra-ci-verifier-lite), [Task DAG Planner Lite](https://agensi.io/skills/baoxtra-task-dag-planner-lite), and [Evidence Checker Lite](https://agensi.io/skills/baoxtra-evidence-checker-lite). Marketplace agent-runtime compatibility still requires verification.

**Tiếng Việt:** Cả ba Skill Lite v1.0.0 đã có bản thử miễn phí trên Agensi. Chưa nghiệm thu khả năng chạy trên AI Agent.

| Skill | Input | Output | Status |
| --- | --- | --- | --- |
| [CI Verifier Lite](ci-verifier-lite.md) | GitHub Actions metadata and independent policy | Metadata consistency verdict | 33/33 local cases; one read-only demo |
| [Task DAG Planner Lite](#task-dag-planner-lite-v100) | Explicit task dependencies | Ordered tasks, parallel waves, or BLOCKED | 18/18 synthetic CLI cases |
| [Evidence Checker Lite](#evidence-checker-lite-v100) | Expected digest, observed metadata and supplied log bytes | Offline match or BLOCKED | 22/22 synthetic CLI cases |

## Task DAG Planner Lite v1.0.0

[View the free pilot on Agensi](https://agensi.io/skills/baoxtra-task-dag-planner-lite)

<img src="../assets/brand/developer.png" width="72" alt="Planning icon">

**For:** developers and project coordinators who need to organize tasks before execution.

**Example (synthetic):** design → build → test, with documentation after design. Output waves: design; build and documentation; test. Cycles and unknown prerequisites are blocked.

**Requirements:** Python 3 standard library; a compatible agent with local execution permission; explicit dependency data.

**Limitations:** Validates the declared graph only. Does not prove requirements are complete, tasks are feasible, or parallel work is safe. Never dispatches agents or executes tasks.

**Tiếng Việt:** Kiểm tra quan hệ phụ thuộc, sắp xếp thứ tự công việc và nhóm có thể chạy song song theo đồ thị. Chỉ lập kế hoạch; cần con người duyệt.

## Evidence Checker Lite v1.0.0

[View the free pilot on Agensi](https://agensi.io/skills/baoxtra-evidence-checker-lite)

<img src="../assets/brand/verifier.png" width="72" alt="Verification icon">

**For:** reviewers checking whether supplied test evidence matches a separately controlled expected task identity, commit SHA and log digest.

**Example (synthetic):** A supplied log hashes to the expected SHA-256. If bytes are changed, the checker returns BLOCKED. The reported PASS and exit code must also agree.

**Requirements:** Python 3 standard library; authorized local access to selected log bytes; independently supplied expected record.

**Limitations:** Offline consistency only. Does not authenticate the origin of the expected reference, test provenance, test correctness, or CI. Does not authorize releases. No arbitrary file access or network in the helper.

**Tiếng Việt:** So khớp định danh và SHA-256 của log được cung cấp. Không xác thực nguồn gốc CI hoặc kết luận phần mềm đạt nghiệm thu.

## Evaluation and distribution

The two new Lite pilots were implemented as standalone helpers inspired by existing product capabilities. Their local synthetic CLI suites passed 18/18 and 22/22 respectively. Independent review and testing within an actual marketplace agent runtime are pending. The CI Verifier Lite pilot passed 33 local synthetic cases and completed one read-only CI metadata demonstration; its evaluation scope is described separately. None of the three is a production certification.

This public repository contains descriptions, synthetic examples, and brand artwork only. No downloadable commercial package, implementation, private log, credentials, or private repository is provided. Marketplace links point to the three published free Lite pilots.

Full Developer, Tester, AI Council and orchestration modules remain in development or under evaluation, rather than being advertised as finished skills.
