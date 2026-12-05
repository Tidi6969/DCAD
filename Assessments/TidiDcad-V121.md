# TidiDcad V121 — D38 Integration V2 Runtime QA source candidate

Ngày 05/12/2026 UTC+7. Baseline V120. Theo quyết định chủ dự án: phát triển tiếp trước khi nghiệm thu tích hợp; không chuyển các kết quả PASS cũ thành nghiệm thu V121.

## Phạm vi
- Tab 3: chọn nền tảng và Tool/Feature, xuất sáu file Integration V2 dành riêng cho kiểm thử Runtime. AutoCAD 2022 giữ lựa chọn V1. Không thay đổi production V1, khóa hoặc dữ liệu hiện hành.
- Kiểm tra Gate Pending mới nhất và danh tính nền tảng; ký RSA-PSS bằng Gate riêng, domain DCAD-INTEGRATION-V2-QA, xác minh trước khi ghi ZIP. Client kiểm thử ràng buộc Host, định dạng và đúng SHA-256 của Host/Gate/manifest. Lưu riêng Platforms/<Target>/Integration/<ToolId>/QA/V2; không tự công bố Gate hoặc phát hành khách hàng.
- Quyết định thiết kế: xuất QA riêng để tránh phụ thuộc vòng giữa Runtime và Gate chính thức. Production Integration V2 chưa triển khai; cần hoàn thiện ký Add-in V2, bằng chứng Runtime và phê duyệt trước.

## QA thực hiện
| Hạng mục | Kết quả |
|---|---|
| Baseline V120 | PASS đối chiếu SHA-256 |
| Portable D38 | 175/175 GCC, 175/175 Clang |
| Hồi quy Integration V1 | 131/131 GCC, 131/131 Clang |
| 27 cấu trúc target | PASS tạo dữ liệu, không đồng nghĩa tương thích Runtime |
| Nhúng nguồn / manifest | PASS 7/7 và 16/16 |
| Native payload | PASS 324/324 đối chiếu byte |
| Windows MSVC, PowerShell, UI, Setup, giao dịch xuất, Client build | NotVerified |
| CAD Runtime, Graphifyy | NotVerified |
| Ký Add-in V2, bằng chứng Runtime, production Integration V2 | Chưa hoàn thiện |

Gói nguồn TidiDcad-System-V121.zip đã bàn giao trong ChatGPT. SHA-256: bb2e03a52d2c597625fdf872fdaa0a31b4e698521ba4701e2336df50a69390e7. Không có Setup.exe build sẵn; không upload source, khóa hoặc báo cáo nội bộ lên kho công khai. Không phải bản production.

Tiếp theo: V122 — ký Add-in V2 phục vụ Runtime QA, xác minh hợp đồng D38 và chữ ký theo nền tảng; giữ cách ly với kho phát hành. Sau đó hoàn thiện bằng chứng Runtime, D37 phê duyệt, production D38 và luồng phát hành. Các ca Windows/CAD còn lại được hoãn để nghiệm thu tích hợp, không gán PASS.

[Lịch sử V120](TidiDcad-V120.md) · [Nghiệm thu V119](TidiDcad-V119.md).
