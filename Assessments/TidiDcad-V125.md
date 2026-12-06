# TidiDcad V125 — D38 Integration V2 từ Gate chính thức

Ngày 06/12/2026 (UTC+7). Baseline V124 SHA-256 31f3cebdf40a7f479f5717209eae1005eed4c4bc0d732744c5c0480f15f1bf6c, đã xác minh ZIP CRC và manifest. Source candidate, không phải production.

## Phạm vi
- Tab 3 thêm lựa chọn Integration V2 chính thức. D37 resolver xác minh bản Gate đã công bố mới nhất của nền tảng, cặp chữ ký, danh tính hiện hành và chữ ký phê duyệt gốc bên ngoài. Không fallback Pending, QA, V1 hoặc nền tảng khác.
- Xuất sáu file vào Platforms/<Target>/Integration/<ToolId>/V2/<ToolName>-Integration.zip; RSA-PSS domain DCAD-INTEGRATION-V2-PRODUCTION riêng. Ràng buộc Target ID/key, generation, Host/Gate/release, root/Gate/Add-in identities, report/approval hashes, Tool/Features và nội dung sáu file.
- Xác nhận ghi đè, recheck snapshot/trust/record/hash, kiểm tra canonical package và chữ ký, dùng giao dịch ZIP hiện hành. Kiểm tra ZIP chính thức đối chiếu đủ sáu file với mẫu nguồn và catalog hiện hành. Không coi chữ ký hợp lệ là đủ nếu nội dung không canonical.
- Client pin đúng Host/DLL/release: thay đổi CAD patch hoặc Gate cần xuất/build lại. ReleaseApproved=false vì chưa phê duyệt Add-in/phát hành khách hàng. GateApproval=RootSignatureVerified chỉ nói về chữ ký phê duyệt D37 đã có, không chứng minh Runtime thực tế.
- Giữ V1, QA, Gate DLL, Licensecc, khóa, Runtime Probe. Không cấp approval mới, chưa có D39 production consumer hoặc phát hành Tab 5. Nếu chưa có D37 publication hợp lệ, không xuất official ZIP.

## QA
| Hạng mục | Kết quả |
|---|---|
| Baseline V124 | PASS hash CRC manifest |
| 27 cấu hình / official contract / RSA-PSS / lỗi và tampering | 212/212 mỗi GCC và Clang |
| Hồi quy V124 Runtime request | 53/53 mỗi compiler |
| V1 report | 20/20 |
| D38/D39 QA | 319/319 |
| V1 Integration | 131/131 |
| Gate Add-in contract | 30/30 |
| Publication request | 33/33 |
| Tổng | 798/798 mỗi GCC và Clang |
| Native pack / root manifest / embedded Integration | 331/331, 16/16, 7/7 |
| ZIP CRC và member manifest | PASS 1497 tệp |
| Windows MSVC/Setup/UI, PowerShell 5.1, ký và giao dịch thật, CAD SDK/Runtime | NotVerified |
| Graphifyy STD-19, full qualified Runtime và approval issuer | NotVerified / chưa hoàn thiện |

13 file sửa, một header nguồn thêm. Review bổ sung đối chiếu đủ sáu file canonical, năm ca signed-but-noncanonical, chạy lại regression trên nguồn cuối. QA-V125 gồm diff, matrix, manual flow, log, kế hoạch Windows. ZIP nguồn TidiDcad-System-V125.zip bàn giao qua ChatGPT, không Setup.exe build sẵn. SHA-256 f1df276fc104bb323156a644105d1a953ef127d19216e955727e9e802bf19d82. Chỉ metadata công khai, không source/keys/dữ liệu nội bộ.

Tiếp theo V126: tích hợp consumer Integration chính thức vào ký Add-in hàng loạt, phiên bản và xuất ZIP đúng nền tảng; không bỏ điều kiện D37. V127 review toàn hệ thống. D37 full Runtime/issuer còn mở, không chuyển trạng thái portable thành nghiệm thu Windows/CAD/production.

[V124](TidiDcad-V124.md) · [V123](TidiDcad-V123.md) · [V119 acceptance](TidiDcad-V119.md).
