# TidiDcad V129 — reviewed approvals và lifecycle V2

Ngày 06/12/2026 UTC+7. Baseline V128 SHA-256 006fc5951f0148e77e0ffa2e1c0dd8628e90f454ff18cf80e9312aa09103d990 đã xác minh. Bản nguồn phát triển, chưa hoàn thành toàn bộ phạm vi.

## Triển khai
- D37: tạo và ký phê duyệt Runtime bằng danh tính quản trị gốc sau xác nhận nghiệm thu độc lập của con người. Revalidate hồ sơ, đủ 7 quan sát, bind hash preview, ký và tự xác minh chữ ký; không ghi đè. Công bố Gate vẫn là thao tác riêng.
- D39: tương tự cho phê duyệt Add-in, giữ kích hoạt riêng; khôi phục thế hệ Add-in đã phê duyệt bằng generation mới nếu context hiện hành vẫn hợp lệ.
- Suspend/Resume V2: root-signed append-only hash chain theo Target/ToolId; resolver chung chặn phát hành mới khi Suspend; kích hoạt bản khác không tự bỏ Suspend. Không thu hồi License offline đã cấp, không bảo đảm chống rollback toàn bộ kho bởi admin có quyền ghi.
- Tab 2/5: chọn Runtime đúng nền tảng, giữ tuyến V1. Không đổi Gate DLL, Licensecc, khóa hiện hành hoặc schema.
- Xác nhận nghiệm thu độc lập là trách nhiệm người quản trị gốc; không phải chứng minh độc lập tự động. Không có phê duyệt thực tế được cấp trong môi trường phát triển.

## QA
| Hạng mục | Kết quả |
|---|---|
| Baseline V128 | PASS CRC và manifest |
| Portable mới | 32/32 mỗi GCC và Clang |
| Hồi quy | 1077/1077 mỗi GCC và Clang |
| Native payload | 333/333 |
| RootPaths và PS embedded | 16/16 và 5/5 |
| ZIP CRC/member bytes | PASS 1633 tệp |
| Windows MSVC, Setup, UI, PowerShell 5.1, PFX, Authenticode, transaction | NotVerified |
| CAD SDK, APPLOAD, Runtime, Graphifyy | NotVerified |

## Đối chiếu nguồn 57 hạng mục
57 dòng đối chiếu, 54 anchor tìm thấy. 17 SOURCE_PRESENT; 4 SOURCE_CHANGED; 15 PARTIAL; 9 SOURCE_LOCATED; 4 QA_OPEN; 5 OPEN; 3 POLICY_OPEN. Đây là source index, không phải nghiệm thu đủ 57 mục. Mọi acceptance hiện tại chưa được xác minh.
- OPEN: R002 Tab 2 độc lập, R036/R037 mở/xuất nguồn Gate, R056/R057 backup/restore tất cả danh tính Add-in.
- POLICY_OPEN: R015 Feature ID reuse với License offline cũ; R094/R118 nhận diện và bằng chứng Host thực.
- Các mục partial gồm lịch sử/khôi phục Gate, lựa chọn trùng lô, xóa nguồn V2, retirement cross-platform, arbitrary targets, attestation Runtime và UI lịch sử V2 đầy đủ. Không tự đổi chính sách khóa hoặc cấp phép để đóng các mục này.

ZIP TidiDcad-System-V129.zip SHA-256 c6cde8bd6938a22aa64680e8696b3318ba7d7ca3644cd332e05a31e163f49070, 5347822 byte. 12 file baseline sửa, 1581 giữ nguyên, không xóa. QA-V129 chứa index, diff, portable logs và fixture Windows chưa chạy. Không có Setup.exe build sẵn. Chỉ metadata trên GitHub, không upload source, khóa, hồ sơ nội bộ. Chưa đạt mục tiêu hoàn thiện toàn bộ nguồn trước nghiệm thu.

[V128](TidiDcad-V128.md) · [V127](TidiDcad-V127.md) · [Nghiệm thu V119](TidiDcad-V119.md).
