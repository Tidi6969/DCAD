# TidiDcad V122 — Ký Add-in V2 phục vụ Runtime QA

Ngày 05/12/2026 UTC+7. Baseline V121. Bản nguồn phát triển theo quyết định tiếp tục triển khai trước nghiệm thu tích hợp; không chuyển PASS các phiên bản trước thành nghiệm thu V122.

## Phạm vi
- Tab 4: thêm Ký Add-in kiểm thử V2. Chọn ZIP Integration V2 QA và Add-in chưa ký, xác minh chữ ký/hợp đồng, ToolId, Feature hiện hành, nền tảng, Gate Pending và định dạng native. Xác thực danh tính Add-in đúng nền tảng.
- Sử dụng tuyến ký Authenticode hiện có với chứng thư riêng từng nền tảng. Kiểm tra lại đầu vào, catalog và chữ ký trước khi công bố thư mục QA mới. Catalog verifier chỉ đọc SQLite. Bảo toàn Gate DLL, khóa, dữ liệu, Integration V1, tuyến phát hành V1.
- Đầu ra riêng: Platforms/<Target>/Integration/<ToolId>/QA/V2/Addin/Signed-<timestamp>-<guid>. Không ghi đè bản cũ hoặc kho chính thức.
- Quyết định tương thích: giữ hợp đồng mô tả chữ ký Authenticode hiện có của Gate V2. Cách ly QA ở quy trình và kho lưu trữ, chưa phân biệt bằng domain chữ ký runtime. Không coi chữ ký QA là đủ điều kiện phát hành production. QaAddinInfo.json là metadata chưa ký, không phải bằng chứng Runtime hay chứng minh provenance build.
- Chưa triển khai ký V2 production hàng loạt, bằng chứng Runtime và phê duyệt D37.

## QA thực hiện
| Hạng mục | Kết quả |
|---|---|
| Baseline V121 | PASS xác minh SHA-256 và manifest |
| Portable D38 + ký Add-in | 244/244 GCC, 244/244 Clang (175 cũ + 69 mới) |
| Integration V1 regression | 131/131 GCC và Clang |
| SQLite readonly | 6/6 GCC và Clang |
| Native payload | PASS 325/325 đối chiếu byte |
| RootPaths manifest | PASS 16/16 |
| ZIP CRC, manifest | PASS; 1416 tệp |
| Windows/MSVC, PowerShell, Authenticode, UI, Setup, giao dịch thực tế | NotVerified |
| Graphifyy, CAD Runtime, provenance build | NotVerified |

SHA-256 gói nguồn TidiDcad-System-V122.zip: 032c532c45d849131e64e242c76c0306154a0890f10dc6629653ae13ae21d74c.
ZIP bàn giao qua ChatGPT, không có Setup.exe build sẵn, không phải bản production. Không upload mã nguồn, khóa, dữ liệu khách hàng hay báo cáo nội bộ lên kho công khai.

Tiếp theo V123: phát triển tiếp luồng xác minh bộ Add-in QA, thu nhận/xác minh bằng chứng Runtime đủ điều kiện và phê duyệt D37; sau đó hoàn thiện Integration V2 chính thức, ký Add-in chính thức và phát hành đa nền tảng. Các QA thủ công còn lại tạm hoãn tới nghiệm thu tích hợp.

[Lịch sử V121](TidiDcad-V121.md) · [V120](TidiDcad-V120.md) · [Nghiệm thu V119](TidiDcad-V119.md).


## Bản nguồn V122 bàn giao ngày 06/12/2026 (UTC+7) — bổ sung xác minh Add-in QA

Giữ nguyên biên bản 05/12 ở trên vì có SHA-256 khác. Kết quả dưới đây chỉ áp dụng ZIP mới bàn giao trong lượt 06/12, phát triển trực tiếp từ V121 (không khẳng định kế thừa mọi thay đổi của ZIP V122 ngày 05/12).

- Tab 4: ký/xác minh từng Add-in QA theo nền tảng, kiểm tra Integration V2, Tool/Feature, Host, output, hash và danh tính ký. AutoCAD 2022 giữ V1. Sửa chặn cũ tại Tab 3 khi xuất Integration V2 ngoài 2022.
- Giữ Authenticode, Gate DLL, Licensecc, hợp đồng wire, khóa và schema. Biên bản QA ký RSA-PSS ràng buộc package và hash thành phẩm; lưu cùng Integration.zip tại Platforms/<Target>/Integration/<ToolId>/QA/V2/Signed/Signed-<timestamp>-<guid>/DProgram (biên bản và ZIP ở thư mục job). Không ghi đè job trước.
- Phạm vi ký từng file QA, chưa ký hàng loạt production; biên bản không chứng minh provenance build. Cách ly kho theo quy trình và domain biên bản, không khẳng định Gate ngăn mọi trường hợp sao chép thủ công.
- QA Linux: 319/319 Integration/hợp đồng ký (175 hồi quy D38 + 144 mới), 131/131 Integration V1, 30/30 hợp đồng Gate Add-in, trên mỗi GCC và Clang. Native payload 325/325; RootPaths 16/16; nguồn nhúng Integration 7/7; ZIP CRC và đối chiếu 1412 file PASS.
- Windows MSVC, Setup, UI, PowerShell/C# codec, Authenticode, giao dịch thật, CAD APPLOAD/Runtime và Graphifyy: NotVerified.
- SHA-256 ZIP TidiDcad-System-V122.zip ngày 06/12: fd70b485af1a80ebb3bfa9cd6223cf92777f8b069ef10c2d8ee6c0060e512a5f. Không có Setup.exe build sẵn, không phải production. Chỉ metadata trên GitHub; source và log nội bộ bàn giao trong ChatGPT.
- Bước tiếp theo: V123 — thu nhận/xác minh bằng chứng Runtime thực tế và phê duyệt D37; không giả lập kết quả. Sau đó Integration chính thức, ký hàng loạt và phát hành. Không chuyển PASS portable thành nghiệm thu Windows/CAD.
