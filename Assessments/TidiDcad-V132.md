# TidiDcad V132 — platform export history and restore safeguards

Ngày 06/12/2026 UTC+7. Baseline V131 SHA-256 57b2c3f0213f5660105ac7b983c0ee936c5c47bfc758222bbb8cfb0f542d5fcc, 1715 digest đã xác minh. Bản nguồn phát triển, chưa production.

## Phạm vi
- R026/R106: Tab 2/5 ghi nền tảng vào bảng bổ sung export_platform_v132, cùng transaction lịch sử hiện có; không sửa bản ghi cũ. Đối chiếu target với tên ZIP/folder/batch. Lịch sử dùng LEFT JOIN, lọc nền tảng, phân biệt metadata ghi nhận với nhận diện từ tên ZIP cũ; không đủ chứng cứ thì Unknown. Bộ lọc áp dụng 300 dòng gần nhất. Không dùng metadata làm quyền phát hành.
- R034: tách trạng thái hiện diện V1/V2; tuyến PublishedStatus hiện hành bổ sung hash Host, Root/Gate KeyId và pin Add-in. Không coi hiện diện là xác minh hoặc đăng ký là phê duyệt Host.
- R055: khôi phục gói Gate giữ PFX hiện có khi byte trùng; PFX khác dù cùng fingerprint thì từ chối, tránh đổi ngược mật khẩu. Chỉ phục hồi file thiếu với MustBeAbsent trong giao dịch; Add-in bulk restore cùng guard. Không sửa khóa thật. Khôi phục từng danh tính vẫn là nghiệp vụ riêng.
- Giữ Gate DLL, Licensecc, dữ liệu/khóa, chính sách cấp phép V1, hợp đồng và luồng phát hành hiện có. Thêm schema phụ trợ lịch sử, không di trú phá hủy. Không thay quy ước.

## QA thực tế
| Hạng mục | Kết quả |
|---|---|
| V131 baseline | PASS 1715 digest |
| Portable mới | 188/188 mỗi GCC và Clang |
| Hồi quy | 1164/1164 mỗi GCC và Clang |
| Tổng | 1352 mỗi compiler |
| SQLite fixture dùng SQL thực | 10/10 Linux |
| Kiểm tra cấu trúc | 32/32 |
| Native payload | 334/334 |
| RootPaths / embedded PS | 16/16 / 5/5 |
| ZIP CRC/member bytes | PASS 1766 tệp |
| Windows MSVC/Setup/UI/PowerShell, DB V100 thực, backup/restore thực | NotVerified |
| CAD Build/Load/Runtime, Graphifyy | NotVerified |

12 file baseline sửa, 1704 giữ nguyên, không xóa. ZIP TidiDcad-System-V132.zip SHA-256 65cdcf164a7cfeb4338fd08612a48fa874e19b3d153e42e81fe8aa815df82f2d, 5715546 byte, bàn giao qua ChatGPT, không Setup.exe build sẵn. Hồ sơ QA-V132 gồm log, diff, manual flow, 57-item source index, fixture Windows chưa chạy. Chỉ metadata công khai.

57 mục: 17 SOURCE_PRESENT, 15 SOURCE_CHANGED, 9 PARTIAL, 9 SOURCE_LOCATED, 4 QA_OPEN, 3 POLICY_OPEN. Hai mục chuyển trạng thái mã nguồn, hai cải tiến còn partial. Chưa hoàn thiện toàn bộ; còn R075 cấp phép và trạng thái ngừng giữa nền tảng, R004/043/054/095 dynamic host/danh tính/backup, R062/066 UX ký lô/nguồn, cùng Feature ID/Host evidence policy. Không hạ cổng bảo mật để hỗ trợ target chưa xác minh. Chưa rà sâu 9 mục located, không coi index là nghiệm thu.

[V131](TidiDcad-V131.md) · [V130](TidiDcad-V130.md) · [Nghiệm thu V119](TidiDcad-V119.md).
