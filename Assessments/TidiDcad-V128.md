# TidiDcad V128 — kết nối D37/D39 và dịch vụ xuất ZIP V2

Ngày 06/12/2026 (UTC+7). Baseline V127 SHA-256 1e7b576970b708beeb27c8d1d6da2924aa70e3739c3dfea5a09caf86cbb05d62, CRC và manifest đã xác minh. Bản nguồn phát triển, chưa nghiệm thu production.

## Phạm vi
- D37 Tab 3: tạo RuntimeApproval.request chưa ký từ phiên Runtime đủ bảy quan sát, đối chiếu lại đầu vào/preflight; tiếp nhận phê duyệt bên ngoài bằng tuyến công bố đã có. Không cấp chữ ký phê duyệt, không coi quan sát unsigned là nghiệm thu độc lập.
- D39 Tab 4: tạo hồ sơ đề nghị kích hoạt từ ứng viên đã ký; kiểm tra Integration, catalog, receipt, Authenticode và evidence. Tiếp nhận chữ ký quản trị gốc độc lập qua domain DCAD-PRODUCTION-ADDIN-ACTIVATION-V1, xác nhận hash phê duyệt, lưu phiên bản bất biến tại Platforms/<Target>/Signed/V2/Active/<ToolId>/Published-<12 digits>. Không fallback sang bản cũ nếu phiên bản hiện hành sai. Giữ lịch sử, chưa có đầy đủ nghiệp vụ ngừng/khôi phục V2.
- Tab 2/5 dùng chung tuyến xuất ZIP V2: đúng nền tảng, License/máy/Feature, Gate D37 và Add-in V2 đã kích hoạt; recheck catalog và context, hash Gate/Add-in/License trong ZIP, manifest và journal. Một ZIP mỗi máy, giữ nguyên tuyến V1 AutoCAD 2022 và schema. Runtime chuẩn theo platform, yêu cầu danh sách phụ thuộc mỗi ToolId; chưa có attestation độc lập cho mọi file Runtime. Giới hạn encoded command hiện hành; lô quá lớn từ chối.
- Quyết định thiết kế: domain và kho Active mới để tách ứng viên khỏi bản chính thức. Chữ ký bên ngoài chỉ chứng minh ủy quyền ràng buộc evidence, không chứng minh tự thân rằng CAD đã được thử thật. Không cung cấp issuer cho đến khi đủ điều kiện nghiệm thu độc lập. Không đổi Gate DLL, Licensecc, khóa và dữ liệu hiện hành.

## QA nguồn cuối
| Hạng mục | Kết quả |
|---|---|
| Baseline V127 | PASS CRC và manifest |
| Portable mới | 63/63 mỗi GCC và Clang |
| Hồi quy V127 | 1014/1014 mỗi GCC và Clang |
| Native pack và payload | 333/333 byte-match |
| 5 script nhúng | 5/5 byte-match |
| ZIP CRC/member bytes/manifest | PASS 1593 tệp |
| Win32/MSVC/Setup/UI/PowerShell, ký thực và giao dịch ZIP | NotVerified |
| CAD SDK/APPLOAD/Runtime, Graphifyy | NotVerified |
| Issuer, độc lập nghiệm thu, đầy đủ vòng đời V2 và rà đủ 57 mục | Open |

Tổng 1077 ca C++ mỗi compiler. Sửa 16 file, thêm một header nguồn, giữ nguyên 1546 file baseline, không xóa. QA-V128 gồm ma trận luồng nguồn, diff, log và hướng dẫn nghiệm thu Windows/CAD. ZIP TidiDcad-System-V128.zip SHA-256 006fc5951f0148e77e0ffa2e1c0dd8628e90f454ff18cf80e9312aa09103d990; 5222417 byte; bàn giao ChatGPT, không Setup.exe build sẵn. Chỉ metadata GitHub, không upload source, keys, evidence hoặc dữ liệu nội bộ.

Tiếp theo: nghiệm thu tích hợp trên môi trường Windows/CAD độc lập; hoàn thiện quy trình cấp approval theo chính sách được duyệt, vòng đời Add-in V2 và rà đủ 57 hạng mục. Không coi V128 là bản production hoặc chuyển PASS portable thành PASS Runtime.

[V127](TidiDcad-V127.md) · [V126](TidiDcad-V126.md) · [Nghiệm thu V119](TidiDcad-V119.md).
