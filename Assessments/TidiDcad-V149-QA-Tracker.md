# V149 — QA tracker, source-based plan 01

Baseline ZIP SHA256 `aeb5a8023c9a5269e2c490d2cb063c1e65ce47bae6a21404a7cd0cd16b1d0ade`. STD19 v1.1; STD22 v1.3. No source change. 83 checkpoints, mapped locally to all 57 historical requirement IDs; mapping is not implementation or acceptance. Each checkpoint may include several positive/negative cases. Detailed source anchors and expected/actual conditions retained in local QA plan delivered in chat; no private graph or keys committed here.

Initial status: 2/83 PASS (ZIP identity and Windows fixture batch only), 1 PARTIAL, 1 NotVerified, 79 pending. Owner-reported results; V149 detailed logs not yet supplied. Four fixture exclusions remain open. No V143 pass transfer. No final approval. Update each ID with input, expected/actual, status, host/target, date and sanitized evidence. Mandatory failure blocks dependent actions; do not modify production. Separate per-target Build/Load/Runtime. Graphifyy actual execution required; manual source trace not PASS.

Execution order is dependency-based: QA01/02 → QA03/04 → QA05.01/.03/.02 → QA10.1 → QA05.04.1–3 → QA05.05.1 QA mode → QA06.0 and QA07.Q → QA05.P1–P3 → QA05.05.1 official → QA06.5/.6 → QA10.2 → QA06.7–9 → QA07.4–8 → QA08/09/QA10.3–5. QA11 prepare in parallel. QA07.Q blocked if no legitimate QA licenses available; never relax VerifyIssueEligibility. Gate history needs two approved generations. UI-only/backup checks can be done earlier. QA02.1 installation partial, not full Setup acceptance. No destructive test on live installation.

## QA01 — Kiểm thử tự động

| ID | Hạng mục | Status | Actual/evidence |
|---|---|---|---|
| QA01.1 | SHA-256 ZIP | PASS | CertUtil khớp digest theo báo cáo anh |
| QA01.2 | Windows fixtures | PASS | 12 PASS, 0 FAIL, 4 NotVerified; console anh gửi 07/12/2026 |

## QA02 — Build/Setup

| ID | Hạng mục | Status | Actual/evidence |
|---|---|---|---|
| QA02.1 | Build Setup, version, cài đặt | PARTIAL | 07/12/2026: Chủ dự án xác nhận Build, cài đặt và mở đủ 5 tab bình thường; smoke test PASS theo báo cáo. Chưa có log 5 module/PASS RELEASE V149, chưa xác minh nội dung tab. |
| QA02.2 | Cài mới, thiếu dependency, hủy/thử lại | Pending | — |
| QA02.3 | Update/repair, 5 tab, DPI, ESC | Pending | — |

## QA03 — Tab 1

| ID | Hạng mục | Status | Actual/evidence |
|---|---|---|---|
| QA03.1 | Đăng ký 3 Tool QA, validation | PASS | 07/12/2026: Chủ dự án xác nhận PASS theo hướng dẫn đăng ký DqaAlpha, DqaBeta, DqaDelete và từ chối tên trùng/rỗng/không hợp lệ; tự cấp ID không nhảy mã. Chưa cung cấp ID/log chi tiết. |
| QA03.2 | Sửa ghi chú, xem chi tiết, hủy | PASS | 07/12/2026: Chủ dự án xác nhận PASS theo ca DqaAlpha: cập nhật ghi chú, xem chi tiết, giữ ToolId và hủy sửa không đổi dữ liệu. Kết quả do chủ dự án báo cáo. |
| QA03.3 | Đăng ký Feature, xem danh sách | PASS | 07/12/2026: Chủ dự án xác nhận PASS theo ca đăng ký FeatureA1/A2, FeatureB1, FeatureC1; mã đúng ToolId, không trùng, từ chối tên trùng và cập nhật số lượng. Kết quả do chủ dự án báo cáo. |
| QA03.4 | Xóa mềm Feature, không tái cấp | PASS | 07/12/2026: Chủ dự án xác nhận PASS: FeatureA2 chuyển sang đã xóa, FeatureA3 không tái sử dụng mã, FeatureA1 giữ nguyên, 2 Feature hoạt động. Kết quả do chủ dự án báo cáo. |
| QA03.5 | Purge, hai xác nhận, high-water, biên 99 | PARTIAL | 07/12/2026: Chủ dự án xác nhận PASS thao tác xóa hoàn toàn trên DqaDelete, hai lần hủy bảo toàn dữ liệu, xác nhận xóa và cấp FeatureC2 không tái sử dụng mã. Biên 99 Feature chưa kiểm thử; giữ PARTIAL cho toàn bước, kiểm tra riêng trên bản sao. |
| QA03.6 | Xóa Tool, danh sách lịch sử, reopen | PASS | 07/12/2026: Chủ dự án xác nhận PASS ca DqaDelete: hủy không mất dữ liệu, xóa đăng ký giữ lịch sử/ToolId sau mở lại, DqaAlpha và DqaBeta không bị ảnh hưởng. Kết quả do chủ dự án báo cáo. |

## QA04 — Tab 2

| ID | Hạng mục | Status | Actual/evidence |
|---|---|---|---|
| QA04.1 | Thêm 10 KH, trùng/hủy/lỗi lưu | PARTIAL | 07/12/2026: Chủ dự án xác nhận PASS kiểm tra giao diện thêm khách hàng, đã đăng ký 5 KH; còn 5 KH để đủ ca 10 liên tiếp theo STD22 và chưa giả lập lỗi ghi database. Không ghi PASS toàn bước. |
| QA04.2 | Sửa KH, history | PASS | 07/12/2026: Chủ dự án xác nhận PASS ca sửa QA01 thành QA01-Test, cập nhật ghi chú, giữ mã KH, lịch sử sửa đổi và hủy không thay đổi dữ liệu. Kết quả do chủ dự án báo cáo. |
| QA04.3 | DCAD_ID và thêm máy | PASS | 07/12/2026: Chủ dự án xác nhận PASS ca DCAD_ID tạo .dreq, thêm May-Test-01 đúng QA01-Test, nhận diện chính xác, không tạo máy trùng và chưa tự cấp License. Kết quả do chủ dự án báo cáo. |
| QA04.4 | Đổi tên/đăng ký lại máy | PASS | 07/12/2026: Chủ dự án xác nhận PASS theo ca đổi tên May-Test-02, hủy và đăng ký lại bằng .dreq hợp lệ, giữ ID hồ sơ, cập nhật nhận diện và lịch sử, không tự cấp License. Kết quả do chủ dự án báo cáo. |
| QA04.5 | Ngừng/khôi phục KH/máy | PASS | 07/12/2026: Chủ dự án xác nhận PASS ca ngừng sử dụng và khôi phục May-Test-02 và QA01-Test, chặn cấp phép mới khi ngừng, bảo toàn ID, nhận diện và lịch sử. Kết quả do chủ dự án báo cáo. |
| QA04.6 | Refresh/tìm kiếm/lọc | PASS | 07/12/2026: Chủ dự án xác nhận PASS ca tìm kiếm, làm mới, chuyển bộ lọc và chọn qua lại khách hàng; giữ lựa chọn hợp lệ, hiển thị đúng máy, không treo/nhầm hồ sơ. Kết quả do chủ dự án báo cáo. |
| QA04.7 | Xóa hồ sơ chưa phát hành | PASS | 07/12/2026: Chủ dự án xác nhận PASS ca hủy/xóa máy May-Test-02 và xóa khách hàng QA05 chưa phát hành; không ảnh hưởng hồ sơ khác. Chặn xóa hồ sơ đã phát hành kiểm tra riêng tại QA07.8. |
| QA04.8 | Chuẩn bị cấp phép, độc lập issuer | PASS | 07/12/2026: Chủ dự án xác nhận PASS theo ca thêm lại máy thử nghiệm, chuẩn bị cấp phép chuyển đúng KH/máy sang Tab 5; chọn KH khác tại Tab 2 không tự đổi thông tin issuer, không tự cấp License. Kết quả do chủ dự án báo cáo. |

## QA05 — Tab 3

| ID | Hạng mục | Status | Actual/evidence |
|---|---|---|---|
| QA05.01.1 | Thêm nền tảng | PASS | 07/12/2026: Ban đầu báo TARGET_INVALID; kiểm tra ManualTarget + addTarget trên source V149 với QACAD/QA CAD/2026/x64/.arx đạt. Sau hướng dẫn nhập lại, chủ dự án xác nhận PASS ca thêm nền tảng, trùng/hủy, không yêu cầu SDK hay tự tạo khóa. Nguyên nhân lỗi ban đầu chưa xác định; không sửa code. |
| QA05.01.2 | Thông tin nền tảng | PASS | 07/12/2026: 3 ảnh UI của chủ dự án: AutoCAD 2022/2025 và QA CAD 2026 đều x64/.arx, kho AutoCAD2022/AutoCAD2025/Target-28 riêng; Gate/Add-in chưa thiết lập, file V1 được phân biệt với Gate V2 chính thức chưa có. QACAD báo chưa có hợp đồng Host V2 hỗ trợ, không tự cấp quyền ký. PASS hiển thị thông tin/trạng thái; chưa xác minh chữ ký hoặc Host thực tế. |
| QA05.01.3 | Sửa tên hiển thị | PASS | 07/12/2026: Chủ dự án xác nhận PASS ca đổi tên QA CAD 2026 thành QA CAD Test, kiểm tra lại thông tin; mã kho Target-28, danh tính quản trị, phiên bản và định dạng giữ nguyên. Kết quả do chủ dự án báo cáo. |
| QA05.02.1 | Mở mã nguồn Gate | PASS | 07/12/2026: Chủ dự án kiểm tra lại đúng nút Mở mã nguồn, xác nhận PASS; mỗi lần tạo thư mục làm việc riêng và báo Đã tạo bản làm việc riêng, không sửa cache Build. Khớp ReleaseSecurity.cpp:1195–1203, GateSource:Open, GateSource/SourceWork. Lỗi không tìm thấy nút trước đó đã giải quyết bằng hướng dẫn đúng nhãn. Không sửa code. |
| QA05.02.2 | Xuất mã nguồn Gate | PASS | 07/12/2026: Chủ dự án xác nhận PASS ca xuất ZIP nguồn Gate theo hướng dẫn, gồm hủy và xuất lại, source/Build CMD/public trust, không chứa private key, mật khẩu, SDK hay dữ liệu KH. Kết quả do chủ dự án báo cáo; ZIP/log chưa gửi để kiểm tra độc lập. |
| QA05.02.3 | Build Gate chung | PASS | 07/12/2026: Chủ dự án xác nhận PASS ca Build Gate chung theo hướng dẫn: tạo DcadLicenseGate.dll, không yêu cầu SDK CAD, có log/hồ sơ Build, không tự ký hay ghi đè Gate chính thức. Kết quả do chủ dự án báo cáo; log và DLL chưa được kiểm tra độc lập. |
| QA05.02.4 | Tiếp nhận Gate | PASS | 07/12/2026: Chủ dự án xác nhận PASS ca từ chối DLL không hợp lệ và tiếp nhận DcadLicenseGate.dll cùng hồ sơ Build vào kho chờ ký; không tự ký hoặc thay Gate chính thức. Kết quả do chủ dự án báo cáo; hồ sơ/DLL chưa được kiểm tra độc lập. |
| QA05.03.1 | Root thiết lập | Blocked | 07/12/2026: Đính chính theo source V149: cài mới đi qua StreamBuild.ps1 Action Root; nếu chưa có Root PFX và issuer state sạch, chọn NEW, yêu cầu DCAD account/password/xác nhận rồi gọi Invoke-SecAction Setup trên secPaths (RootAuthority). Đây chính là thao tác RootAuthority:Setup mà nút Gốc: Thiết lập gọi sau cài đặt. Vì vậy Root có thể đã được tạo trong quá trình cài đặt và nút GUI bị khóa là đúng. Chủ dự án báo không chạy lại được bước GUI; chưa có log xác nhận lần cài cụ thể và chưa kiểm Existing trên bản sao. Giữ Blocked cho nhánh kiểm thử GUI/Existing, không phải lỗi ứng dụng; tuyệt đối không xóa/tạo lại khóa. |
| QA05.03.2 | Root kiểm tra | Pending | — |
| QA05.03.3 | Root đổi mật khẩu | Pending | — |
| QA05.03.4 | Gate thiết lập | Pending | — |
| QA05.03.5 | Gate kiểm tra | Pending | — |
| QA05.03.6 | Gate đổi mật khẩu | Pending | — |
| QA05.03.7 | Add-in V2 thiết lập | Pending | — |
| QA05.03.8 | Add-in V2 kiểm tra | Pending | — |
| QA05.03.9 | Add-in V2 đổi mật khẩu | Pending | — |
| QA05.04.1 | Ký Gate chờ nghiệm thu | Pending | — |
| QA05.04.2 | Kiểm tra chữ ký | Pending | — |
| QA05.04.3 | Mở kho Gate | Pending | — |
| QA05.04.4 | Lịch sử và restore Gate | Pending | — |
| QA05.05.1 | Integration QA và chính thức | Pending | — |
| QA05.06.1 | Sao lưu Gate | Pending | — |
| QA05.06.2 | Khôi phục Gate | Pending | — |
| QA05.06.3 | Sao lưu Add-in | Pending | — |
| QA05.06.4 | Khôi phục Add-in | Pending | — |
| QA05.P1 | Runtime QA 7 quan sát | Pending | — |
| QA05.P2 | Phê duyệt Runtime độc lập | Pending | — |
| QA05.P3 | Công bố Gate và verify | Pending | — |
| QA05.X | Bảo trì V1, nâng cao, recovery | Pending | — |

## QA06 — Tab 4

| ID | Hạng mục | Status | Actual/evidence |
|---|---|---|---|
| QA06.0 | Build/ký Add-in QA | Pending | — |
| QA06.1 | Mở kho chưa ký | Pending | — |
| QA06.2 | Mở kho đã ký | Pending | — |
| QA06.3 | Chọn hợp lệ | Pending | — |
| QA06.4 | Bỏ chọn/làm mới/đổi target | Pending | — |
| QA06.5 | Ký hàng loạt ứng viên | Pending | — |
| QA06.6 | Kiểm tra đã ký | Pending | — |
| QA06.7 | Đề nghị/phê duyệt/kích hoạt | Pending | — |
| QA06.8 | Lịch sử và restore V2 | Pending | — |
| QA06.9 | Ngừng/khôi phục/lưu trữ | Pending | — |

## QA07 — Tab 5

| ID | Hạng mục | Status | Actual/evidence |
|---|---|---|---|
| QA07.Q | License QA hợp lệ, không bypass eligibility | Pending | — |
| QA07.1 | Thiết lập issuer/Inspector | Pending | — |
| QA07.2 | KH/máy, lọc, chọn quyền | Pending | — |
| QA07.3 | Đánh dấu/phạm vi/thời hạn | Pending | — |
| QA07.4 | Tạo/cấp lại License | Pending | — |
| QA07.5 | Kiểm tra License/lịch sử | Pending | — |
| QA07.6 | Runtime chuẩn | Pending | — |
| QA07.7 | ZIP Tab2 và Tab5 | Pending | — |
| QA07.8 | Lịch sử ZIP/không xóa hồ sơ đã cấp | Pending | — |

## QA08 — Đồng bộ

| ID | Hạng mục | Status | Actual/evidence |
|---|---|---|---|
| QA08.1 | Catalog và target giữa tab | Pending | — |
| QA08.2 | Bản nháp và xác nhận | Pending | — |
| QA08.3 | Hai tiến trình, idle refresh | Pending | — |
| QA08.4 | Thay nhận diện/retire/DB lỗi | Pending | — |
| QA08.5 | Kho file, commit và gián đoạn | Pending | — |

## QA09 — Khôi phục

| ID | Hạng mục | Status | Actual/evidence |
|---|---|---|---|
| QA09.1 | Full offline backup đúng root | Pending | — |
| QA09.2 | Thiếu DB/key/pending; fail closed | Pending | — |
| QA09.3 | Xác minh dữ liệu/khóa/License sau restore | Pending | — |

## QA10 — CAD

| ID | Hạng mục | Status | Actual/evidence |
|---|---|---|---|
| QA10.1 | Host thực tế và mapping | Pending | — |
| QA10.2 | Build/Load/Runtime Add-in ứng viên | Pending | — |
| QA10.3 | Runtime ZIP đã công bố | Pending | — |
| QA10.4 | MachinePolicy và Inspector parity | Pending | — |
| QA10.5 | Purge và License cũ; V1 2022 | Pending | — |

## QA11 — Graphifyy

| ID | Hạng mục | Status | Actual/evidence |
|---|---|---|---|
| QA11.1 | GR01–02 pin và offline | NotVerified | CLI chưa có trong môi trường đọc source |
| QA11.2 | GR03–07 fixture/ignore/so graph | Pending | — |
| QA11.3 | GR08 DCAD và đối chiếu yêu cầu | Pending | — |
