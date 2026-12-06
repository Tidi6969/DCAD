# TidiDcad V127 — mở rộng kiểm thử Runtime, partial source candidate

Ngày 06/12/2026 UTC+7. Baseline V126 SHA-256 df60e9bf073ad1bb3657576837786323125ea5ba55f58ddb17275e451bb2d1c2, CRC và 1528 digest được liệt kê PASS. V127 chưa hoàn thành toàn bộ kế hoạch, không phải production.

## Đã triển khai
- Tab 3: lựa chọn chế độ mở rộng phiên Runtime, thêm hai License QA hợp lệ được cấp riêng (sai máy và hết hạn); tạo bản sao sai chữ ký trong vùng QA, không chỉnh file nguồn hay đồng hồ hệ thống.
- Session V2 và Observation V3 ràng buộc SHA-256 của ba fixture bổ sung; bảy quan sát gồm ALLOW, thiếu Feature, thiếu License, sai máy, hết hạn, sai chữ ký, repeat ALLOW. Yêu cầu đúng mã và nguyên nhân từ chối theo nguồn Gate/Licensecc; không chấp nhận V1/V2 báo cáo thay cho phiên mở rộng. Giữ chế độ cơ bản và hồ sơ cũ.
- Thêm header D37RuntimeRequest vào compile cache fingerprint. Giữ Gate DLL, Licensecc, khóa, dữ liệu, schema, luồng V1, Integration và candidate signing. Không cấp approval từ báo cáo unsigned.
- Rà soát thủ công các điểm liên kết quan trọng của 5 tab; chưa phải rà đủ ma trận 57 mục, Graphifyy chưa chạy. Chưa có issuer phê duyệt độc lập, kích hoạt Add-in V2, xuất ZIP khách hàng V2.

## QA
| Hạng mục | Kết quả |
|---|---|
| V126 baseline | PASS SHA256 CRC, 1528 listed digests |
| Portable new contract | 58/58 mỗi GCC và Clang |
| Regression V126 | 956/956 mỗi GCC và Clang |
| SQLite query | 8/8 Linux |
| Native payload / RootPaths | 332/332 / 16/16; 5 embedded scripts exact |
| ZIP CRC and exact member bytes | PASS 1562 files |
| Windows MSVC/Setup/UI/PowerShell, CAD SDK/APPLOAD/Runtime | NotVerified |
| Graphifyy | NotVerified |
| Full Runtime qualification, production approval and activation/export | Open |

17 file thay đổi, 1512 file baseline giữ nguyên, không xóa file. ZIP nguồn TidiDcad-System-V127.zip SHA-256 1e7b576970b708beeb27c8d1d6da2924aa70e3739c3dfea5a09caf86cbb05d62, 5131102 byte, bàn giao trong ChatGPT; không có Setup.exe build sẵn. Chỉ metadata GitHub, không đưa source, private key, log hoặc QA License lên kho công khai.

Tiếp theo: cần chốt điều kiện phê duyệt độc lập và hoàn thiện issuer, kích hoạt Add-in theo platform, và dịch vụ phát hành V2 dùng chung Tab 2/5. Không coi 7 quan sát unsigned hoặc portable QA là nghiệm thu production. Không tự gán PASS cho hạng mục còn thiếu. Kế hoạch V127 hoàn chỉnh trước đó chưa đạt.

[V126](TidiDcad-V126.md) · [V125](TidiDcad-V125.md) · [Nghiệm thu V119](TidiDcad-V119.md).
