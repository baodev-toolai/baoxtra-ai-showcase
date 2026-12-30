<p align="center"><img src="assets/brand/core.png" alt="Logo BaoXtra AI" width="128" height="128"></p>

# BaoXtra AI | Giới thiệu sản phẩm

[English](README.md) · Tiếng Việt · [Danh mục Skill](docs/skill-catalog.md) · [CI Verifier Lite](docs/ci-verifier-lite.md) · [Nhận diện](docs/brand.md)

**AI Automation dựa trên bằng chứng — con người phê duyệt.**

BaoXtra phát triển các AI Skill chuyên biệt để hỗ trợ lập kế hoạch, kiểm thử và đối chiếu bằng chứng phần mềm. Mục tiêu là minh bạch kết quả, không tự động cấp quyền phát hành.

## Chọn Skill theo nhu cầu

| Skill | Nhu cầu | Kiểm thử cục bộ |
| --- | --- | --- |
| [CI Verifier Lite](docs/ci-verifier-lite.md) | Đối chiếu metadata GitHub Actions | 33/33; có một demo chỉ đọc |
| [Task DAG Planner Lite](docs/skill-catalog.md#task-dag-planner-lite-v100) | Lập thứ tự công việc, phát hiện vòng lặp | 18/18 dữ liệu giả lập |
| [Evidence Checker Lite](docs/skill-catalog.md#evidence-checker-lite-v100) | So khớp bằng chứng với SHA-256 đã biết | 22/22 dữ liệu giả lập |

Cả ba Skill Lite v1.0.0 đã có bản thử miễn phí trên Agensi, đối chiếu ngày 30/12/2026: [CI Verifier Lite](https://agensi.io/skills/baoxtra-ci-verifier-lite), [Task DAG Planner Lite](https://agensi.io/skills/baoxtra-task-dag-planner-lite) và [Evidence Checker Lite](https://agensi.io/skills/baoxtra-evidence-checker-lite). Chưa nghiệm thu khả năng chạy trên AI Agent. Xem [danh mục](docs/skill-catalog.md) để chọn theo đầu vào, kết quả và giới hạn.

## Sản phẩm đang thử nghiệm

### BaoXtra CI Verifier Lite V1.0.0

Skill chỉ đọc, hỗ trợ đối chiếu metadata GitHub Actions với chính sách đã xác định trước: commit, run và lần chạy, job, bước kiểm thử bắt buộc, artifact. Thiếu hoặc không nhất quán thì BLOCKED; không tự merge, triển khai, chạy lại workflow hay giao dịch.

| Tiêu chí | Trạng thái |
| --- | --- |
| Kiểm thử cục bộ trên dữ liệu giả lập | 33/33 đạt |
| Demo metadata CI thực tế, chỉ đọc | Đã thử một run nội bộ |
| Xác thực nội dung artifact, toàn vẹn workflow, kiểm chứng độc lập | Chưa xác minh |
| Tương thích runtime marketplace/AI Agent | Chưa xác minh |
| Free pilot Agensi | [Live trên Agensi](https://www.agensi.io/skills/baoxtra-ci-verifier-lite), 29/12/2026; nền tảng báo quét bảo mật đạt; chưa nghiệm thu runtime |

Không xem các kết quả này là chứng nhận bảo mật hoặc nghiệm thu phần mềm hoàn chỉnh.

## Hệ sinh thái đề xuất

| Mô-đun | Mục đích |
| --- | --- |
| <img src="assets/brand/developer.png" width="32" alt=""> Developer | Lập kế hoạch và hỗ trợ rà soát mã (lộ trình) |
| <img src="assets/brand/tester.png" width="32" alt=""> Tester | Chuẩn bị kế hoạch kiểm thử (lộ trình) |
| <img src="assets/brand/verifier.png" width="32" alt=""> Verifier | Đối chiếu metadata CI (bản thử nghiệm) |
| <img src="assets/brand/council.png" width="32" alt=""> AI Council | Điều phối đánh giá đa AI (lộ trình) |
| <img src="assets/brand/skills.png" width="32" alt=""> AI Skills | Phân phối Skill độc lập được lựa chọn (3 bản Lite miễn phí đã đăng; mở rộng theo lộ trình) |

## Nguyên tắc

- Thiếu bằng chứng → không kết luận đạt.
- Phạm vi read-only; con người quyết định.
- Mỗi Skill có phạm vi và phiên bản rõ ràng.
- Không đưa mã nguồn lõi, log nội bộ hoặc thông tin truy cập vào kho giới thiệu này.

Repository chỉ chứa tài liệu giới thiệu và ảnh thương hiệu công khai. Không phải bản phân phối mã nguồn hoặc Skill thương mại.
