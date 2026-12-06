# TidiDcad V130 — triển khai năm mục OPEN của V129

Ngày 06/12/2026 UTC+7. Baseline V129 SHA-256 c6cde8bd6938a22aa64680e8696b3318ba7d7ca3644cd332e05a31e163f49070; CRC và 1632 digest xác minh. Bản nguồn phát triển, chưa nghiệm thu production.

## Phạm vi
- R002: Tab 2 khởi tạo độc lập, dùng chung DB khi Tab 5 mở sau; CRUD không yêu cầu License suite đầy đủ. Cấp phép/xuất ZIP vẫn kiểm tra readiness. Giữ schema, khóa và License; cho phép tạo DB khách hàng sớm hơn theo mục tiêu R002.
- R036/R037: mở bản làm việc Gate riêng và xuất ZIP nguồn xác minh từ cache Setup V130; allowlist 14 file nguồn, 4 file công khai sinh thêm. Không đưa khóa/SDK/dữ liệu khách hàng vào ZIP. Build.cmd cần dependency offline đã duyệt; không ký hoặc công bố kết quả build độc lập.
- R056/R057: gói sao lưu Add-in riêng, danh tính legacy và 27 target đã hỗ trợ, chỉ các danh tính được thiết lập. PFX giữ mã hóa gốc, root ký gói; restore sau khi khôi phục đúng root, kiểm chữ ký/trust/role, không ghi đè PFX hiện hữu khác nội dung. Tái sử dụng journal và khóa giao dịch chung với allowlist cố định; không hạ phiên bản khi giao dịch đang dở. Chữ ký archive không chứng minh mật khẩu từng PFX còn đúng; cần kiểm tra riêng sau khôi phục.
- Giữ Gate DLL, Licensecc, V1, dữ liệu và các khóa hiện hành. Không thay đổi chính sách Feature ID hoặc xác minh vendor/year. Không thao tác trên kho production.

## QA
| Hạng mục | Kết quả |
|---|---|
| Baseline V129 | PASS CRC + 1632 digest |
| Hồi quy portable | 1109/1109 mỗi GCC và Clang |
| Kiểm tra cấu trúc nguồn | 45/45 |
| Native pack | 333/333 đối chiếu byte |
| Root manifest / 5 nguồn PS nhúng | PASS trong structural checks |
| ZIP CRC, member bytes và manifest | PASS 1673 tệp |
| Win32/MSVC/Setup/PowerShell/backup-restore thực | NotVerified |
| CAD, Graphifyy | NotVerified |

57 item source index: 17 SOURCE_PRESENT, 9 SOURCE_CHANGED, 15 PARTIAL, 9 SOURCE_LOCATED, 4 QA_OPEN, 3 POLICY_OPEN, 0 OPEN cũ. Đây là chỉ mục nguồn, chưa phải nghiệm thu; chỉ 5 mục OPEN của V129 được triển khai thêm, không coi mọi phần partial đã hoàn thành. Windows fixture chưa chạy, không có Setup.exe prebuilt.

13 file baseline sửa, 1620 giữ nguyên, không xóa. ZIP TidiDcad-System-V130.zip SHA-256 eda0dc894b168e12fe44784c52036a7f69cfdb5daa8dbeba6a66e6b6382ee268; 5505623 byte. QA-V130 chứa hồ sơ, ma trận, diff, logs và fixture. ZIP bàn giao qua ChatGPT; chỉ metadata công khai, không upload source, keys, dữ liệu nội bộ.

Tiếp theo: xử lý 15 partial, rà sâu 9 located, giải quyết 3 policy open theo quyết định được duyệt; sau đó nghiệm thu toàn chuỗi. Chưa đạt mục tiêu hoàn thiện toàn bộ nguồn trước khi thử nghiệm.

[V129](TidiDcad-V129.md) · [V128](TidiDcad-V128.md) · [Nghiệm thu V119](TidiDcad-V119.md).
