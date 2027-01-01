<p align="center"><img src="assets/brand/core.png" alt="Logo BaoXtra AI" width="128" height="128"></p>

# BaoXtra AI | Giới thiệu sản phẩm

[English](README.md) · Tiếng Việt · [Danh mục Skill](docs/skill-catalog.md) · [CI Verifier Lite](docs/ci-verifier-lite.md) · [Nhận diện](docs/brand.md)

**AI Automation dựa trên bằng chứng — con người phê duyệt.**

BaoXtra phát triển các AI Skill chuyên biệt để hỗ trợ lập kế hoạch, kiểm thử và đối chiếu bằng chứng phần mềm. Mục tiêu là minh bạch kết quả, không tự động cấp quyền phát hành.

## Chọn Skill theo nhu cầu

| Skill | Nhu cầu | Kiểm thử cục bộ bản trước |
| --- | --- | --- |
| [CI Verifier Lite](docs/ci-verifier-lite.md) | Đối chiếu metadata GitHub Actions | 33/33; có một demo chỉ đọc |
| [Task DAG Planner Lite](docs/skill-catalog.md#task-dag-planner-lite-v102) | Lập thứ tự công việc, phát hiện vòng lặp | 18/18 dữ liệu giả lập |
| [Evidence Checker Lite](docs/skill-catalog.md#evidence-checker-lite-v102) | So khớp bằng chứng với SHA-256 đã biết | 22/22 dữ liệu giả lập |

Cả ba Skill Lite v1.0.2 đã có bản thử miễn phí trên Agensi, đối chiếu ngày 01/01/2027: [CI Verifier Lite](https://agensi.io/skills/baoxtra-ci-verifier-lite), [Task DAG Planner Lite](https://agensi.io/skills/baoxtra-task-dag-planner-lite) và [Evidence Checker Lite](https://agensi.io/skills/baoxtra-evidence-checker-lite). Chưa nghiệm thu khả năng chạy trên AI Agent. Xem [danh mục](docs/skill-catalog.md) để chọn theo đầu vào, kết quả và giới hạn.

## Skill trả phí Early Access trên Agensi

Đối chiếu ngày 01/01/2027, [gian hàng BaoXtra](https://agensi.io/creators/baoxtra-dev) đã công khai 7 Skill: 3 Lite miễn phí và 4 Early Access trả phí. Agensi báo cả 7 gói đã Live và được duyệt, không có bản cập nhật đang chờ. Giá tại thời điểm kiểm tra là USD, thanh toán một lần.

| Skill | Phiên bản | Nhu cầu | Test cục bộ bản trước | Giá |
| --- | --- | --- | --- | --- |
| [BaoXtra CI Verifier PRO](https://agensi.io/skills/baoxtra-ci-verifier-pro) | 0.2.2 | Đối chiếu metadata CI, bộ đọc GitHub công khai thử nghiệm | 44/44 | $9.99 |
| [BaoXtra Task DAG Planner PRO](https://agensi.io/skills/baoxtra-task-dag-planner-pro) | 0.1.2 | Đồ thị công việc, đường găng, lịch và chi phí ước tính | 32/32 | $14.99 |
| [BaoXtra Evidence Checker PRO](https://agensi.io/skills/baoxtra-evidence-checker-pro) | 0.1.2 | Đối chiếu manifest, SHA-256 và kết quả kiểm thử được khai báo | 44/44 | $9.99 |
| [BaoXtra Test Plan Generator](https://agensi.io/skills/baoxtra-test-plan-generator) | 0.1.2 | Lập kế hoạch kiểm thử và truy xuất yêu cầu; test ở trạng thái NOT_RUN | 16/16 | $4.99 |

Ở các bản phát hành trước (CI PRO 0.2.0, các gói trả phí còn lại 0.1.0), tổng 136/136 ca kiểm thử cục bộ giả lập hoặc mock đạt; 8/8 ca chạy mẫu và đối chứng trên bản phân phối độc lập đúng kỳ vọng. Agensi duyệt đăng bán không phải chứng nhận bảo mật hay nghiệm thu kỹ thuật độc lập. Chưa xác minh khả năng chạy trong Agent của khách hàng và tích hợp API công khai thực tế của CI Verifier PRO. Các Skill không tự cấp quyền chạy mã, merge hoặc phát hành. Không phân phối Core hoặc các gói Skill thương mại tại repo này.

**Gói kết hợp:** [BaoXtra Developer Review Toolkit](https://www.agensi.io/bundles/baoxtra-developer-review-toolkit) đã Live trên Agensi ngày 31/12/2026. Thanh toán một lần **$29.99** cho 4 Skill Early Access độc lập (giá mua lẻ $39.96; tiết kiệm $9.97, khoảng 25%). Ba Skill Lite miễn phí được ghim trong mục Start here của gian hàng. Đây là gói mua chung, không phải pipeline điều phối tích hợp đã được kiểm thử.

## Sản phẩm đang thử nghiệm

### BaoXtra CI Verifier Lite V1.0.2

Skill chỉ đọc, hỗ trợ đối chiếu metadata GitHub Actions với chính sách đã xác định trước: commit, run và lần chạy, job, bước kiểm thử bắt buộc, artifact. Thiếu hoặc không nhất quán thì BLOCKED; không tự merge, triển khai, chạy lại workflow hay giao dịch.

| Tiêu chí | Trạng thái |
| --- | --- |
| Kiểm thử cục bộ trên dữ liệu giả lập (bản 1.0.0) | 33/33 đạt |
| Demo metadata CI thực tế, chỉ đọc (bản 1.0.0) | Đã thử một run nội bộ |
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
| <img src="assets/brand/skills.png" width="32" alt=""> AI Skills | Phân phối Skill độc lập được lựa chọn (3 Lite miễn phí và 4 Early Access trả phí đã Live; mở rộng theo lộ trình) |

## Nguyên tắc

- Thiếu bằng chứng → không kết luận đạt.
- Phạm vi read-only; con người quyết định.
- Mỗi Skill có phạm vi và phiên bản rõ ràng.
- Không đưa mã nguồn lõi, log nội bộ hoặc thông tin truy cập vào kho giới thiệu này.

Repository chỉ chứa tài liệu giới thiệu và ảnh thương hiệu công khai. Không phải bản phân phối mã nguồn hoặc Skill thương mại.
