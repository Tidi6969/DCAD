# DTSCR V119 — Baseline chuẩn bị nâng cấp XData

Ngày ghi nhận: 19/12/2026.

## 1. Baseline hiện hành của nhánh XData

- Gói nguồn đã bàn giao: `Dtscr-V119.zip` (18/12/2026), 234.954 byte, SHA-256 `a8628b7d915d88694e0399ec35b8a91c2465ff2d1cbb03874e185092c4b4edca`. ZIP CRC PASS trên bản nguồn đang làm việc.
- Chủ dự án xác định bản hiện tại OK để chuẩn bị code tiếp; ghi nhận `UserAcceptedBaseline=YES`. Chưa có bằng chứng build MSVC hay kiểm thử CAD riêng cho gói này: `BuildStatus=NotVerified`, `APPLOAD/RuntimeStatus=NotVerified`.
- Gói hiện lưu trong ChatGPT Library. Chưa xác định kho module DTSCR riêng hoặc ZIP trên GitHub; không chép ZIP vào DCAD.
- Lịch sử SEC-AT đã nhắc DTSCR V121 trong phạm vi kiểm thử bảo mật khác. Không đồng nhất V121 lịch sử với gói V119 xác định bằng SHA trên. Mốc dự kiến cho công việc XData từ baseline này là V120; kiểm tra xung đột số phiên bản trước khi phát hành.
- Giữ nguyên V119, bảo mật, thuật toán, giao diện và dữ liệu đang dùng trong khi chuẩn bị nâng cấp.

## 2. Đầu vào mới do chủ dự án xác định

Áp dụng [STD-12 V1.7](https://github.com/Tidi6969/QuyUoc/blob/main/12_Ghi_doc_XData_va_XRecord.md). Ví dụ minh họa MY_TAG cho MASTER TSCR0:

```lisp
("my_tag"
  (1000 . "NAME")
  (1000 . "3 TSCR0 10.00 25.00 0.000 0.00 0.00 .. U1*0")
  (1000 . "LENGTH")
  (1000 . "(U1)30.00(U2)50.00"))
```

| Trường | Ý nghĩa |
|---|---|
| Tok0 | 3, Standard Part |
| Tok1 | TSCR0 |
| Tok2 | M danh nghĩa |
| Tok3 | L cuối cùng |
| Tok4–Tok7 | Mặc định 0.000 / 0.00 / 0.00 / .. |
| Tok8 | Tấm bắt đầu vẽ, phía đầu bulông; ví dụ U1*0 |
| LENGTH | Các tấm bulông đi qua và chiều dày từng tấm; thứ tự theo hợp đồng cần chốt |

R_TAG chỉ chứa thông tin bổ sung cần dựng lại hình, ví dụ loại lỗ, Depth, Gap, ren phụ, _P và ghi chú theo từng tấm. Không lưu lại M, L, tên/chiều dày tấm đã có trong MY_TAG. Không lưu K/AUTO hoặc hình học có thể tính lại. Đọc Ti.dat và cấu hình hiện hành theo module. Hướng lắp cần xác định được từ Tok8 và danh sách tấm, nếu không phải bổ sung thông tin tối thiểu.

## 3. Chuẩn bị triển khai

- Chốt cú pháp Tok8 cho DIE và ngữ nghĩa số 0 phía sau dấu *; xác định thứ tự LENGTH và cách ghép chi tiết R_TAG với từng tấm, kể cả tấm trùng tên nếu có.
- Hoàn thiện token/phiên bản R_TAG và kiểm toán consumer của MY_TAG. Thiết kế này cụ thể hóa STD-12 theo yêu cầu mới, không tự cập nhật writer legacy hoặc làm mất XData công nghệ.
- Dùng chung model và bộ dựng TOP/SIDE hiện có. Ghi MASTER, kiểm dữ liệu trước commit, đọc lại round-trip, giữ reader legacy; đối chiếu hai hình chiếu và XData lỗ theo STD-12/16/18/19.
- Sau khi hoàn thiện dữ liệu, Drestore dựng tại gốc, preview theo con trỏ và tạo hình khi xác nhận điểm đặt. Chưa phát triển lệnh khôi phục hoặc Jig trong lần ghi nhận này.

Chỉ ghi nhận baseline và chuẩn bị thiết kế. Không tạo bản V120, sửa code, build hoặc gán PASS runtime trong lần cập nhật này.
