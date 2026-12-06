# TidiDcad V123 — D37 Runtime QA session / evidence intake

Ngày 06/12/2026 UTC+7. Baseline V122 ngày 06/12, SHA-256 fd70b485af1a80ebb3bfa9cd6223cf92777f8b069ef10c2d8ee6c0060e512a5f, đã đối chiếu archive và manifest. Chủ dự án yêu cầu phát triển tiếp trước nghiệm thu tích hợp.

## Đã triển khai mã nguồn
- RuntimeQaSession.ps1: Prepare / Launch / Review. Xác minh D03, current Gate Pending, CAD Host, D39 signed QA job, Integration ZIP và receipt, đúng hai Feature ID; khóa file nguồn, sao chép đối chiếu hash vào phiên QA riêng, challenge ngẫu nhiên, marker launch riêng, không thay dữ liệu chính thức. Launch phải xác nhận môi trường CAD cô lập; APPLOAD thủ công theo chính sách CAD hiện hành.
- RuntimeQaEvidence.ps1: xác minh format, bindings, time window và ALLOW / exact FEATURE_NOT_GRANTED / repeat ALLOW. Báo cáo luôn là UntrustedObservationNeedsIndependentReview, ReleaseApproved=False. Tùy chọn xác minh chữ ký phê duyệt bên ngoài đã tồn tại qua D37; không cấp approval, không công bố.
- Build RuntimeProbe dùng Client QA đã xuất và đúng output filename, không dùng generic Client V112. Reuse helper xác minh D39, giữ nguyên signing branch, Gate DLL, V1, Licensecc, schema, khóa, GUI và hợp đồng công bố V120.
- Giới hạn: workflow CLI, chưa có GUI mới. Session/marker/report local chưa ký, không phải attestation hoặc chứng minh build provenance; có thể bị giả mạo bởi người có quyền ghi. Chưa có full Runtime negative matrix và qualified approval policy/issuer. Không tự động cấp production từ báo cáo hợp lệ.

## QA thực hiện
| Hạng mục | Kết quả |
|---|---|
| CMake metadata / 3 loại suffix | 20/20 PASS (Linux) |
| Runtime report serialization regression | 20/20 mỗi GCC và Clang |
| D38/D39 regression | 319/319 mỗi GCC và Clang |
| Integration V1 regression | 131/131 mỗi GCC và Clang |
| Gate Add-in contract regression | 30/30 mỗi GCC và Clang |
| Publication request regression | 33/33 mỗi GCC và Clang |
| Native payload / RootPaths | 328/328 / 16/16 PASS |
| ZIP CRC và manifest | PASS, 1440 tệp |
| PowerShell mới, giao dịch Windows, Authenticode, MSVC/Setup/UI | NotVerified |
| SDK build / APPLOAD / CAD Runtime từng nền tảng, Graphifyy | NotVerified |
| Chính sách nghiệm thu đầy đủ và cấp phê duyệt production | Chưa hoàn thiện |

Tổng 533 ca hồi quy C++ trên mỗi compiler; không suy thành PASS của PowerShell hoặc CAD. Hồ sơ và manual flow trong QA-V123. ZIP nguồn TidiDcad-System-V123.zip SHA-256 697ab9687750c87a53fdd962abbff9356403350b826c4921e955b270200aac67 bàn giao qua ChatGPT, không có Setup.exe build sẵn. Chỉ metadata công khai; không upload source, khóa hoặc QA license.

Tiếp theo: hoàn thiện bộ kiểm thử Runtime âm, quy trình phê duyệt độc lập và tích hợp GUI; cấp approval chỉ sau đủ điều kiện thực tế. Production Integration, ký hàng loạt và phát hành vẫn mở. Không chuyển các PASS portable hoặc nghiệm thu V119 sang nghiệm thu V123.

[Lịch sử V122](TidiDcad-V122.md) · [V121](TidiDcad-V121.md) · [V120](TidiDcad-V120.md) · [Nghiệm thu V119](TidiDcad-V119.md).
