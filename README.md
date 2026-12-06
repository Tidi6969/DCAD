# DCAD — Hệ thống quản lý Add-in CAD

**DCAD là repository tổng hợp trạng thái** của các Add-in; mỗi Add-in có repository riêng để lưu ZIP mã nguồn, DLL, changelog và lịch sử phiên bản. Không chép ZIP, SDK hoặc DLL của Add-in vào repository DCAD.

## Danh mục Add-in

| Add-in | Phiên bản mới nhất hiện có trên GitHub | Repository | ZIP | Trạng thái |
| --- | --- | --- | --- | --- |
| DBox | **V15** | [Tidi6969/DBox](https://github.com/Tidi6969/DBox) | [DBox-V15.zip](https://github.com/Tidi6969/DBox/blob/main/DBox-V15.zip) | **Bản mới nhất đã lưu / baseline / bản chủ dự án xác nhận chạy OK: V15** (05/11/2026, `UserReportedWorking=YES`). `BuildStatus=NotVerified` và `NETLOAD/RuntimeStatus=NotVerified` theo từng CAD host do chưa có log/test tách host; `StandardsStatus=NotVerified` (chưa đọc nội dung ZIP). CAD target lịch sử: AutoCAD2022, AutoCAD2025, GstarCAD2027, không coi đó là phạm vi V15 đã được xác minh. ZIP V15 ở thư mục gốc, 6.646.961 byte, Git blob `20b06f6544036527242a6a83c97f47b1c170489c`; nội dung/CRC/SHA-256 chưa kiểm tra. ZIP V4 đã được chủ repo xóa khỏi `main` ngày 05/11 nhưng changelog V4/lịch sử Git còn. [Changelog V15](https://github.com/Tidi6969/DBox/blob/main/Change%20log/V15.txt) · [Biên bản đánh giá V15](https://github.com/Tidi6969/DCAD/blob/main/Assessments/DBox-V15.md). Lần này chỉ đồng bộ metadata, không sửa ZIP/code hoặc tạo V16 |
| DPunch | V390 | [Tidi6969/Dpunch](https://github.com/Tidi6969/Dpunch) | [DPunch-V390.zip](https://github.com/Tidi6969/Dpunch/blob/main/V390/DPunch-V390.zip) | Snapshot nguồn gốc; chủ dự án duyệt làm baseline; Build/Runtime: NotVerified; CAD target: chưa xác minh; đồng bộ 31/10/2026 |
| DCPart | V55 | [Tidi6969/DCPart](https://github.com/Tidi6969/DCPart) | [DCPart-V55.zip](https://github.com/Tidi6969/DCPart/blob/main/V55/DCPart-V55.zip) | Snapshot nguồn gốc; Build/Runtime: NotVerified; target dự án: AutoCAD2022, AutoCAD2025, GstarCAD2027; ZIP CRC PASS và Git blob khớp nguồn; đồng bộ 02/11/2026 |
| DClean | V1 | [Tidi6969/DClean](https://github.com/Tidi6969/DClean) | [DClean-V1.zip](https://github.com/Tidi6969/DClean/blob/main/V1/DClean-V1.zip) | Snapshot nguồn gốc; Build/Runtime: NotVerified; target dự án: AutoCAD2022; ZIP CRC và Git blob khớp nguồn; đồng bộ 31/10/2026 |
| DET-DEM-DEA | V17 | [Tidi6969/-DET-DEM-DEA](https://github.com/Tidi6969/-DET-DEM-DEA) | [DET-DEM-DEA-V17.zip](https://github.com/Tidi6969/-DET-DEM-DEA/blob/main/V17/DET-DEM-DEA-V17.zip) | Snapshot nguồn gốc; Build/Runtime: NotVerified; target dự án: AutoCAD2022, AutoCAD2025, GstarCAD2018, GstarCAD2027; ZIP CRC và Git blob khớp nguồn; đồng bộ 31/10/2026 |
| DFrame | **V112** | [Tidi6969/DFrame](https://github.com/Tidi6969/DFrame) | [DFrame-V112.zip](https://github.com/Tidi6969/DFrame/blob/main/DFrame-V112.zip) | **Mới nhất đã lưu / baseline / bản ghi nhận nghiệm thu theo yêu cầu tương tự DProject: V112** (05/11/2026; `UserReportedBuild=YES`, `UserReportedWorking=YES`, `UserReportedRuntime=YES` theo ngữ cảnh người dùng yêu cầu “Tương tự” ngay sau xác nhận DProject V17 build/chạy OK). Chưa có kết quả riêng theo CAD host: Build/NETLOAD/Runtime PASS từng host = `NotVerified` về chứng cứ độc lập; `StandardsStatus=NotVerified` và ZIP CRC chưa kiểm tra. CAD target lịch sử AutoCAD2022, AutoCAD2025, GstarCAD2027 (không suy diễn đã test từng host ở V112). ZIP V112 có tại root, 7.467.098 byte, Git blob `07c9dde40e7689711011e0cbce63069a1cdd559d`. ZIP V110 bị xóa khỏi `main` trước khi V112 được upload; changelog V110 và các changelog cũ vẫn có. [Changelog V112](https://github.com/Tidi6969/DFrame/blob/main/Change%20log/V112.txt) · [Biên bản đánh giá V112](https://github.com/Tidi6969/DCAD/blob/main/Assessments/DFrame-V112.md). Chỉ cập nhật metadata, không sửa ZIP/source hoặc tạo V113 |
| DJoin | V14 | [Tidi6969/Djoin](https://github.com/Tidi6969/Djoin) | [DJoin-V14.zip](https://github.com/Tidi6969/Djoin/blob/main/V14/DJoin-V14.zip) | Snapshot nguồn gốc; Build/Runtime: NotVerified; target dự án: AutoCAD2022, AutoCAD2025, GstarCAD2027; ZIP CRC và Git blob khớp nguồn; đồng bộ 31/10/2026 |
| DNesting | V49 | [Tidi6969/-DNesting](https://github.com/Tidi6969/-DNesting) | [DNesting-V49.zip](https://github.com/Tidi6969/-DNesting/blob/main/V49/DNesting-V49.zip) | Đã lưu ZIP nguyên gói; Git blob và kích thước khớp biên bản nguồn; CRC nguồn PASS; target dự án: AutoCAD2022, AutoCAD2025, GstarCAD2027, Desktop; Build/Runtime: NotVerified; đối chiếu 02/11/2026 |
| DProject | **V17** | [Tidi6969/DProject](https://github.com/Tidi6969/DProject) | [DProject-V17.zip](https://github.com/Tidi6969/DProject/blob/main/DProject-V17.zip) | **Mới nhất đã lưu / baseline / bản chủ dự án xác nhận build và chạy thử OK: V17** (05/11/2026; `UserReportedBuild=YES`, `UserReportedWorking=YES`, `UserReportedRuntime=YES`). Chưa nêu CAD host đã thử nên `Build/NETLOAD/Runtime PASS` tách từng host = `NotVerified` khi cần bằng chứng độc lập. `StandardsStatus=NotVerified` và CRC/nội dung ZIP chưa kiểm tra. Các target lịch sử: AutoCAD2022, AutoCAD2025, GstarCAD2027; không suy ra V17 đã thử đủ 3 host. ZIP V17 tồn tại ở root, 6.668.493 byte, Git blob `8f72bc7b9401bb7018dbb0dd8455b6ad60761e7f`. ZIP V12/V13 đã được xóa khỏi `main`, changelog cũ vẫn giữ. [Changelog V17](https://github.com/Tidi6969/DProject/blob/main/Change%20log/V17.txt) · [Biên bản đánh giá V17](https://github.com/Tidi6969/DCAD/blob/main/Assessments/DProject-V17.md). Chỉ cập nhật metadata, không sửa ZIP/source hoặc tạo V18 |
| DTrimView | **V29 (mới nhất có ZIP trên GitHub)** | [Tidi6969/DTrimView](https://github.com/Tidi6969/DTrimView) | [DTrimView-V29.zip](https://github.com/Tidi6969/DTrimView/blob/main/V29/DTrimView-V29.zip) | Snapshot nguồn gốc V29 còn nguyên, ZIP CRC PASS và Git blob khớp nguồn. **V31: chủ dự án phản hồi “oke rồi” với gói mã nguồn bàn giao qua ChatGPT ngày 05/11/2026** (`UserAcceptedPackage=YES`; không phải xác nhận build/chạy CAD). V31 chưa có ZIP trên GitHub, không được coi là phiên bản đã lưu/phát hành. `BuildStatus=NotVerified`, `NETLOAD/RuntimeStatus=NotVerified`, `StandardsStatus=NotVerified`; không có kết quả độc lập cho AutoCAD2022, AutoCAD2025, GstarCAD2027. Đồng bộ metadata 05/11/2026; không chỉnh ZIP/source hoặc tạo V31 trên GitHub |
| Dcenterline | V32 | [Tidi6969/-Dcenterline](https://github.com/Tidi6969/-Dcenterline) | [Dcenterline-V32.zip](https://github.com/Tidi6969/-Dcenterline/blob/main/V32/Dcenterline-V32.zip) | Snapshot nguồn gốc; Build/Runtime: NotVerified; target dự án: AutoCAD2022, AutoCAD2025, GstarCAD2027; ZIP CRC và Git blob khớp nguồn; đồng bộ 31/10/2026 |
| Dcorner | **V26 (mới nhất có ZIP trên GitHub)**; **V38 (chủ dự án xác nhận chạy tốt)** | [Tidi6969/Dcorner](https://github.com/Tidi6969/Dcorner) | [Dcorner-V26.zip](https://github.com/Tidi6969/Dcorner/blob/main/V26/Dcorner-V26.zip) | **V38: chủ dự án phản hồi “oke ngon rồi” ngày 09/11/2026** (`UserReportedWorking=YES`) sau khi sửa Loại 5 để chọn cạnh chuẩn/offset H và xử lý góc không vuông. Phạm vi xác nhận là hành vi người dùng đã thử; CAD host cụ thể chưa được nêu. `BuildStatus/NETLOADStatus/RuntimeStatus` riêng AutoCAD2022, AutoCAD2025, GstarCAD2027 = `NotVerified` theo bằng chứng độc lập; `StandardsStatus=NotVerified`. V38 mới có ZIP trong ChatGPT Library (`/Dcorner/Dcorner-V38.zip`), **chưa có ZIP trên GitHub**, không xem là bản đã phát hành. V26 vẫn là ZIP mới nhất trên GitHub, snapshot gốc/CRC PASS, được giữ nguyên. **Chỉ cập nhật metadata nghiệm thu; không sửa ZIP/source, không tự tạo V39.** [Thông tin V38](https://github.com/Tidi6969/Dcorner/blob/main/README.md) |
| Dinformation | **V29** | [Tidi6969/Dinformation](https://github.com/Tidi6969/Dinformation) | [Dinformation-V29.zip](https://github.com/Tidi6969/Dinformation/blob/main/Dinformation-V29.zip) | **Mới nhất đã lưu / baseline mặc định cho yêu cầu phát triển mới không chỉ định nguồn: V29** (05/11/2026). Chủ dự án yêu cầu “tương tự” ngay sau Dlayout V105 OK, nên ghi nhận `UserReportedWorking=YES (ContextInferred)` cho V29; đây là suy luận theo ngữ cảnh, **chưa phải xác nhận trực tiếp V29 đã chạy/test trên từng host**. `UserReportedBuild=NotSpecified`; Build/NETLOAD/Runtime mỗi CAD host=`NotVerified`, Standards/CRC/ZIP content=`NotVerified`. CAD target lịch sử theo V20: AutoCAD2022, AutoCAD2025, GstarCAD2018, GstarCAD2027 (không áp PASS V20 sang V29). ZIP V29 ở root, 10.886.377 byte, Git blob `30de9f8934c9e311455489d68fa60b7f65a7f509`. **Lịch sử:** Chủ dự án từng ưu tiên V16 làm baseline chức năng; ZIP V16 không nằm trên GitHub, không suy V29 có cùng hành vi. ZIP V17/V18/V19/V20 còn nguyên. [Changelog V29](https://github.com/Tidi6969/Dinformation/blob/main/Change%20log/V29.txt) · [Biên bản đánh giá V29](https://github.com/Tidi6969/DCAD/blob/main/Assessments/Dinformation-V29.md). Chỉ sửa metadata, không tạo V30 hoặc sửa ZIP/source |
| Dlayout | **V105** | [Tidi6969/-Dlayout](https://github.com/Tidi6969/-Dlayout) | [Dlayout-V105.zip](https://github.com/Tidi6969/-Dlayout/blob/main/Dlayout-V105.zip) | **Mới nhất đã lưu / baseline / bản chủ dự án xác nhận OK: V105** (05/11/2026; `UserReportedWorking=YES`, lời xác nhận “tương tự V105 ok”). Không có xác nhận build riêng V105 (`UserReportedBuild=NotSpecified`); `Build/NETLOAD/RuntimeStatus` từng CAD host = `NotVerified` theo bằng chứng độc lập, `StandardsStatus=NotVerified`, CRC/nội dung ZIP chưa được kiểm tra. CAD target lịch sử của V102: AutoCAD2022, AutoCAD2025, Desktop, GstarCAD2027 (không coi đây là bằng chứng V105 đã được test đủ 4 host). ZIP V105 thực tế nằm ở root, 9.375.720 byte, Git blob `5a11ee45720f9de88bbedafe96b7233f8b8698bb`. V102 còn được lưu tại `V102/Dlayout-V102.zip` và giữ nguyên. [Changelog V105](https://github.com/Tidi6969/-Dlayout/blob/main/Change%20log/V105.txt) · [Biên bản đánh giá V105](https://github.com/Tidi6969/DCAD/blob/main/Assessments/Dlayout-V105.md). Đồng bộ 05/11/2026; không sửa ZIP/source, không tạo V106 |
| Dpdf+Dprint | V135 | [Tidi6969/Dpdf-Dprint](https://github.com/Tidi6969/Dpdf-Dprint) | [Dpdf+Dprint-V135.zip](https://github.com/Tidi6969/Dpdf-Dprint/blob/main/V135/Dpdf%2BDprint-V135.zip) | Snapshot nguồn gốc; Build/Runtime: NotVerified; target dự án: AutoCAD2022, AutoCAD2025, GstarCAD2018, GstarCAD2027, DPDF (Desktop); ZIP CRC PASS và Git blob khớp nguồn; đồng bộ 02/11/2026 |
| Dsplit | V203 | [Tidi6969/Dsplit](https://github.com/Tidi6969/Dsplit) | [Dsplit-V203.zip](https://github.com/Tidi6969/Dsplit/blob/main/V203/Dsplit-V203.zip) | Đã lưu ZIP nguyên gói; Git blob và kích thước khớp biên bản nguồn; CRC nguồn PASS; target dự án: AutoCAD2022, AutoCAD2025, GstarCAD2027; Build/Runtime: NotVerified; đối chiếu 02/11/2026 |
| Dtag | V54 | [Tidi6969/-Dtag](https://github.com/Tidi6969/-Dtag) | [Dtag-V54.zip](https://github.com/Tidi6969/-Dtag/blob/main/V54/Dtag-V54.zip) | Snapshot nguồn gốc; Build/Runtime: NotVerified; target dự án: AutoCAD2022, AutoCAD2025, GstarCAD2018, GstarCAD2027; ZIP CRC và Git blob khớp nguồn; đồng bộ 31/10/2026 |

**Đối chiếu kho ngày 31/10/2026:** đã kiểm tra sự tồn tại của các đường dẫn ZIP nêu trong bảng qua cây file GitHub. Việc một file ZIP tồn tại **không** chứng minh build thành công hay NETLOAD/runtime đã PASS.

## DPunch V390 — thông tin lưu trữ

- **Bản chuẩn:** V390, được chủ dự án chấp thuận để lưu trữ và làm nền cải tiến ngày 31/10/2026 (Asia/Bangkok). Giữ nguyên ZIP và changelog gốc.
- **Loại bản:** snapshot nguồn gốc, chưa xác minh build; không công bố là bản phát hành đã nghiệm thu CAD.
- **BuildStatus / RuntimeStatus / StandardsStatus:** `NotVerified`. Changelog gốc chưa xác nhận build Windows, NETLOAD hoặc kiểm thử UI; lời duyệt lưu trữ không xác định kết quả kiểm thử trên từng CAD.
- **CAD target trong gói:** `NotVerified` — chưa đọc được nội dung ZIP; không suy từ các target tiêu chuẩn của hệ thống.
- **Kiểm tra lưu trữ:** ZIP tồn tại trên GitHub, 11.063.361 byte, Git blob SHA `c2251dcee0b32d389b34f5e4bfbfe39a0c33cea0`. Nội dung ZIP/CRC/SHA-256: `NotVerified` do công cụ hiện có chưa trả được dữ liệu ZIP.
- **Liên kết:** [ZIP V390](https://github.com/Tidi6969/Dpunch/blob/main/V390/DPunch-V390.zip) · [Changelog](https://github.com/Tidi6969/Dpunch/blob/main/Change%20log/V390.txt) · [Biên bản lưu trữ](https://github.com/Tidi6969/Dpunch/blob/main/V390/ArchiveInfo.json).
- **Ngày đồng bộ:** 31/10/2026 (Asia/Bangkok). Phiên bản mới nhất đã lưu vẫn là V390; chưa sửa mã nguồn, tăng phiên bản hoặc build lại.

## Mục tiêu CAD

Các target tiêu chuẩn của hệ thống là **AutoCAD 2022, AutoCAD 2025 và GstarCAD 2027**, nhưng phạm vi build/kiểm thử của từng phiên bản phải dựa trên log và chứng cứ riêng; không suy từ danh sách target tiêu chuẩn.

## Quy trình giao việc và tự đồng bộ

1. Chủ dự án giao yêu cầu sửa code hoặc phiên bản mới **tại ChatGPT**. Ưu tiên baseline/version chỉ định; nếu không chỉ định bản gốc thì tự lấy phiên bản gần nhất đã lưu của đúng module trên GitHub, nếu không chỉ định version đích thì tăng số lớn nhất đã lưu đúng 1 (V49 → V50). CAD mục tiêu dùng phạm vi đã giao/thống nhất; giữ các bản cũ và ghi riêng bản mới nhất với bản đã nghiệm thu theo STD-01/17. Chỉ lưu nguyên bản hoặc đồng bộ metadata không tự tăng version phần mềm.
2. Trợ lý đọc mã nguồn gốc, chỉ sửa nội dung được yêu cầu, kiểm tra cấu trúc, build và QA đúng khả năng môi trường. Khi chưa chạy build/CAD thực tế phải ghi **NotVerified**, không tuyên bố PASS.
3. Chỉ khi đạt điều kiện phát hành của [DCAD-STD-17 — Autoupdate](https://github.com/Tidi6969/QuyUoc/blob/main/17_Autoupdate.md), tự đóng gói và upload ZIP cùng changelog vào repository Add-in; nếu chỉ được yêu cầu lưu snapshot nguồn, phải ghi đúng loại bản.
4. **Sau khi xác minh ZIP đã có trên GitHub**, tự cập nhật danh mục DCAD: tên Add-in, phiên bản mới nhất, trạng thái build/runtime, CAD target và link ZIP/changelog khi phù hợp. Việc này thuộc ủy quyền của yêu cầu phát hành, **không cần xác nhận upload lần hai**.
5. Đọc lại GitHub module và DCAD; khi hoàn tất, trả một link GitHub `/blob/main/<path-to-zip>`. Nếu có lỗi build, upload hoặc đồng bộ, báo rõ trạng thái từng bước, không gửi link giả hay gọi bản chưa hoàn tất là bản đã phát hành.
6. Chủ dự án **tải ZIP về máy và chạy thử CAD**, phản hồi kết quả/lỗi tại ChatGPT. Khi có kết quả thử thực tế, cập nhật đúng trạng thái; nếu cần sửa thì tạo phiên bản theo yêu cầu, không ghi đè phiên bản cũ.

**Luồng chuẩn:** ChatGPT → repository Add-in → danh mục DCAD → link ZIP → chạy thử tại máy người dùng → phản hồi tại ChatGPT.

## Phân biệt trạng thái

- **Đã lưu ZIP:** tệp tồn tại trên GitHub; không đồng nghĩa đã build/kiểm thử.
- **Build PASS:** có bằng chứng biên dịch/publish thành công trên đúng host CAD.
- **Runtime PASS:** đã NETLOAD/thử chức năng trên CAD tương ứng và có bằng chứng.
- **NotVerified:** chưa có đủ kiểm chứng, không được đổi thành PASS theo suy đoán.
- **Chưa đồng bộ DCAD:** repository module có bản mới nhưng mục thông tin tổng hợp còn thiếu hoặc cũ; phải báo rõ.

## Quy chuẩn

Áp dụng bộ quy ước tại [Tidi6969/QuyUoc](https://github.com/Tidi6969/QuyUoc), đặc biệt [17_Autoupdate.md](https://github.com/Tidi6969/QuyUoc/blob/main/17_Autoupdate.md) về tự động cập nhật module và DCAD.

**Bộ quy ước hiện hành: V1.12 — 03/11/2026.** [Tải ZIP quy ước V1.12](https://github.com/Tidi6969/QuyUoc/blob/main/Releases/V1.12/QuyUoc-V1.12.zip). STD-05: tên thư mục cuối của entry Support Path phải khớp DData/DUser/DProgram/Dicon/Dhelp; không bắt đủ năm, cùng root hoặc vị trí cuối danh sách. Chỉ kiểm tài nguyên thực sự cần dùng; đường dẫn con ứng dụng phải khai báo riêng, ví dụ DProgram\Dnest\Dnest.exe. Lần cập nhật này chỉ sửa quy ước và metadata, không sửa hoặc build lại các Add-in.

## Chủ sở hữu

GitHub: [Tidi6969](https://github.com/Tidi6969)


## Ứng dụng độc lập đang phát triển (không phải add-in CAD)

| Ứng dụng | Phiên bản nguồn/toolkit | Repository | ZIP | Trạng thái |
| --- | --- | --- | --- | --- |
| DfreeCad | **V12-update** — sửa build tăng dần và cập nhật DProgram an toàn | [Tidi6969/DfreeCad](https://github.com/Tidi6969/DfreeCad) | [DfreeCad-V12-Update.zip](https://github.com/Tidi6969/DfreeCad/releases/download/V12-update/DfreeCad-V12-Update.zip) | **Mới nhất đã lưu: V12 (11/11/2026)** — ZIP cập nhật 5.699 byte, SHA256 `e168d17b2545b4f6a6c46e5e64a6a84cc7d28dd502cafdc0dc4509d1a9469979`. **Nguồn đầy đủ V9** ([ZIP V9](https://github.com/Tidi6969/DfreeCad/releases/download/V9-fullsource/DfreeCad-V9-FullSource-BuildKit.zip)) + cập nhật V10 (compiler) và V11 (Measurement). Log người dùng `Build-20261111-160857.log`: MSVC 14.30+NMake PASS; V10 từ chối `DProgram\DfreeCad` có sẵn trước CMake. V12 tạo Build-V12.ps1, giữ build cache, staging riêng; sau khi kiểm tra EXE mới thành công, sao lưu DProgram cũ và thay bản mới. **QA áp dụng nguồn/ZIP và mô phỏng thay cũ, giữ backup, từ chối staging thiếu file=PASS** ([Windows CI](https://github.com/Tidi6969/DfreeCad/actions/runs/42994081641)); **rollback khi lỗi ở giữa bước chuyển bản=NotVerified**; **Build thực tế/Runtime Measurement=NotVerified**, **nghiệm thu người dùng=NotVerified**. Gói cập nhật nguồn, chưa có EXE được xác nhận. |
| TidiDcad | **V68** — baseline duy trì, kế thừa V61; chủ dự án xác nhận Setup OK và SMBIOS 2/3 OK (28/11/2026) | Chưa xác định kho module riêng | Chưa xác minh ZIP trên GitHub | SEC-AT đã kiểm nghiệm các ca chính với Dtscr V121 / AutoCAD 2022 trên V59; 08 được chủ dự án xác nhận OK; 07 và 09 tạm dừng, System Check tạm hoãn. Log riêng từng ca/host và production release V68: NotVerified. |

### Tổng thể hướng phát triển thực tế — TidiDcad

**Tiến độ hiện hành V135 (06/12/2026):** Bản nguồn thử nghiệm hợp nhất, cải tiến 11/12 mục PARTIAL; R075 chưa sửa do chính sách cấp phép liên nền tảng chưa chốt. Không đóng mục khi chưa nghiệm thu: 37 SOURCE_EVIDENCE, 12 PARTIAL, 1 CONTRACT_REVIEW, 3 POLICY_OPEN, 4 QA_OPEN = 57. 1254 phép kiểm tra mới mỗi GCC/Clang; hồi quy 2761 mỗi compiler, 1600 kiểm tra root mỗi compiler; SQLite history 24; 336 payload files khớp. Windows/CAD/Graphifyy/100 review độc lập NotVerified. [Hồ sơ V135, QA và bước tiếp theo](https://github.com/Tidi6969/DCAD/blob/main/Assessments/TidiDcad-V135.md) · [Lộ trình hợp nhất](https://github.com/Tidi6969/DCAD/blob/main/Assessments/TidiDcad-V135-Integrated-Plan.md). V135 là source candidate, chưa production; mốc V134 bên dưới là lịch sử.

**Tiến độ hiện hành sau rà soát V134 — lộ trình hợp nhất (06/12/2026):** 57 mục: 37 có dấu vết/luồng mã nguồn (29 theo anchor/hồ sơ, 8 truy vết bổ sung; không đồng nghĩa hoàn thành), 12 thiếu phạm vi, 1 cần đối chiếu hợp đồng R090, 3 chính sách mở, 4 QA mở. Thay phương án chia V135–V137 bằng một đợt phát triển V135 (12 mục theo cụm phụ thuộc + R090 và quyết định chính sách) và một đợt nghiệm thu tổng thể; chỉ tạo V136 nếu có sửa code. [Sơ đồ phụ thuộc, ma trận tiến độ và kế hoạch V135](https://github.com/Tidi6969/DCAD/blob/main/Assessments/TidiDcad-V135-Integrated-Plan.md) · [Đánh giá lại mã nguồn V134](https://github.com/Tidi6969/DCAD/blob/main/Assessments/TidiDcad-V134-Source-Reassessment.md). Graphifyy/Windows/CAD NotVerified; sơ đồ hiện tại là đối chiếu thủ công. V134 vẫn là bản hiện hành; chưa tạo V135. Các mốc bên dưới giữ nguyên lịch sử.

**Mốc phát triển V134 (06/12/2026):** R004 thống nhất root C++ và dispatcher PowerShell, kiểm manifest trước render, bảo vệ đường dẫn Catalog/log; giữ dữ liệu và trust. 100 root datasets: 2964 model/static checks, 1600 compile-time assertions + 2761 hồi quy mỗi GCC/Clang; SQLite history 24/24, payload 335/335. 57 mục vẫn 32 có mã nguồn, 25 mở; R004 PARTIAL. Windows/CAD/Graphifyy NotVerified. [Hồ sơ V134 và bước kế tiếp](https://github.com/Tidi6969/DCAD/blob/main/Assessments/TidiDcad-V134.md). Bản nguồn qua ChatGPT, chưa production.

**Mốc phát triển V133 (06/12/2026):** sửa lọc lịch sử ZIP R026/R106 theo 300 bản ghi phù hợp từng nền tảng, đọc snapshot và xóa trạng thái cũ khi lỗi; không thay schema hoặc quyền phát hành. Portable 1307 ca mới + 1352 hồi quy mỗi GCC/Clang; SQLite 24/24; payload 334/334. Chỉ mục 57 mục vẫn 32 có mã nguồn, 25 mở; Windows/CAD/Graphifyy NotVerified. [Hồ sơ V133 và yêu cầu rà soát mới](https://github.com/Tidi6969/DCAD/blob/main/Assessments/TidiDcad-V133.md). Bản nguồn qua ChatGPT, chưa production.

**Mốc phát triển V132 (06/12/2026):** lịch sử ZIP ghi và lọc nền tảng, bảo toàn lịch sử cũ, cải tiến thông tin bảo mật và chặn khôi phục PFX cũ ghi đè PFX hiện hành. Portable 188 ca mới + 1164 hồi quy mỗi GCC/Clang; SQLite 10/10, cấu trúc 32/32, payload 334/334. Chỉ mục 57 mục: 32 có mã nguồn, 9 partial, 9 located, 4 QA open, 3 policy open. Windows/CAD/Graphifyy NotVerified. [Hồ sơ V132](https://github.com/Tidi6969/DCAD/blob/main/Assessments/TidiDcad-V132.md).


**Mốc phát triển V131 (06/12/2026):** bổ sung tiếp nhận Gate build độc lập có xác nhận Pending, lịch sử/khôi phục Gate, mở kho Add-in đúng nền tảng, xử lý trùng khi ký và lưu trữ nguồn chưa ký. Portable 55 ca mới + 1109 hồi quy mỗi GCC/Clang; 37 kiểm tra cấu trúc; payload 333/333. Chỉ mục 57 mục: 30 có mã nguồn, 11 partial, 9 located, 4 QA open, 3 policy open. Windows/CAD/Graphifyy NotVerified. [Hồ sơ V131](https://github.com/Tidi6969/DCAD/blob/main/Assessments/TidiDcad-V131.md).


**Mốc phát triển V130 (06/12/2026):** triển khai năm mục OPEN cũ: Tab 2 độc lập (R002), mở/xuất nguồn Gate (R036/037), gói sao lưu/khôi phục Add-in (R056/057). Hồi quy 1109/1109 mỗi GCC/Clang, 45 kiểm tra cấu trúc và payload 333/333. Còn 15 partial, 9 located, 4 QA open, 3 policy open; Windows/CAD/Graphifyy NotVerified. Chưa phải bản hoàn chỉnh. [Hồ sơ V130](https://github.com/Tidi6969/DCAD/blob/main/Assessments/TidiDcad-V130.md).


**Mốc phát triển V129 (06/12/2026):** Bổ sung ký phê duyệt Gate/Add-in sau xác nhận nghiệm thu độc lập, khôi phục phiên bản Add-in, ngừng/khôi phục phát hành và chọn Runtime đúng nền tảng. Portable 32 ca mới + 1077 hồi quy mỗi GCC/Clang; payload 333/333. Đối chiếu nguồn 57 mục: 17 present, 4 changed, 15 partial, 9 located, 4 QA open, 5 open, 3 policy open. Windows/CAD/Graphifyy NotVerified. Chưa hoàn thiện toàn bộ phạm vi, không phải production. [Hồ sơ V129](https://github.com/Tidi6969/DCAD/blob/main/Assessments/TidiDcad-V129.md).


**Mốc phát triển V128 (06/12/2026):** D37 tạo đề nghị phê duyệt Runtime chưa ký; D39 thêm xác minh phê duyệt độc lập, kích hoạt và lưu phiên bản Add-in V2; Tab 2/5 nối dịch vụ xuất ZIP V2 theo nền tảng, License và các thành phẩm được phê duyệt. Portable 63 ca mới + 1014 hồi quy mỗi GCC/Clang, payload 333/333. Windows/PowerShell/CAD/Graphifyy NotVerified; issuer, nghiệm thu độc lập, đầy đủ vòng đời V2 và rà đủ 57 mục còn mở. Không phải production. [Hồ sơ V128](https://github.com/Tidi6969/DCAD/blob/main/Assessments/TidiDcad-V128.md). Chỉ metadata.


**Mốc phát triển V127 (06/12/2026):** Tab 3 mở rộng Runtime thành 7 quan sát, thêm License sai máy, hết hạn và sai chữ ký trong vùng QA; ràng buộc hash và từ chối báo cáo thiếu ca. Portable 58 ca mới + 956 hồi quy mỗi GCC/Clang; SQLite 8/8; Windows/PowerShell/CAD/Graphifyy NotVerified. Chưa hoàn thiện issuer phê duyệt, kích hoạt Add-in V2 và xuất ZIP V2; chưa rà đủ 57 hạng mục, không phải bản production. [Hồ sơ V127](https://github.com/Tidi6969/DCAD/blob/main/Assessments/TidiDcad-V127.md). ZIP nguồn bàn giao qua ChatGPT, chỉ metadata.


**Mốc phát triển V126 (06/12/2026):** Tab 4 ký lô ứng viên Add-in V2 (tối đa 20 file) từ Integration chính thức, kiểm tra catalog và chữ ký, lưu lô riêng và lịch sử; giữ V1/QA. Portable 158 ca mới + 798 hồi quy mỗi GCC/Clang, SQLite query 8/8; Windows/CAD/PowerShell/Graphifyy NotVerified. V126 mới hoàn thiện phần ứng viên; Tab 2/5 vẫn xuất V1, chưa xuất ZIP V2 hoặc kích hoạt Add-in V2. D37 full Runtime/issuer và phê duyệt Add-in còn mở. [Hồ sơ V126](https://github.com/Tidi6969/DCAD/blob/main/Assessments/TidiDcad-V126.md). ZIP nguồn bàn giao qua ChatGPT; chỉ metadata.


**Mốc phát triển V125 (06/12/2026):** D38 xuất Integration V2 chính thức chỉ từ Gate D37 đã công bố và xác minh phê duyệt gốc, domain chữ ký riêng, kiểm tra cả sáu file, kho V2 tách V1/QA. Portable 212 ca mới + 586 hồi quy mỗi GCC/Clang; Windows/CAD/PowerShell/Graphifyy NotVerified. Chưa có issuer phê duyệt production đủ điều kiện; chưa ký Add-in hàng loạt và phát hành. [Hồ sơ V125](https://github.com/Tidi6969/DCAD/blob/main/Assessments/TidiDcad-V125.md). ZIP nguồn bàn giao qua ChatGPT, chỉ metadata.


**Mốc phát triển V124 (06/12/2026):** Tab 3 nối chuẩn bị/khởi động/kiểm tra phiên Runtime và xác minh phê duyệt đã ký vào giao diện. Probe V2 thêm ca thiếu License riêng, đối chiếu PID, giữ V1 với phạm vi cũ. Portable 53 ca mới + 533 hồi quy mỗi GCC và Clang, CMake 20/20; Windows/PowerShell/CAD/Graphifyy NotVerified. Chưa có issuer production và ma trận Runtime đầy đủ; không coi D37 hoàn thành. [Hồ sơ V124](https://github.com/Tidi6969/DCAD/blob/main/Assessments/TidiDcad-V124.md). ZIP nguồn bàn giao qua ChatGPT, chỉ metadata.


**Mốc phát triển V123 (06/12/2026):** D37 bổ sung phiên Runtime QA Prepare/Launch/Review ràng buộc Gate Pending, Host, D39 signed job, QA License và challenge; build probe từ Client QA đã xuất. CMake 20/20, 533 ca hồi quy C++ trên mỗi GCC và Clang; Windows/PowerShell/CAD/Graphifyy NotVerified. Chỉ xác minh phê duyệt bên ngoài đã có, chưa cấp phê duyệt production hoặc hoàn thành negative matrix. Workflow CLI, chưa tích hợp GUI mới. [Hồ sơ V123](https://github.com/Tidi6969/DCAD/blob/main/Assessments/TidiDcad-V123.md). ZIP nguồn bàn giao qua ChatGPT; chỉ metadata.


**Mốc V122 ngày 06/12/2026 — bản nguồn bổ sung:** ký và xác minh Add-in V2 QA, biên bản ký ràng buộc ZIP Integration và hash thành phẩm, sửa chặn xuất V2 ngoài 2022. Portable 319/319, hồi quy V1 131/131, Gate contract 30/30 trên GCC và Clang; Windows/AuthentiCode/CAD/Graphifyy NotVerified. [Hồ sơ V122](https://github.com/Tidi6969/DCAD/blob/main/Assessments/TidiDcad-V122.md) lưu riêng theo SHA-256, giữ lịch sử 05/12 vì ZIP khác. Baseline phát triển của ZIP mới là V121. Tiếp theo Runtime và phê duyệt D37. Không phải production; chỉ metadata.


**Mốc phát triển V122 (05/12/2026):** Tab 4 bổ sung ký Add-in V2 phục vụ Runtime QA, xác minh hợp đồng Integration và danh mục Feature, dùng danh tính ký riêng của nền tảng; lưu thành phẩm tại kho QA riêng. Portable 244/244, hồi quy V1 131/131, SQLite chỉ đọc 6/6 trên GCC và Clang; Windows/Authenticode/CAD/Graphifyy NotVerified. Giữ Gate DLL và production V1. Chữ ký QA chưa phải điều kiện đủ để phát hành production. [Hồ sơ V122](https://github.com/Tidi6969/DCAD/blob/main/Assessments/TidiDcad-V122.md). Tiếp theo: bằng chứng Runtime và phê duyệt D37. ZIP nguồn bàn giao qua ChatGPT, chỉ đồng bộ metadata.


**Mốc phát triển V121 (05/12/2026):** D38 xuất Integration V2 dành riêng cho Runtime QA, ký bằng danh tính Gate đúng nền tảng, tách kho QA khỏi production. Kiểm thử portable 175/175, hồi quy V1 131/131 trên GCC và Clang; Windows/CAD/Graphifyy NotVerified. Production D38, ký Add-in V2 và bằng chứng Runtime vẫn chưa hoàn thiện. [Hồ sơ V121](https://github.com/Tidi6969/DCAD/blob/main/Assessments/TidiDcad-V121.md). ZIP nguồn bàn giao qua ChatGPT, chỉ đồng bộ metadata.


**Mốc phát triển V120 (05/12/2026):** D37 bổ sung giao diện công bố và xác minh Gate V2 chính thức, chưa có luồng tạo bằng chứng Runtime/phê duyệt production hoàn chỉnh. QA portable PASS; Windows/CAD/Graphifyy NotVerified. Chủ dự án chuyển sang phát triển tiếp trước nghiệm thu tích hợp. [Hồ sơ V120](https://github.com/Tidi6969/DCAD/blob/main/Assessments/TidiDcad-V120.md). Chỉ metadata; ZIP nguồn bàn giao qua ChatGPT, chưa phát hành production.


**Tiến độ nghiệm thu hiện hành — V119 (04/12/2026):** Chủ dự án xác nhận Build V117 OK, Build Gate chung V118 OK và Build từ giao diện V119 OK; đã ký Gate AutoCAD 2025 vào Pending, kiểm tra chữ ký/Host và xác nhận QA11.5 PASS trên bản sao QA. Chưa công bố Gate V2, chưa nghiệm thu CAD Runtime, Integration V2 và toàn hệ thống. [Ma trận nghiệm thu từng chức năng V119](https://github.com/Tidi6969/DCAD/blob/main/Assessments/TidiDcad-V119.md) — cập nhật mỗi lần chủ dự án báo PASS. [Hồ sơ V100](https://github.com/Tidi6969/DCAD/blob/main/Assessments/TidiDcad-V100.md) và nội dung V68 dưới đây là lịch sử, không phải baseline phát triển mới nhất. ZIP V119 chưa xác minh trên GitHub; chỉ đồng bộ metadata.


**Baseline duy trì hiện tại: V68 (kế thừa V61)** — giữ 01–06, chủ dự án xác nhận Setup V68 OK và hạng mục 08 SMBIOS 2/3 OK ngày 28/11/2026. Hạng mục 07 và 09 tạm dừng, System Check tạm hoãn. V59 vẫn là bản có bằng chứng xác nhận các ca SEC-AT với Dtscr V121 trên AutoCAD 2022; không suy rộng sang mọi host. Chi tiết theo Plan STD-20.

| STT | Hạng mục bảo mật | Trạng thái / quyết định |
| --- | --- | --- |
| 1 | Chữ ký số License (LIC-04) | Giữ nguyên |
| 2 | Khóa bản quyền theo máy (LIC-02) | Giữ nguyên |
| 3 | Phân quyền Feature (LIC-03) | Giữ nguyên |
| 4 | Chống thay thế Gate (SEC-02) | Giữ nguyên |
| 5 | Ký số bộ bàn giao (SEC-03) | Giữ nguyên |
| 6 | Chống sửa Add-in (SEC-AT) | V59 — đã triển khai; các ca chính Dtscr V121 / AutoCAD 2022 được chủ dự án xác nhận |
| 7 | Chống lùi đồng hồ (SEC-07) | **Tạm dừng phát triển** — đã khảo sát, chưa code |
| 8 | Machine Identity V2 (cải tiến LIC-02) | SMBIOS 2/3; triển khai từ V60/V61, kế thừa V68; chủ dự án xác nhận OK ngày 28/11/2026 (UserReportedWorking=YES); log riêng từng ca Windows/CAD NotVerified. |
| 9 | DCAD Feature-Bound Execution (FBE) — chống bỏ qua Gate | Tạm dừng tại 09.3 theo yêu cầu chủ dự án 28/11/2026; giữ lịch sử 09.1–09.2 đã duyệt hướng nghiên cứu, chưa duyệt thiết kế, chưa code/test/tích hợp. Giữ nguyên V68; chỉ tiếp tục khi chủ dự án yêu cầu. |

**Quyết định:** giữ cơ chế kiểm tra thời hạn License hiện hành. Không bổ sung đồng hồ ảo, TPM, file trạng thái thời gian hoặc dịch vụ nền. Chỉ tiếp tục 07 khi chủ dự án yêu cầu. System Check tạm hoãn. FBE không thay Gate hoặc các lớp bảo mật hiện hữu; phải duyệt ma trận tác động, quản lý khóa, tương thích, phân quyền, build/phát hành và rollback trước tích hợp.

**Trạng thái xác minh:** chủ dự án báo V59 build OK, Dtscr V121 ký/chạy OK, ARX chưa ký bị từ chối ADDIN_PE_INVALID, ARX bị sửa bị từ chối ADDIN_SIGNATURE_INVALID, khôi phục bản gốc OK. Ca build/ký lại giữ Gate/License chưa có log riêng; không suy diễn nghiệm thu mọi host hoặc chống sửa tuyệt đối. ZIP V59/V121 trên GitHub chưa xác minh. Không sửa code hay tăng phiên bản trong lần cập nhật trạng thái này.

**Ghi nhận 28/11/2026:** Chủ dự án xác nhận hạng mục 08 SMBIOS 2/3 OK; ghi nhận nghiệm thu theo phản hồi, không thay log kiểm thử riêng từng trường hợp hoặc CAD host. V68 là baseline duy trì theo xác nhận Setup trước đó; ZIP V68 và phát hành production trên GitHub chưa xác minh. Chỉ đồng bộ trạng thái, không sửa code hay tăng version.

**Plan chính thức:** [Quy ước 20](https://github.com/Tidi6969/QuyUoc/blob/main/20_Quy_uoc_ban_giao_key_Addin.md). Tuân thủ [quy ước 18](https://github.com/Tidi6969/QuyUoc/blob/main/18_Karpathy_Guidelines_cho_AI_lap_trinh.md).
