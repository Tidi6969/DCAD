# TidiDcad V133 — history filtering and safe refresh

Ngày 06/12/2026 UTC+7. Baseline V132 SHA-256 65cdcf164a7cfeb4338fd08612a48fa874e19b3d153e42e81fe8aa815df82f2d, 1765 digest kiểm đúng. V133 là bản nguồn phát triển, không production; phạm vi toàn hệ thống còn mở.

## Phạm vi thực tế
- R026/R106: sửa giới hạn lọc lịch sử ZIP (V132 chỉ lọc 300 bản ghi chung). V133 đọc snapshot SQLite, phân trang theo ID giảm dần, lấy tối đa 300 bản ghi phù hợp nền tảng theo khách hàng/máy; giữ metadata cũ, không sửa schema, không thay xác minh ZIP. Khi đọc lỗi không giữ dòng cũ có thể thao tác nhầm.
- Đồng bộ phiên bản Setup V133 và producer/consumer build context, canonical/embedded script. 11 file baseline sửa, 1755 giữ nguyên, không xóa. Không thay chính sách License/Gate/Feature, DB hay khóa.
- Yêu cầu chủ dự án 06/12: luôn đọc và tuân thủ quy ước 18/19/22 và các quy ước liên quan; rà logic 100 lần trước bàn giao; tự sửa và retest tối đa 100 lần khi có lỗi theo HARD STOP; tư duy chuyên gia; kiểm toàn chuỗi phụ thuộc trực tiếp/gián tiếp. Ghi đúng số lượt thực hiện, không giả PASS. Yêu cầu được lưu hồ sơ dự án, chưa sửa bộ quy ước chính thức.

## QA
- GCC/Clang: mỗi compiler 1307 phép kiểm mới trên 100 bộ dữ liệu khác nhau, 1352 hồi quy; tổng 2659 mỗi compiler. Không đồng nghĩa 100 lần review độc lập toàn nguồn.
- SQLite 14 ca mới + 10 hồi quy; snapshot, phân trang, cô lập KH/máy, dữ liệu cũ. Native pack 334/334 byte/CRC; root manifest và embedded script đạt đối chiếu tĩnh.
- Windows MSVC/Setup/UI/PowerShell, CAD Build/Load/Runtime, Graphifyy, hiệu năng DB thật và 100 review độc lập: NotVerified. Không có Setup.exe build sẵn.
- ZIP nguồn bàn giao qua ChatGPT: TidiDcad-System-V133.zip, 5873293 byte, SHA-256 d1eddf03b3280f851928a4e440df4a55ba4412303a82efd9470f7f96b749d04a, 1812 tệp, CRC/bytes PASS. Chỉ metadata trên GitHub.

57 mục giữ 17 SOURCE_PRESENT, 15 SOURCE_CHANGED, 9 PARTIAL, 9 SOURCE_LOCATED, 4 QA_OPEN, 3 POLICY_OPEN. 25 mục vẫn mở, không đánh dấu hoàn thành thêm. R075 và các mục root/dynamic Host/identity/backup, ký lô/nguồn và policy vẫn cần xử lý. Hồ sơ V119 giữ nguyên. [V132](TidiDcad-V132.md).

## Điều khoản bổ sung — đề xuất bước phát triển tiếp theo (06/12/2026)
- Cuối mỗi phản hồi liên quan đến phát triển và mỗi lần bàn giao: luôn đề xuất bước kế tiếp theo mục tiêu tổng thể và đồ thị phụ thuộc Graphifyy của đúng baseline (STD-19), nêu ID hạng mục, phụ thuộc trực tiếp/gián tiếp, mục tiêu, tiêu chí QA và phần giữ nguyên. Ưu tiên xử lý nguyên nhân gốc hoặc nút phụ thuộc chặn nhiều hạng mục; không tự mở rộng chính sách chưa duyệt. Khi Graphifyy chưa chạy được, ghi NotVerified, dùng đối chiếu mã nguồn/chỉ mục thủ công và ghi rõ đề xuất tạm thời, không giả lập graph/evidence.
- Đề xuất tạm thời sau V133: V134 tập trung R004 (thống nhất root/resolver), đối chiếu R095, R043, R034, R054/R055 và các consumer ký/phát hành; xác định tác động trước khi sửa. Không tự mở khóa hỗ trợ host chưa xác minh hoặc đổi trust/schema. Trước code, ưu tiên xác minh công cụ Graphifyy theo STD-19. Chưa tạo V134, không thay trạng thái 57 mục.
