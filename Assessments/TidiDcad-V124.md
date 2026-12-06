# TidiDcad V124 — quản lý phiên Runtime QA và bổ sung ca thiếu License

Ngày 06/12/2026 UTC+7. Baseline V123 SHA-256 697ab9687750c87a53fdd962abbff9356403350b826c4921e955b270200aac67 đã đối chiếu archive/manifest. Bản nguồn phát triển, không phải nghiệm thu production.

## Phạm vi triển khai
- Tab 3 / Mở kho Gate: chuẩn bị phiên Runtime, khởi động CAD kiểm thử, kiểm tra báo cáo, xác minh phê duyệt đã ký. GUI và CLI dùng chung backend, embedded script kiểm tra đồng nhất; không tự APPLOAD, đổi trusted paths/profile hay đóng CAD.
- Probe V2: ALLOW, FEATURE_NOT_GRANTED, thiếu License trong thư mục QA rỗng riêng (FILE_UNREADABLE status 1), repeat ALLOW. Ràng buộc PID khởi động, challenge, báo cáo và các đầu vào đã xác minh. V1 vẫn đọc được với phạm vi ba quan sát; không coi là V2. CAD chuyển sang PID khác sẽ bị từ chối ở V2.
- Giữ nguyên Gate DLL, Licensecc, khóa, Integration, D39 signing, D37 external approval/publication và dữ liệu cũ. Không cấp phê duyệt production từ báo cáo unsigned. Các marker/PID/report vẫn không phải cryptographic attestation.
- Chưa đủ ma trận Runtime thực tế: sai máy, hết hạn, sửa đổi, gián đoạn và hồi quy; chưa có quy trình độc lập được nghiệm thu và issuer cấp chữ ký phê duyệt. D37 vẫn partial. Kế hoạch V124–V127 là dự kiến, không gán hoàn thành.

## QA thực hiện
| Hạng mục | Kết quả |
|---|---|
| V123 baseline ZIP / manifest | PASS |
| GUI request / V2 observation contract | 53/53 mỗi GCC và Clang |
| Runtime report V1 | 20/20 mỗi GCC và Clang |
| D38/D39 | 319/319 mỗi GCC và Clang |
| Integration V1 | 131/131 mỗi GCC và Clang |
| Gate Add-in contract | 30/30 mỗi GCC và Clang |
| Publication request | 33/33 mỗi GCC và Clang |
| CMake | 20/20 |
| Native pack, root paths | 330/330, 16/16 |
| ZIP CRC, SHA-256 manifest | PASS 1469 tệp |
| Windows MSVC/Setup/UI/PowerShell và giao dịch thực | NotVerified |
| CAD SDK/APPLOAD/Runtime, Graphifyy, production approval | NotVerified |

Tổng 586 ca C++ mỗi compiler. Initial GCC -Werror phát hiện indentation; sửa và chạy lại. Hồ sơ QA-V124 chứa matrix, diff, log và manual data flow. 14 file sửa và 2 file nguồn thêm, không sửa source Gate/Licensecc/Integration. Chỉ bàn giao ZIP nguồn qua ChatGPT, không có Setup.exe dựng sẵn, không upload source/keys/log nội bộ lên GitHub. SHA-256 TidiDcad-System-V124.zip: 31f3cebdf40a7f479f5717209eae1005eed4c4bc0d732744c5c0480f15f1bf6c.

Tiếp theo: hoàn thiện full Runtime matrix và quy trình cấp approval độc lập trước khi công bố production; V125 có thể phát triển hợp đồng Integration chính thức chỉ tiêu thụ Gate đã được phê duyệt, không nới điều kiện để bỏ qua D37. V126 ký hàng loạt/phát hành, V127 review và nghiệm thu tích hợp vẫn là kế hoạch.

[V123](TidiDcad-V123.md) · [V122](TidiDcad-V122.md) · [V119 acceptance](TidiDcad-V119.md).
