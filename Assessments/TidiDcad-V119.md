# TidiDcad V119 — Nhật ký nghiệm thu chức năng

Ngày ghi nhận: 04/12/2026 (UTC+7).
Trạng thái: **Đang nghiệm thu từng chức năng; chưa duyệt production.**
Nguồn: phản hồi kiểm thử của chủ dự án trong ChatGPT. V117 là bản được báo Build OK; V118 sửa chọn CMake; V119 bổ sung Build Gate chung từ giao diện. Kết quả cũ không tự động coi là hồi quy đã chạy lại trên V119. ZIP/source chưa xác minh trên GitHub.

## Ma trận nghiệm thu
PASS = chủ dự án xác nhận đạt trong phạm vi ca thử ghi dưới đây (UserReported). Không đồng nghĩa chứng cứ độc lập hoặc CAD Runtime đã đạt.

| Mã | Nội dung | Phiên bản thử | Trạng thái |
|---|---|---|---|
| QA01 | Build/cập nhật | V117; cập nhật V118/V119 theo phản hồi | Build V117 UserReported PASS; các ca bảo toàn dữ liệu riêng chưa xác nhận đầy đủ |
| QA02.1 | Đủ 27 nền tảng | V117 | Chưa có xác nhận riêng rõ ràng |
| QA02.2 | Chọn nền tảng | V117 | PASS |
| QA02.3 | Thông tin nền tảng thay đổi đúng | V117 | PASS |
| QA02.4 | Bố cục hộp thoại | V117 | PASS |
| QA03.1 | Sửa tên hiển thị | V117 | PASS |
| QA03.2 | Chọn SDK đúng | V117 | PASS |
| QA03.3 | Từ chối SDK sai phiên bản | V117 | PASS |
| QA03.4 | Nhận diện nền tảng từ thư mục | V117 | PASS — nhận diện trước lưu, chưa xác nhận tạo bản ghi mới |
| QA03.5 | Từ chối đăng ký trùng | V117 | PASS |
| QA03.6 | Dữ liệu lưu qua lần mở lại | V117 | PASS |
| QA03.7 | Thông tin kỹ thuật | V117 | PASS |
| QA03.8 | Xuất PlatformInfo.json | V117 | PASS |
| QA04.1 | Kho Signed/Pending AutoCAD 2025 | V117 | PASS |
| QA04.2 | Kho Signed/Pending AutoCAD 2022 | V117 | PASS — kiểm tra đường dẫn |
| QA04.3 | Kho Signed/Pending GstarCAD 2027 | V117 | PASS |
| QA04.4 | Mở kho chưa ký/đã ký AutoCAD 2025 | V117 | PASS |
| QA04.5 | Đổi tên hiển thị không đổi kho | V117 | Chủ dự án báo “oke kiểm tiếp”; xác nhận theo ngữ cảnh |
| QA05.1 | Kiểm tra quản trị gốc | V117 | PASS |
| QA05.2 | Sai mật khẩu quản trị gốc | V117 | PASS |
| QA05.3 | Quản trị gốc độc lập với CAD | V117 | PASS |
| QA05.4 | Bảo vệ thiết lập khóa gốc trên giao diện | V117 | PASS |
| QA05.5 | Hộp thoại đổi mật khẩu | V117 | PASS giao diện; chưa đổi thật |
| QA05.6 | Mật khẩu cũ sau đổi | V117 | Deferred |
| QA06.1 | Thiết lập Gate AutoCAD 2025 | V117 | PASS |
| QA06.2 | Kiểm tra Gate AutoCAD 2025 | V117 | PASS |
| QA06.3 | Sai mật khẩu Gate AutoCAD 2025 | V117 | PASS |
| QA06.1b | Thiết lập Gate riêng AutoCAD 2022 | V117 | PASS |
| QA07.1 | Thiết lập Add-in AutoCAD 2025 | V117 | PASS |
| QA07.2 | Kiểm tra Add-in AutoCAD 2025 | V117 | PASS |
| QA07.3 | Sai mật khẩu Add-in AutoCAD 2025 | V117 | PASS |
| QA08.1 | Tạo file sao lưu Gate | V117 | PASS |
| QA08.2 | Từ chối sao lưu trong root | V117 | PASS |
| QA08.3 | Sao lưu lại không ghi đè | V117 | PASS |
| QA08.4 | Khôi phục trên môi trường QA | V117 | PASS |
| QA08.5 | Từ chối mật khẩu sai khi khôi phục | V117 | PASS |
| QA08.6 | Bảo vệ khóa khi xung đột | V117 | PASS |
| QA08.7 | Khôi phục sao lưu V1 | V117 | PASS |
| QA08.8 | Sao lưu quản trị gốc và Gate 2022/2025 | V117 | PASS — đã xem 3 bản ghi và KeyId khác nhau; chưa xác minh chữ ký gói và khôi phục đồng thời từ chính gói này |
| QA09.1 | Kiểm tra Gate chung trước build | V117 | Missing — trạng thái ban đầu |
| QA09.2 | Build Gate chung không dùng CAD SDK | V118 | PASS sau lỗi chọn CMake và khóa giao dịch; log build/crypto smoke Windows đạt |
| QA09.3 | Nhận diện Gate chung | V118 | PASS |
| QA09.4 | Kho Gate chung đủ DLL và BuildInfo | V118 | PASS |
| QA09.5 | Cùng Gate chung giữa CAD 2022/2025 | V118 | PASS |
| QA09.6 | Build lại giữ lịch sử | V118 | PASS |
| QA09.7 | Build trực tiếp từ giao diện | V119 | PASS |
| QA09.8 | Lịch sử Build từ giao diện | V119 | PASS |
| QA10.2 | Ký Gate AutoCAD 2025 | V119 | PASS — hồ sơ trước ký và ký Pending |
| QA10.2b | Kiểm tra đầu ra Gate 2025 | V119 | PASS — đủ 3 file |
| QA11.1 | Xác minh chữ ký Gate 2025 | V119 | PASS |
| QA11.2 | Tiền kiểm yêu cầu Host EXE | V119 | PASS |
| QA11.3 | Tiền kiểm với Host đúng | V119 | PASS |
| QA11.4 | Từ chối Host sai | V119 | PASS |
| QA11.5 | DLL thay đổi bị từ chối | V119 | PASS theo xác nhận người dùng — gọi hàm xác minh trên bản sao QA, không qua GUI; log kết quả chi tiết chưa cung cấp |
| QA12.1 | Kho Gate chính thức AutoCAD 2025 | V119 | PASS — chủ dự án xác nhận Signed vẫn rỗng sau ký Pending; chưa công bố Gate V2 |
| QA12.2 | Bảo toàn Gate Pending AutoCAD 2025 | V119 | PASS — chủ dự án xác nhận đúng kho và đủ 3 file sau kiểm tra chữ ký/Host; chưa công bố |
| QA12.3 | Mở lịch sử Gate AutoCAD 2025 | V119 | PASS — chủ dự án xác nhận đúng kho History; chưa kiểm tra nghiệp vụ lưu lịch sử V2 |
| QA12.4 | Bảo toàn lịch sử Gate V1 AutoCAD 2022 | V119 | PASS — chủ dự án xác nhận đạt khi kiểm tra chỉ đọc; chưa có kiểm kê hash độc lập hoặc thử lưu lịch sử mới |
| QA12.5 | Lưu lịch sử khi ký lại Gate V1 | V119 | Deferred — chủ dự án tạm hoãn để bảo toàn Gate hiện hành; chưa kiểm thử giao dịch trên môi trường độc lập |
| QA07.1b | Kiểm tra tồn tại danh tính Add-in riêng AutoCAD 2022 | V119 | Existing — chủ dự án xác nhận đã có danh tính; chưa kiểm tra xác thực khóa, không tạo lại |
| QA07.2b | Kiểm tra khóa ký Add-in riêng AutoCAD 2022 | V119 | PASS — chủ dự án xác nhận các thao tác quản lý danh tính tương tự đã thử OK; không tạo lại khóa. Không suy rộng sang ký Gate, Runtime hoặc các ca âm chưa xác nhận riêng. |
| QA10.1 | Ký Gate V2 AutoCAD 2022 | V119 | PASS — chủ dự án xác nhận ký vào Pending bằng Gate chung và bảo toàn Gate V1 hiện hành; chưa công bố V2, chưa thử CAD Runtime |

## Cổng còn mở
- QA10: ký Gate V2 GstarCAD 2027, so sánh DLL/hash giữa bản ký, kiểm tra hủy, sai mật khẩu và hồ sơ chéo nền tảng còn chưa xác nhận.
- QA12: lịch sử Gate từng nền tảng và các ca V1 còn chưa xác nhận đầy đủ.
- QA13/QA14: công bố Gate V2, ký phê duyệt bằng chứng và CAD Runtime chưa nghiệm thu toàn chuỗi; Gate 2025 đang Pending, không coi là chính thức.
- QA15/QA16: Integration V2, ký Add-in/phát hành đa nền tảng và hồi quy đầy đủ 5 tab còn mở.
- Graphifyy, QA hồi quy toàn bộ V119, production: NotVerified. Cảnh báo macro C4005 trong build Gate cần rà soát.
- Không ghi khóa, mật khẩu, file sao lưu, hash nhận dạng cụ thể hoặc log nội bộ vào kho công khai.

## Quy trình cập nhật
Mỗi lần chủ dự án báo PASS, cập nhật đúng mã QA, phiên bản, phạm vi, nguồn xác nhận và giới hạn còn tồn tại trong hồ sơ này trước khi chuyển bài tiếp. Không đánh dấu hoàn thành toàn phân hệ chỉ từ ca riêng lẻ. Giữ lịch sử V100 và các mốc cũ; không sửa code hay tăng version chỉ để cập nhật nghiệm thu.

Mốc tiếp theo: QA10.4 — đối chiếu SHA-256 DLL của hai bản Gate V2 đã ký cho AutoCAD 2022 và 2025; cùng nguồn Build phải có hash giống nhau. QA12.5 tạm hoãn; QA13/QA14 chưa đủ công cụ nghiệm thu toàn chuỗi.
