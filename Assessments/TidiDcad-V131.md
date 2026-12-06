# TidiDcad V131 — external Gate intake, history and unsigned queue

Ngày 06/12/2026 UTC+7. Baseline V130 SHA-256 eda0dc894b168e12fe44784c52036a7f69cfdb5daa8dbeba6a66e6b6382ee268, CRC và manifest đã xác minh. Bản nguồn phát triển, không phải production.

## Phạm vi
- R039: tiếp nhận Gate build độc lập vào Pending sau kiểm cấu trúc PE x64, báo cáo smoke ràng buộc SHA-256 và root identity, xác nhận/chữ ký quản trị gốc. Không nạp DLL vào quản lý, không tự công bố. Báo cáo là attestation cần review độc lập, không tự chứng minh execution/provenance; runtime chưa nghiệm thu.
- R052/R108: xem tối đa 30 thế hệ gần nhất, xác minh hồ sơ cũ và hiện hành; khôi phục thành thế hệ mới khi đúng CAD EXE và danh tính. Không fallback khi bản hiện hành hỏng, không ghi đè lịch sử. Phải xác minh/xuất lại các Integration và Add-in ràng buộc generation.
- R059: mở kho Active/Candidates V2 đúng target, giữ V1.
- R062: thêm chọn ký ứng viên mới, bỏ qua, chọn từng công cụ hoặc hủy khi trùng ToolId. Full list-based batch UX còn partial.
- R066: kiểm nguồn chưa ký và xác nhận root, chuyển vào Unsigned/Removed có lịch sử thay vì xóa vĩnh viễn. Không thay bản đã ký. V1 2022 có thể dùng chung hàng đợi nguồn. Không bảo đảm chống tác nhân đặc quyền sửa toàn bộ kho ngoài lock.
- Giữ Gate DLL, Licensecc, khóa, dữ liệu, schema và chính sách V1. Không downgrade về bản không hiểu external jobs.

## QA nguồn cuối
| Hạng mục | Kết quả |
|---|---|
| Baseline V130 | PASS CRC và manifest |
| Portable mới | 55/55 mỗi GCC và Clang |
| Portable hồi quy | 1109/1109 mỗi GCC và Clang |
| Tổng portable | 1164 mỗi compiler, exit 0 |
| Kiểm tra cấu trúc | 37/37 |
| Native payload | 333/333 byte-match |
| ZIP CRC/member bytes | PASS 1716 tệp |
| MSVC/Setup/UI/PowerShell/actual external intake/restore/archive | NotVerified |
| CAD Build/Load/Runtime, Graphifyy | NotVerified |

15 file baseline sửa, 1658 giữ nguyên, không xóa. 57-item index: 17 SOURCE_PRESENT, 13 SOURCE_CHANGED, 11 PARTIAL, 9 SOURCE_LOCATED, 4 QA_OPEN, 3 POLICY_OPEN. Sáu mục cập nhật, bốn chuyển SOURCE_CHANGED, hai vẫn partial. Chỉ mục không phải nghiệm thu. Còn đồng bộ retirement giữa nền tảng, dynamic identity/registry, lịch sử ZIP theo nền tảng và các chính sách Feature ID/Host evidence. Chưa hoàn thành đủ 57 mục.

ZIP TidiDcad-System-V131.zip SHA-256 57b2c3f0213f5660105ac7b983c0ee936c5c47bfc758222bbb8cfb0f542d5fcc, 5647835 byte, bàn giao qua ChatGPT; không có Setup.exe build sẵn. QA-V131 có source diff, logs, ma trận, fixture Windows chưa chạy. Chỉ metadata công khai, không upload source, keys hoặc dữ liệu nội bộ.

[V130](TidiDcad-V130.md) · [V129](TidiDcad-V129.md) · [Nghiệm thu V119](TidiDcad-V119.md).
