# KCT Steel Tools — Plugin SketchUp cho kết cấu thép

![KCT Steel Tools](images/banner.jpg)

🇻🇳 [Tiếng Việt](#tiếng-việt) · 🇬🇧 [English](#english)

> Liên hệ mua bản quyền / License: **Nguyễn Chí Trung** · SĐT/Zalo **0977 720 691** · Facebook <https://www.facebook.com/chitrung.name.vn>

### Hình ảnh / Gallery

Mọi hình dưới đây đều dựng tự động bằng **tab DC** từ thông số mặc định. Mỗi quy cách thép một màu, đúng như trong SketchUp.
*All models below were generated automatically by the **DC tab** from default parameters; each steel size has its own colour, as shown in SketchUp.*

| | |
|:---:|:---:|
| ![Trụ đỡ 4 cột](images/tru_do.jpg) | ![Giàn không gian 4 cánh](images/gian.jpg) |
| **Trụ đỡ 4 cột, giằng ống chữ X** · *4-column support tower, X pipe bracing* | **Giàn không gian 4 cánh** · *4-chord space truss* |
| ![Cầu thang thẳng](images/cau_thang.jpg) | ![Chiếu nghỉ / sàn thao tác](images/chieu_nghi.jpg) |
| **Cầu thang thẳng, dầm C, bậc tấm nhám** · *Straight stair, C stringers, chequer-plate treads* | **Chiếu nghỉ / sàn thao tác có lan can** · *Landing / platform with railings* |
| ![Khung băng tải](images/bang_tai.jpg) | ![Lan can gấp khúc](images/lan_can.jpg) |
| **Khung băng tải: con lăn, lối đi, lan can** · *Conveyor frame: idlers, walkway, railings* | **Lan can theo đường gấp khúc** · *Railing along a polyline* |
| ![Thang xoắn quanh silo](images/thang_xoan.jpg) | ![Gối đỡ](images/goi_do.jpg) |
| **Thang xoắn quanh silo** · *Spiral stair around a silo* | **Gối đỡ có bu lông, sườn** · *Bearing with bolts and stiffeners* |

---

## Tiếng Việt

### Giới thiệu

**KCT Steel Tools** là plugin cho SketchUp, viết cho kỹ sư và đơn vị thiết kế, chế tạo kết cấu thép. Mục tiêu: dựng mô hình thép **nhanh, đúng quy cách và đủ thông tin để chế tạo**. Từ cây thép đơn lẻ đến cả cụm trụ, giàn, cầu thang; rồi thống kê vật tư, tối ưu cắt và ra bản vẽ gia công ngay trong SketchUp.

Mỗi cấu kiện vẽ bằng KCT Steel đều là **thép thật có thông tin**: loại tiết diện, quy cách, mác thép, khối lượng, chiều dài. Nhờ vậy thống kê, tô màu, thay vật tư, cắt thép và xuất bản vẽ luôn khớp với mô hình.

### Chức năng chính

#### 1. Tạo mẫu & Kho thép
- **Thép hình:** I, H (cánh đều / lệch), C, U, L (đều / lệch), V, T, Z, chữ thập; thép hộp vuông / chữ nhật, ống tròn, thanh đặc, thép dẹt, bản thép PL-t, tấm nhám.
- **Tiết diện tổ hợp và tuỳ chỉnh:** vẽ face bất kỳ rồi lưu thành mẫu trong Kho, kể cả tiết diện có lỗ.
- **Tôn sóng:** khổ tự co theo số sóng, đúng các mẫu thị trường.
- **Đường ống công nghệ:** ống, co, tê, bích, van các loại, phụ kiện, gối đỡ ống, thiết bị.
- **Kho thép theo dự án:** lưu, sửa, áp dụng mẫu; mỗi quy cách một màu riêng; nhập / xuất kho giữa các dự án.
- **Gõ quy cách theo tiền tố:** H, I, C, U, L, V, Z, T, BOX, SQ, PIPE, ROD, PL, FB… Gõ `H300x150x6.5x9` là có thép H đúng kích thước.

#### 2. Vẽ & dựng hình
- **Vẽ theo line:** chọn đường tim, thép tự dựng đúng hướng bụng / cánh; có Follow me cho đường cong.
- **Thay thế vật tư hàng loạt**, dựng ống tự động, rải đều theo line, đặt trên mặt phẳng.
- **Hàn đường**, tạo face, tăng số đoạn cong.

#### 3. Tab DC — cụm cấu kiện tham số
Chèn cả cụm kết cấu bằng thông số, sửa số là **tự dựng lại**:
- **Trụ đỡ** 4 cột và 2 cột, chân cột tự do, cao độ chân riêng; giằng ống hoặc thép hình; nút ống–bản mã đúng chuẩn (lồng 200, cách mép 20).
- **Giàn:** giàn không gian 4 cánh, giàn phẳng 2 cánh; dốc; nhiều kiểu thanh xiên (Pratt, Howe, Warren); giằng mặt trên / dưới; các thanh áp sát, không khe hở.
- **Dầm** và liên kết đầu: bản mã đầu, fin plate, khoét góc, mối nối, lỗ và bu lông thật.
- **Cầu thang thẳng, chiếu nghỉ / sàn thao tác, lan can** (thẳng, gấp khúc, khép kín, có co cút), **thang xoắn** quanh silo, **thang leo có lồng**, **khung băng tải**, **gối đỡ** cố định / trượt.
- **Bật / tắt chi tiết phụ:** bu lông, bản đế, bản mã, tôn chắn chân, co cút.
- **Sàn lắp sau:** tấm sàn tự cắt ngàm quanh cột và bản đế, khoảng hở chỉnh được.
- **Vẽ bằng chuột có xem trước:** bấm điểm là dừng tại điểm đó; gõ số thì lấy hướng chuột với chiều dài vừa gõ.
- **Thay vật tư riêng 1 cấu kiện trong cụm:** chọn từ ngoài cụm, có xem trước; bản mã và cấu kiện liên quan tự tính lại.
- **Phân quyền** từng thao tác và từng mẫu cụm theo tài khoản.

#### 4. Chỉnh sửa & biến đổi
- **Dời chùm điểm** kiểu ABF, gõ số chính xác ở ô Measurements.
- Quay theo mặt, chỉnh góc 2 cạnh, scale theo đường chuẩn, kéo giãn hàng loạt.
- Đặt trục theo đối tượng hoặc đặt lại trục gốc; đổi Group ↔ Component; phá và gom nhóm.

#### 5. Gia công thép
- **Đục lỗ tròn**: lỗ bu lông = Ø bu lông + 2 mm.
- **Cắt Trim** thép, cắt ngàm, cắt xéo; **bo / vát góc** tại đỉnh; **bo / vát cạnh 3D**.
- **Guide cách đều mép** để chia lỗ, bố trí chi tiết.

#### 6. Đo kích thước
- Dim góc, Dim nhanh theo X/Y/Z, Dim phủ bì.

#### 7. Thống kê vật tư (MTO)
- Thống kê toàn model hoặc **chỉ đối tượng đang chọn**, kể cả cấu kiện bên trong cụm DC.
- Bảng có **tiêu đề cố định, lọc theo từng cột, sắp xếp A→Z / Z→A**.
- Tự cập nhật theo nhịp tuỳ chỉnh (mặc định 30 giây) hoặc bấm cập nhật tay.
- Xuất **Excel / CSV**.

#### 8. Bản vẽ & xuất file
- **Layout bản vẽ chuyên nghiệp:** nhiều hình chiếu, nhiều trang, khung tên; Dim tự động hoặc thủ công; ghi chú; xuất **PDF, DXF, SVG, PNG**.
- **Cutting thép hình:** tối ưu cắt từ cây 6 m / 12 m (trộn được nhiều chiều dài). **Cho phép nối thép**: ghi rõ đoạn nối với cây nào và chiều dài cả chi tiết. Tính phế liệu và phần dư lưu kho.
- **CNC thép tấm:** xếp tấm theo hình thật để tiết kiệm phôi.
- **Chi tiết gia công:** gom các chi tiết giống nhau 100%; thép bị cắt ngàm / xéo tự có 3 hình chiếu.
- View 2D nhanh và Dim 2D; tạo Scene tự động; xuất CAD cho CNC; sắp xếp phôi XY.
- **Video phương án lắp dựng:** trình tự lắp từng bước, có phụ đề, xuất video.

#### 9. AI thiết kế
- Đọc bản vẽ kết cấu (PDF / DWG / ảnh), bóc tách vật tư, **tự dựng mô hình 3D** trong SketchUp.
- Tự kiểm tra định vị, va chạm, khe hở; ghi Dim đối chiếu bản vẽ.

#### 10. Quản lý & dọn dẹp
- **Đặt tên & Tag** hàng loạt; **tìm và chọn theo tên** (`Part-57`, `Part-5*`, `Part-10..20`).
- Quản lý Tag, chọn thông minh, thay thế văn bản.
- Xoá nhanh dim / guide / line; Model Cleaner; sửa đường dẫn SketchUp; dọn dẹp ABF.

#### 11. Bản quyền, tài khoản & cập nhật
- Kích hoạt bản quyền theo máy; hạn sử dụng kiểm tra online.
- **Tài khoản và phân quyền:** Admin, Quản lý, User; bật / tắt từng chức năng cho từng tài khoản.
- **Tự cập nhật** từ kho này. Gói được kiểm chữ ký số và mã hoá trước khi cài. Bản bắt buộc phải cập nhật mới dùng tiếp được.

### Cài đặt
1. Tải gói `.rbz` mới nhất trong thư mục [`releases/`](releases/).
2. SketchUp › **Extensions › Extension Manager › Install Extension…** › chọn tệp `.rbz`.
3. Khởi động lại SketchUp, mở **KCT Steel Tools** trên thanh công cụ, vào tab **Bản quyền** và gửi **Machine ID** cho tác giả để nhận mã kích hoạt.

Từ đó về sau plugin tự báo khi có bản mới (tab **Bản quyền › Cập nhật phần mềm**).

### Kho này chứa gì
- `manifest.json`: thông tin phiên bản mới nhất, có **chữ ký số**.
- `releases/`: gói cài đặt `.rbz` **đã mã hoá**.

Kho **không chứa mã nguồn**. Trước khi cài, plugin kiểm tra chữ ký, mã SHA-256 và nội dung gói; gói không hợp lệ bị từ chối.

### Bản quyền & liên hệ
Plugin cần **kích hoạt bản quyền** mới sử dụng được. Liên hệ mua bản quyền, hỗ trợ, đặt chức năng riêng:

- **Nguyễn Chí Trung**
- SĐT / Zalo: **0977 720 691**
- Facebook: <https://www.facebook.com/chitrung.name.vn>

---

## English

### Overview

**KCT Steel Tools** is a SketchUp extension built for steel-structure engineers, designers and fabricators. The goal is to model steel **quickly, to the correct specification, and with all the information needed for fabrication**. It covers everything from single members to complete towers, trusses and stairs, then material take-off, cutting optimisation and shop drawings, all inside SketchUp.

Every member drawn with KCT Steel is **real steel with data**: section type, size, grade, weight and length. Statistics, colouring, material replacement, cutting and drawing export therefore always match the model.

### Main features

#### 1. Section builder & steel library
- **Rolled sections:** I, H (equal / unequal flanges), C, U, L (equal / unequal), V, T, Z, cruciform; square / rectangular hollow sections, round pipes, solid bars, flat bars, PL-t plates, chequer plates.
- **Built-up and custom sections:** draw any face and save it to the library, including sections with holes.
- **Corrugated roofing sheets:** width adapts to the number of ribs; common market profiles included.
- **Process piping:** pipes, elbows, tees, flanges, many valve types, fittings, pipe supports, equipment.
- **Project-based steel library:** save, edit, apply templates; one colour per size; import / export between projects.
- **Type a size by prefix:** H, I, C, U, L, V, Z, T, BOX, SQ, PIPE, ROD, PL, FB… Typing `H300x150x6.5x9` gives you that H section.

#### 2. Drawing & modelling
- **Draw along lines:** pick centre lines and members are created with the correct web / flange orientation; Follow-me for curves.
- **Bulk material replacement**, automatic piping, array along a line, place on a plane.
- **Weld lines**, make faces, increase curve segments.

#### 3. DC tab — parametric assemblies
Insert whole structures from parameters; edit a value and the assembly **rebuilds automatically**:
- **Support towers** (4-column and 2-column), free column layout, individual base levels; pipe or rolled-section bracing; pipe–gusset joints to standard (200 mm lap, 20 mm edge clearance).
- **Trusses:** 4-chord space trusses and 2-chord plane trusses; sloped; several diagonal patterns (Pratt, Howe, Warren); top / bottom bracing; members fitted tight with no gaps.
- **Beams** with end connections: end plates, fin plates, copes, splices, real holes and bolts.
- **Straight stairs, landings / platforms, railings** (straight, polyline, closed loop, with bends), **spiral stairs** around silos, **caged ladders**, **conveyor frames**, fixed / sliding **bearings**.
- **On / off switches** for bolts, base plates, gussets, toe plates and elbows.
- **Floor installed later:** floor plates are notched automatically around posts and base plates, with adjustable clearance.
- **Mouse drawing with live preview:** click to stop at a point, or type a length to use the mouse direction.
- **Replace the material of a single member inside an assembly:** pick it from outside with a preview; gussets and related members recalculate.
- **Permissions** per action and per assembly template, by user account.

#### 4. Editing & transforming
- **Move point clusters** (ABF style) with exact values typed in the Measurements box.
- Rotate to a face, set the angle between two edges, scale along a reference line, bulk stretch.
- Set axes from an object or reset them; Group ↔ Component; explode and regroup.

#### 5. Fabrication
- **Round holes**: bolt hole = bolt Ø + 2 mm.
- **Trim cutting**, notches, mitre cuts; **corner rounding / chamfering**; **3D edge rounding / chamfering**.
- **Edge-offset guides** for hole layout and detailing.

#### 6. Dimensioning
- Angle dimensions, quick X/Y/Z dimensions, overall bounding dimensions.

#### 7. Material take-off (MTO)
- Whole model or **selection only**, including members inside DC assemblies.
- Tables with **sticky headers, per-column filters, A→Z / Z→A sorting**.
- Auto refresh on an adjustable interval (default 30 s) or manual refresh.
- **Excel / CSV** export.

#### 8. Drawings & export
- **Professional layout:** multiple views and pages, title block; automatic or manual dimensions; notes; export to **PDF, DXF, SVG, PNG**.
- **Cutting optimisation for sections:** 6 m / 12 m stock (mixed lengths allowed). **Splicing supported**: each spliced piece shows which bar it joins and the full part length. Scrap and reusable remnants are calculated.
- **CNC plate nesting:** plates nested by their true shape to save material.
- **Part details:** identical parts grouped (100 % match); notched or mitred members get 3 views automatically.
- Quick 2D views and 2D dimensions; automatic scenes; CAD export for CNC; XY blank arrangement.
- **Erection sequence video:** step-by-step erection with captions, exported as video.

#### 9. AI design
- Reads structural drawings (PDF / DWG / images), extracts materials and **builds the 3D model** in SketchUp.
- Self-checks positions, clashes and gaps; adds dimensions to compare with the drawings.

#### 10. Management & clean-up
- Bulk **naming & tagging**; **find and select by name** (`Part-57`, `Part-5*`, `Part-10..20`).
- Tag manager, smart selection, text replacement.
- Quick removal of dimensions / guides / lines; Model Cleaner; SketchUp path fixer; ABF clean-up.

#### 11. License, accounts & updates
- Machine-bound license activation; expiry checked online.
- **User accounts and permissions:** Admin, Manager, User; each feature can be enabled or disabled per account.
- **Automatic updates** from this repository. Packages are signature-checked and must be encrypted before install. Mandatory versions must be installed to keep using the extension.

### Installation
1. Download the latest `.rbz` package from the [`releases/`](releases/) folder.
2. SketchUp › **Extensions › Extension Manager › Install Extension…** › select the `.rbz` file.
3. Restart SketchUp, open **KCT Steel Tools** from the toolbar, go to the **License** tab and send your **Machine ID** to the author to receive an activation key.

After that, the extension notifies you of new versions (tab **License › Software update**).

### What this repository contains
- `manifest.json`: latest version information, **digitally signed**.
- `releases/`: **encrypted** `.rbz` installation packages.

This repository **contains no source code**. Before installing, the extension verifies the signature, the SHA-256 checksum and the package contents; invalid packages are rejected.

### License & contact
A **license activation** is required to use the extension. For licenses, support or custom features, contact:

- **Nguyễn Chí Trung**
- Phone / Zalo: **+84 977 720 691**
- Facebook: <https://www.facebook.com/chitrung.name.vn>

---

© 2026 Nguyễn Chí Trung. All rights reserved.
