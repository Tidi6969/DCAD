# TidiDcad — Sơ đồ và tiến độ hợp nhất sau V134

Ngày 06/12/2026 (UTC+7). Baseline phát triển: V134, hồ sơ SHA-256 f66ca11a566865912a4693510d450b22a9ccd67362912ee08db9d2ea76a9e7be. Căn cứ [đánh giá lại 57 mục V134](TidiDcad-V134-Source-Reassessment.md), [hồ sơ V134](TidiDcad-V134.md), [STD-22 V1.3](https://github.com/Tidi6969/QuyUoc/blob/main/22_Quan_ly_Gate_da_nen_tang_Tam_thoi.md), STD-18 V1.5, STD-19 V1.1, STD-16/17/20. Chỉ cập nhật kế hoạch/tiến độ; chưa sửa source, chưa tạo V135. Không thay thế kết quả QA lịch sử V119.

## 1. Tiến độ hiện tại (57 mục, không đếm trùng)

| Trạng thái | Số | ID |
|---|---:|---|
| SOURCE_EVIDENCE — có luồng/vị trí source, không phải đủ nghiệp vụ | 37 | R002, R021, R025, R026, R029, R036, R037, R038, R039, R044, R045, R047, R048, R049, R050, R052, R053, R058, R059, R063, R064, R076, R079, R082, R091, R096, R097, R100, R101, R106, R108, R114, R116, R122, R123, R124, R125 |
| PARTIAL — thiếu phạm vi | 12 | R004, R034, R043, R046, R054, R055, R056, R057, R062, R066, R075, R095 |
| CONTRACT_REVIEW — phương thức đã đổi | 1 | R090 |
| POLICY_OPEN | 3 | R015, R094, R118 |
| QA_OPEN | 4 | R117, R127, R129, R130 |
| Tổng | 57 | |

37/57 (64,9%) là chỉ số nhận diện mã nguồn, không phải % hoàn thành. Trong 37, 29 giữ trạng thái theo anchor/hồ sơ, 8 truy vết thêm; vẫn phải đối chiếu đủ yêu cầu và regression. Không chuyển PASS hoặc xóa kết quả lịch sử chỉ vì đổi phân loại. Chỉ mục cũ 32/57 được giữ như mốc lịch sử, dùng bảng trên cho kế hoạch hiện hành. Build/Load/Runtime V134 và Graphifyy chưa được nghiệm thu theo hồ sơ. Không xác nhận mới các test cũ.

## 2. Sơ đồ phụ thuộc và cổng thực hiện

Sơ đồ thủ công tổng hợp từ hồ sơ truy vết source V134, không phải output Graphifyy. GR02–GR08/STD-19 NotVerified; R130 phải xử lý từ đầu, không chờ đến cuối. Màu xanh chỉ biểu thị có source hoặc baseline đã xác định; đỏ là công việc/cổng mở, không biểu thị chưa viết bất kỳ code nào.

```mermaid
flowchart TD
    S["V134 — 37 mục có dấu vết source"] --> P["Chốt R015/R094/R118; đối chiếu R090"]
    S --> G["R130 — Graphifyy baseline / kiểm tra quan hệ"]
    P --> A["A: R004/R095 — root + PlatformId/resolver"]
    G --> A
    A --> B["B: R043/R046 — danh tính Gate/Add-in"]
    B --> C["C: R054/R055/R056/R057 — backup/restore/recovery"]
    A --> T["R034 — trạng thái bảo mật"]
    B --> T
    C --> T
    B --> D["D: R062/R066 — ký lô và vòng đời Add-in"]
    T --> D
    D --> L["R075 — License / kho chính thức / ZIP Tab 2+5"]
    A --> L
    C --> F["V135 — tích hợp + QA nguồn cuối"]
    L --> F
    P --> F
    F --> H["R130 — graph final + diff"]
    H --> Q["R117/R129/R127 — Windows/CAD/UI/ZIP nghiệm thu"]
    Q --> Z["57/57 chỉ khi đủ bằng chứng"]
    classDef source fill:#e6f4ea,stroke:#188038,color:#14532d;
    classDef open fill:#fde8e8,stroke:#b91c1c,color:#7f1d1d;
    class S source;
    class P,G,A,B,C,T,D,L,F,H,Q,Z open;
```

Mũi tên là quan hệ cần kiểm tra và thứ tự tích hợp đề xuất, không phải call graph tự động. R034 tổng hợp trạng thái từ A/B/C và dữ liệu công bố thực tế, không tự cấp quyền ký. D và L phụ thuộc danh tính/đường dẫn/Host trust; C cần hoàn thiện và QA trước khi coi toàn bộ nền tảng sẵn sàng. R130 là cổng xuyên suốt, không phải bước bổ sung hình minh họa.

## 3. Bước 1 — V135, một đợt code hợp nhất

| Nhóm | ID | Thay đổi dự kiến | Tiêu chí kiểm chứng |
|---|---|---|---|
| A | R004 | Đồng bộ root/resolver giữa Catalog, GateStore/PlatformRegistry, PowerShell, V1/V2, kho ký và xuất | Một PlatformId đúng đường dẫn; không fallback sai; root khác vẫn giữ dữ liệu |
| A | R095 | Danh mục nền tảng động thay danh sách giới hạn cứng trong quản lý danh tính; giữ 27 hồ sơ cũ | Thêm/đổi tên target không SDK, giữ ID, từ chối trùng/sai; không tự phê duyệt Host |
| B | R043 | Thiết lập/kiểm tra/đổi mật khẩu danh tính Gate theo nền tảng | Khóa riêng đúng vai trò, không tạo đè; sai target/mật khẩu bị từ chối |
| B | R046 | Đồng bộ luồng tương ứng Add-in | Tách danh tính Gate/Add-in; giữ fingerprint |
| C | R054 | Sao lưu Gate từ danh mục/danh tính thực tế | Một gói RootAuthority + các Gate; đủ dữ liệu hợp lệ, bảo vệ khóa, nằm ngoài root |
| C | R055 | Khôi phục Gate và recovery cùng resolver | Từ chối xung đột/nhầm target, bảo toàn khóa hiện hành, rollback khi lỗi |
| C | R056 | Sao lưu Add-in theo danh mục động | Gói độc lập, không lẫn Gate/Licensecc, bao phủ danh tính mới và cũ |
| C | R057 | Khôi phục Add-in đồng bộ | Xác minh gói, fingerprint, vai trò, xung đột và giao dịch |
| A (hoàn tất sau B/C) | R034 | Đồng bộ thông tin bảo mật Tab 3 | Phân biệt đăng ký, hiện diện, danh tính đã kiểm tra, Pending và đã phê duyệt; không coi hiện diện là trust |
| D | R062 | Hoàn thiện chọn/bỏ chọn hợp lệ, xử lý trùng, ký lô, lịch sử | Ca lô hỗn hợp, hủy, sai target, lỗi giữa chừng, không mất bản tốt |
| D | R066 | Hoàn thiện ngừng/khôi phục và xử lý nguồn chưa ký theo chính sách hiện hành | Kho đúng target, giữ lịch sử, không tự xóa vĩnh viễn hoặc đổi chính sách |
| D | R075 | Đồng bộ danh mục Tool/Feature/License với kho V1/V2 và dịch vụ ZIP Tab 2/5 | License không bị buộc theo CAD; quyền cấp mới phân biệt với quyền cũ; thiếu/sai artifact bị chặn; mỗi máy một ZIP |

Cụm A/B/C + R034 = 9 mục, D = 3 mục. Không đóng gói từng cụm thành version riêng. Checkpoint GitHub sau mỗi cụm thực sự sửa, kèm diff/phạm vi/QA/NotVerified; chỉ đóng trạng thái khi có bằng chứng. Không tự nhận sẽ hoàn tất cả 12 mục nếu gặp HARD STOP.

### Điều kiện trước khi sửa các luồng phụ thuộc chính sách
- R015: quyết định việc giữ ID Feature không tái sử dụng sau xóa hoàn toàn hoặc phương án tương đương; không tự đổi chính sách/nút xóa hiện hành.
- R094/R118: chốt hợp đồng bằng chứng Host thực tế (vendor/product/version/architecture, chữ ký và phê duyệt theo Root); không coi đăng ký CAD hoặc SDK là bằng chứng tin cậy. Giữ cổng kiểm tra đã duyệt cho đến khi có quyết định.
- R090: xác nhận yêu cầu Inspector SDK diagnostic thay vì tải Gate, đối chiếu với R097; kiểm tra kết quả V1/V2 và ca âm. Không tự bỏ yêu cầu trust trước load.
- R075: nếu trạng thái ngừng phát hành giữa các CAD chưa có quy tắc tổng hợp được duyệt, phải chốt trước thay đổi đó; không tự thay phạm vi Licensecc.
- Có thể thực hiện phần không phụ thuộc quyết định trước, không tự chọn chính sách hoặc giảm cổng để gộp phiên bản.

### Bất biến / QA nội bộ
Giữ ToolId, Feature, CustomerId, MachineId, khóa và dữ liệu thật, Licensecc/MachinePolicy 3, cấu trúc kho, hợp đồng Integration sáu file, Gate DLL chung, V1/V2 và bản chính thức hiện có. Chỉ dùng dữ liệu thử cách ly. 27 target ban đầu giữ nguyên, không ZWCAD 2027. Đọc baseline thực tế; STD-18/19/22 và quy ước liên quan; review tác động trực tiếp/gián tiếp; yêu cầu 100 lượt rà logic, tự sửa/retest tối đa 100 vòng theo HARD STOP, ghi số thực tế không đồng nhất số fixture với số review. QA từng cụm rồi QA hồi quy trên đúng nguồn cuối; rà lại cả 37 mục có source. Khi thiếu môi trường Graphifyy phải ghi NotVerified, không tạo output giả. Đóng gói V135 một lần khi đủ điều kiện bàn giao source; nếu thiếu cổng bắt buộc chỉ được giao source chờ thử, không công bố production.

## 4. Bước 2 — Nghiệm thu hợp nhất (không mặc định tạo V136)
- R130 thực hiện baseline/final graph xuyên suốt; xác minh phiên bản pin, phạm vi/ignore, điểm mù, lưu chứng cứ theo STD-19 tại nơi được phép.
- R117: MSVC/Setup/PowerShell, thao tác thật năm tab, dữ liệu/khóa cách ly, Gate/Client/Integration, ký, cấp phép, ZIP và hồi quy từng CAD đã duyệt; bảo toàn kết quả lịch sử V119 nhưng test lại đúng nguồn.
- R129: UI, DPI, resize, focus, ESC, lựa chọn và luồng lỗi; không nút giả.
- R127: nghiệm thu gói cuối đúng cấu trúc, hash, build artifacts và phát hành thử mỗi máy; không nhầm ZIP nguồn với Setup/bản production.
- Chỉ tạo V136 nếu QA phát hiện lỗi cần sửa source; lỗi thì review, sửa, QA lại, đồng bộ GitHub. Nếu chỉ cập nhật kết quả nghiệm thu, giữ nguyên số version.

## 5. Mục tiêu (không phải kết quả)
V135: xử lý/đối chiếu 53 mục nghiệp vụ và nguồn (37 + 12 + 1 + 3), phụ thuộc quyết định chính sách, đủ bằng chứng và review; bốn ID QA thực hiện xuyên suốt và chốt ở nghiệm thu. 57/57 chỉ khi các yêu cầu áp dụng có bằng chứng đạt, không suy từ số test. V134 vẫn là bản hiện hành. Kế hoạch này thay thế đề xuất chia V135–V137 về mặt lộ trình, không ghi đè lịch sử.
