# TidiDcad V126 — D39 ký lô ứng viên Add-in V2 từ Integration chính thức

Ngày 06/12/2026 (UTC+7). Baseline V125 SHA-256 f1df276fc104bb323156a644105d1a953ef127d19216e955727e9e802bf19d82 đã kiểm tra archive/CRC/manifest. Bản nguồn phát triển **partial V126**, không phải production.

## Đã triển khai mã nguồn
- Tab 4: chọn nền tảng, menu ký lô ứng viên từ Integration V2 chính thức (1–20 file), ký QA riêng, V1 AutoCAD 2022 riêng; chọn các file native chưa ký trong kho Unsigned/DProgram của đúng target. Đối chiếu duy nhất với canonical six-file package, Tool/Feature, tên, hash, Gate chính thức và approval hiện hành; không fallback Pending/QA/V1.
- Backend ký cả lô với một lần xác thực tài khoản Add-in của nền tảng. SQLite chỉ đọc đối chiếu catalog active trước khi ký và trước rename. Giữ khóa đầu vào; ký và xác minh từng thành phẩm, lưu ZIP và biên bản RSA-PSS domain DCAD-PRODUCTION-ADDIN-CANDIDATE-V2, đối chiếu và flush trước khi rename một thư mục batch. Không ghi vào kho V1 hoặc kho QA, không ghi đè lô cũ.
- Lưu tại Platforms/<Target>/Signed/V2/Candidates/Batch-<timestamp>-<guid>/<ToolId>/DProgram (Integration.zip và CandidateSigning.release ở thư mục ToolId). Menu mở kho, xem lịch sử các lô, xác minh từng ứng viên theo context hiện hành. Không kích hoạt/khôi phục/ngừng phát hành V2 từ menu này.
- Tab 2/5: làm rõ route xuất V1 AutoCAD 2022 hiện hành; từ chối xuất V2 thay vì lấy nhầm Gate hoặc Add-in. Chưa triển khai xuất ZIP khách hàng V2.
- Giữ Gate DLL, Licensecc, Integration V1/QA, danh tính và schema. Cách ly ứng viên qua đường dẫn và receipt, không phải bảo đảm cryptographic chống mọi sao chép thủ công. Chữ ký không chứng minh provenance build hoặc Runtime; không cấp approval giả. Giới hạn 20 file/lô, chọn qua file picker, kiểm tra ứng viên cũ chỉ khi context còn đúng. Timeout hiện hành có thể để lại .stage sau gián đoạn; chưa có kiểm thử Windows phục hồi. Kiểm tra catalog trước rename không phải transaction ACID liên DB/file.

## QA
| Hạng mục | Kết quả |
|---|---|
| Baseline V125 | PASS SHA256 CRC manifest |
| Batch request/path/validation contract | 158/158 mỗi GCC và Clang |
| V125 regressions | 798/798 mỗi GCC và Clang |
| SQLite active catalog query thực tế | 8/8 trên Linux; C# wrapper NotVerified |
| Native pack và embedded payload | 332/332 PASS |
| RootPaths manifest, embedded PS | 16/16; exact 5 script sources PASS |
| ZIP CRC/member bytes/manifest | PASS 1529 tệp |
| Windows MSVC, Setup, UI, PowerShell, C# P/Invoke, Authenticode và transaction thực | NotVerified |
| CAD SDK/APPLOAD/Runtime và Graphifyy | NotVerified |
| D37 full Runtime/issuer; Add-in V2 approval/promotion; V2 release Tab 2/5 | Open |

Tổng 956 ca C++ mỗi compiler. 14 file active source/build sửa, 1 thêm; không xóa, giữ historical QA. ZIP nguồn TidiDcad-System-V126.zip SHA-256 df60e9bf073ad1bb3657576837786323125ea5ba55f58ddb17275e451bb2d1c2; 4972905 byte. Hồ sơ QA-V126 bàn giao qua ChatGPT; không có Setup.exe build sẵn. Chỉ metadata trên GitHub; không upload source, log nội bộ, dữ liệu khách hàng hay khóa.

Tiếp theo: V127 cần rà soát các cổng còn thiếu và hoàn thiện luồng phê duyệt độc lập D37 + nghiệm thu/kích hoạt Add-in V2 trước khi triển khai xuất ZIP theo nền tảng, sau đó QA liên kết toàn hệ thống. Không đánh dấu V126 hoàn thành hoặc chuyển PASS portable/V119 thành nghiệm thu production.

[V125](TidiDcad-V125.md) · [V124](TidiDcad-V124.md) · [V119 acceptance](TidiDcad-V119.md).
