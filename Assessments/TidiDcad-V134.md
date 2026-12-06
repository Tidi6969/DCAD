# TidiDcad V134 — installed root unification (R004 partial)

Ngày 06/12/2026 UTC+7. Baseline V133 SHA-256 d1eddf03b3280f851928a4e440df4a55ba4412303a82efd9470f7f96b749d04a, 1811 digest đã kiểm đúng. Bản nguồn, không production.

## Thay đổi
- Một khai báo root native Common/InstalledRoot.h cho Catalog, ReleaseSecurity, IntegrationExport, LicenseccManager standalone/embedded; giữ 15 đường dẫn con. GUI PowerShell dùng một root từ Setup, giữ toàn bộ luồng kiểm tra/chữ ký hiện hành. RootPaths manifest 13 mục thay 16, cache C++ đã bao gồm Common header, đồng bộ canonical embedded scripts.
- Kiểm tra toàn manifest trước ghi workspace: path tuyệt đối/traversal/alias dấu chấm/device name, trùng, count sai, thiếu 2 mục root canonical bị chặn; kiểm tra reparse bằng hàm hiện hành khi đọc/ghi. Bổ sung kiểm tra đường dẫn Catalog và log SEC06 trước mở/tạo. Không sửa live data, khóa, schema, hợp đồng V1/V2 hay cấp quyền nền tảng mới.
- Đồng bộ context Setup V134 producer/consumer; không thay phiên bản Gate DLL. 14 file baseline sửa, 1 header mới, không xóa. Giữ nguyên hồ sơ nghiệm thu cũ.
- Mỗi lần sửa code phải cập nhật tiến trình GitHub; luôn đề xuất bước kế tiếp từ mục tiêu và sơ đồ phụ thuộc theo STD-18/19/22. Giữ toàn bộ điều khoản chủ dự án trong V133. Không gán PASS cho Graphifyy chưa chạy.

## QA
| Phạm vi | Kết quả |
|---|---|
| V133 baseline | 1811/1811 digest |
| 100 root datasets | 2964 portable model/static checks |
| Khai báo C++ thật được tách kiểm thử | 1600 static_assert mỗi GCC/Clang |
| V133 hồi quy + catalog/platform registry | 2659 + 102 = 2761 mỗi compiler |
| Tổng C++ mỗi compiler | 4361 |
| SQLite history | 24/24 |
| Native payload / embedded arrays | 335/335 byte/CRC, Setup script và ZIP khớp |
| Windows MSVC/PowerShell/Setup/UI, dữ liệu/khóa thật, CAD, Graphifyy | NotVerified |
| 100 lần rà soát độc lập toàn source | NotVerified; 100 bộ dữ liệu không thay cho 100 lượt review |

Graphify CLI không có; truy cập git fork pin lỗi DNS. Sơ đồ thủ công và fixture PowerShell chưa chạy trong QA-V134, không phải output Graphifyy. Hai lỗi lệnh QA (tên file SQL test và đường dẫn log pack) được sửa, chạy lại đạt. Thắt chặt kiểm tra alias/device trong review, chạy lại root rendering và payload. Không có Setup.exe build sẵn. ZIP nguồn qua ChatGPT: TidiDcad-System-V134.zip, 1867 tệp, 5954737 byte, SHA-256 f66ca11a566865912a4693510d450b22a9ccd67362912ee08db9d2ea76a9e7be; CRC/member bytes PASS. Chỉ metadata GitHub.

## Tiến độ / bước tiếp theo
57 mục: 17 SOURCE_PRESENT, 15 SOURCE_CHANGED, 9 PARTIAL, 9 SOURCE_LOCATED, 4 QA_OPEN, 3 POLICY_OPEN. 25 mở; R004 vẫn PARTIAL. V135 đề xuất đối chiếu phần R004 còn lại (catalog target ID -> GateStore/PlatformRegistry -> V1/V2 runtime) và R095 (metadata nền tảng động, tách phê duyệt Host); sau đó R043/R034/R054/R055 theo chính sách đã duyệt, không mở trust tự động. QA: 27 target + mới, rename giữ ID/path, retired/invalid/traversal/reparse bị từ chối, không fallback 2022 ngoài tuyến V1 hợp lệ; kiểm tra Windows đúng root và dữ liệu cách ly. Phân tích Graphifyy theo STD19 nếu có môi trường; đề xuất tạm thời từ source review thủ công.

[V133](TidiDcad-V133.md) · [Nghiệm thu V119](TidiDcad-V119.md).
