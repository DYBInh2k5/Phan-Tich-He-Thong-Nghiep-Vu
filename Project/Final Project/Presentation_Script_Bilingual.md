# KỊCH BẢN THUYẾT TRÌNH & HƯỚNG DẪN DEMO ODOO TRỰC TIẾP (SONG NGỮ ANH - VIỆT)
## BSA FINAL CAPSTONE DEFENSE SCRIPT — GROUP 6 (14 SLIDES CÂN BẰNG 50/50)

* **Doanh nghiệp:** Công ty TNHH Phân phối OfficePro (`OfficePro Distribution Co., Ltd.`) — Kịch bản B (B2B Wholesale & Distribution)
* **Giảng viên hướng dẫn:** ThS. Nguyễn Thị Thanh Thanh | Khoa Công nghệ Thông tin — Đại học Hoa Sen
* **Hệ thống Odoo Cloud Live:** 🔗 [https://edu-officeprodistribution.odoo.com/odoo](https://edu-officeprodistribution.odoo.com/odoo) *(Tài khoản đăng nhập: `binh.vd22301500@sinhvien.hoasen.edu.vn`)*
* **Nguyên tắc phân vai:** **1 Thành viên = 1 Luồng trọn vẹn (TO-BE Swimlane ➔ Use Case + Tình huống Test ➔ Chạy Odoo Live ➔ Gap & Giải pháp)**

---

### 👥 PHÂN CÔNG THUYẾT TRÌNH & DEMO CÂN BẰNG 50/50 (TỔNG THỜI LƯỢNG: ~15–18 PHÚT)

| Diễn giả (Speaker) | Luồng Nghiệp vụ Phụ trách | Slide Trình bày | Phần Demo Odoo Trực tiếp (Live Demo) |
| :--- | :--- | :---: | :--- |
| **Thành viên 1: Võ Duy Bình**<br>*(MSSV: 22301500 — Team Leader / Lead BA)* | **Luồng 1 (`BP1` ➔ `UC-01` + Gap BP1):**<br>Sơ đồ Use Case tổng thể, Bán hàng B2B, Bảng giá hợp đồng, Cảnh báo nợ & Gap BP1 | **Slide 1, 2, 3, 4, 5, 6, 7, 8**<br>+ Chốt ROI (**Slide 14**) | **Luồng 1 (~2 phút tại Slide 7):**<br>1. Mở `Inventory → Products` (10 SKUs `ST-001..010`).<br>2. Mở **`S00001`** (*Tập đoàn ABC*, giá hợp đồng `65.000 ₫`).<br>3. Mở **`S00003`** (*Cty Hoàng Gia*, cảnh báo *Credit Limit Warning*). |
| **Thành viên 2: Phạm Nguyễn Gia Thuận**<br>*(MSSV: 22204631 — QA & Configurator)* | **Luồng 2 (`BP2` ➔ `UC-02` + Gap BP2) & UAT:**<br>Tự động Bù kho, Xuất kho, Hóa đơn 3 bên, Gap BP2 & UAT 8/8 | **Slide 9, 10, 11, 12, 13**<br>+ Điều phối Q&A (**Slide 14**) | **Luồng 2 (~2 phút tại Slide 11):**<br>1. Mở **`P00001`** (Tự động đặt mua 230 ream từ `RR/ST-001/01`).<br>2. Từ `S00001` bấm Smart Button **`1 Delivery`** ➔ **`WH/OUT/00002`** (*Done*).<br>3. Từ `S00001` bấm Smart Button **`1 Invoices`** ➔ **`INV/2026/00001`** (*In Payment* VCB). |

### 🔧 CHUẨN BỊ 4 TAB TRÌNH DUYỆT CHROME TRƯỚC KHI LÊN BỤC
* **Tab 1 (Slide):** [Presentation_Slides.html](file:///d:/HSU/2631Semester%201(2026-2027)/BA/Project/Final%20Project/Presentation_Slides.html) hoặc link GitHub Pages *(Bấm **`F`** toàn màn hình, **`L`** đổi EN/VI)*.
* **Tab 2 (Odoo Luồng 1):** [`https://edu-officeprodistribution.odoo.com/odoo/sales/1`](https://edu-officeprodistribution.odoo.com/odoo/sales/1) *(Đơn bán `S00001` — chứa sẵn 2 nút `1 Delivery` và `1 Invoices`)*.
* **Tab 3 (Odoo Cảnh báo nợ):** [`https://edu-officeprodistribution.odoo.com/odoo/sales/3`](https://edu-officeprodistribution.odoo.com/odoo/sales/3) *(Báo giá `S00003` — hiện ruy-băng Credit Limit Warning)*.
* **Tab 4 (Odoo Mua hàng & Kho):** [`https://edu-officeprodistribution.odoo.com/odoo/purchase`](https://edu-officeprodistribution.odoo.com/odoo/purchase) *(Danh sách PO `P00001`)*.

---

## PHẦN A: KỊCH BẢN NÓI CHI TIẾT TỪNG SLIDE (14 SLIDES — ĐỒNG BỘ 1:1)

---

# SLIDE 1: TRANG TIÊU ĐỀ & PHÂN CÔNG 1 NGƯỜI = 1 LUỒNG
**Người nói:** Võ Duy Bình (Speaker 1) | **Thời lượng:** ~45 giây

* **🇬🇧 English Script:**
  > "Good morning MSc. Nguyen Thi Thanh Thanh and members of the Examination Board.  
  > My name is **Vo Duy Binh**, Team Leader of **Group 6**, alongside my teammate **Pham Nguyen Gia Thuan**.  
  > Today we are proud to present our **Phase 2 Final Defense** for **OfficePro Distribution Co., Ltd. (Scenario B — B2B Wholesale & Distribution)**.  
  > Following a strict **50/50 ownership** model, I will walk you through **Flow 1**—from TO-BE Swimlane BP1 to UC-01 and live Odoo validation (`S00001`, `S00003`)—and Thuan will present **Flow 2**—from TO-BE Swimlane BP2 to UC-02 (`P00001`), ERP Gap Analysis, and our 8/8 UAT results."

* **🇻🇳 Lời nói Tiếng Việt:**
  > "Kính chào Cô ThS. Nguyễn Thị Thanh Thanh và quý Thầy Cô trong Hội đồng.  
  > Em là **Võ Duy Bình**, nhóm trưởng **Nhóm 6**, cùng đồng hành là bạn **Phạm Nguyễn Gia Thuận**.  
  > Hôm nay nhóm xin trình bày bài bảo vệ **Đồ án Cuối kỳ Phase 2** cho **Công ty TNHH Phân phối OfficePro (Kịch bản B — Bán buôn & Phân phối B2B)**.  
  > Để đảm bảo phân công 50/50 rõ ràng, em sẽ trình bày trọn vẹn **Luồng 1** (từ Swimlane `BP1` ➔ `UC-01` ➔ chạy Odoo `S00001`, `S00003`), còn bạn Thuận sẽ trình bày trọn vẹn **Luồng 2** (từ Swimlane `BP2` ➔ `UC-02` ➔ chạy Odoo `P00001`, bảng phân tích Gap và kết quả UAT)."

---

# SLIDE 2: BỐI CẢNH, 3 PAIN POINTS, TRUY VẾT `BR → FR → UC` & PHÂN QUYỀN
**Người nói:** Võ Duy Bình (Speaker 1) | **Thời lượng:** ~60 giây

* **🇬🇧 English Script:**
  > "Our Phase 1 field investigation uncovered three quantified operational pain points:  
  > First, **P-01**: sales reps use personal Excel sheets, causing a **5–8% billing error rate** and **~50 million VND/month** in dispute adjustments.  
  > Second, **P-02**: 24–48h warehouse receiving delays trigger **3–4 stockouts per week** post-confirmation.  
  > Third, **P-03**: verbal credit bypasses and **15–20 hours weekly** of manual 3-way paper matching.  
  > Every pain point traces directly via `BR → FR → Use Case`: `FR-01` to `FR-05` realize `UC-01` and `UC-02`. We selected 4 tightly scoped Odoo apps—**Sales, Inventory, Purchase, and Invoicing**—with strict role-based segregation so standard sales reps can only draft quotes and cannot edit contract prices or override credit holds."

* **🇻🇳 Lời nói Tiếng Việt:**
  > "Qua khảo sát thực địa, OfficePro gặp 3 nỗi đau định lượng lớn:  
  > Một là **P-01**: tra bảng giá Excel cá nhân gây **5–8% lỗi hóa đơn**, thất thoát **~50 triệu VNĐ/tháng**.  
  > Hai là **P-02**: nhập kho trễ 24–48 giờ gây **3–4 vụ đứt hàng/tuần** sau khi đã chốt đơn.  
  > Ba là **P-03**: duyệt nợ bằng miệng và mất **15–20 giờ/tuần** đối soát chứng từ giấy thủ công.  
  > Toàn bộ vấn đề được dẫn xuất chặt chẽ theo chuỗi `BR → FR → Use Case` vào 4 phân hệ Odoo cốt lõi (**Sales, Inventory, Purchase, Invoicing**) kèm phân quyền rõ ràng: nhân viên kinh doanh chỉ tạo báo giá nháp, không thể tự sửa giá hợp đồng hay tự duyệt vượt nợ."

---

# SLIDE 3: SƠ ĐỒ USE CASE TỔNG THỂ (SYSTEM BOUNDARY & ACTORS)
**Người nói:** Võ Duy Bình (Speaker 1) | **Thời lượng:** ~30 giây

* **🇬🇧 English Script:**
  > "Slide 3 presents our **Enterprise Use Case Diagram**, defining the system boundary across four Odoo modules—Sales, Inventory, Purchase, and Invoicing—and mapping all external actors covering `FR-01` through `FR-08`. From this overall architecture, our defense deep-dives into the two core TO-BE flows: **BP1 (`UC-01`)** and **BP2 (`UC-02`)**."

* **🇻🇳 Lời nói Tiếng Việt:**
  > "Slide 3 là **Sơ đồ Use Case tổng thể** của hệ thống ERP OfficePro, thể hiện rõ biên hệ thống gồm 4 phân hệ (**Sales, Inventory, Purchase, Invoicing**) và toàn bộ tác nhân tương tác bao phủ `FR-01` đến `FR-08`. Từ bức tranh tổng thể này, hôm nay nhóm đi sâu trình bày 2 luồng TO-BE cốt lõi là **`BP1` (`UC-01`)** và **`BP2` (`UC-02`)**."

---

# SLIDE 4: LUỒNG 1 — TO-BE SWIMLANE 1 (`BP1: ORDER FULFILLMENT`)
**Người nói:** Võ Duy Bình (Speaker 1) | **Thời lượng:** ~50 giây

* **🇬🇧 English Script:**
  > "Slide 3 displays our primary **TO-BE Swimlane 1 (BP1)** carried over from Phase 1 across 5 functional lanes: Customer, Central ERP Engine, Sales, Warehouse, and Accounting.  
  > By introducing the **Central ERP Engine** lane, Odoo automatically retrieves contracted prices (`FR-01`), checks real-time multi-hub ATP stock (`FR-02`), enforces credit gating (`FR-03`), guides warehouse bin picking (`FR-07`), and executes automated 3-way invoice matching (`FR-05`)."

* **🇻🇳 Lời nói Tiếng Việt:**
  > "Slide 3 là sơ đồ **TO-BE Swimlane thứ nhất (`BP1`)** gồm 5 làn phòng ban.  
  > Điểm đột phá là làn **Hệ thống ERP Trung tâm**, nơi Odoo tự động hóa xuyên suốt từ khâu áp bảng giá hợp đồng (`FR-01`), kiểm tra tồn kho khả dụng ATP (`FR-02`), kiểm soát hạn mức nợ (`FR-03`), chỉ đường soạn hàng theo kệ (`FR-07`) đến đối soát hóa đơn 3 bên (`FR-05`)."

---

# SLIDE 5: LUỒNG 1 — ĐẶC TẢ `UC-01` & TÌNH HUỐNG TEST (`1A` & `1B`)
**Người nói:** Võ Duy Bình (Speaker 1) | **Thời lượng:** ~65 giây

* **🇬🇧 English Script:**
  > "Derived directly from Swimlane BP1, **UC-01** follows Alistair Cockburn standards—defining Actors, Trigger, Preconditions, Main Flow, and Exceptions—with **two concrete Odoo test scenarios** embedded right inside the specification:  
  > - **Scenario 1A (Happy Path — `S00001`):** Select *Tap doan ABC* ordering 50 reams of `ST-001` -> Odoo auto-locks the 65,000 VND contract rate (3,575,000 VND total) -> confirms `S00001` -> dispatches `WH/OUT/00002` (Done) -> posts and reconciles `INV/2026/00001` via Vietcombank.  
  > - **Scenario 1B (Exception/Gap Test — `S00003`):** Select *Hoang Gia Paper* with debt exceeding 50M VND -> verify Odoo's Credit Limit Warning and Two-Tier Role Authorization."

* **🇻🇳 Lời nói Tiếng Việt:**
  > "Từ Swimlane `BP1`, em đặc tả **`UC-01`** theo chuẩn Cockburn và viết trực tiếp **2 tình huống kiểm thử Odoo** ngay trong đặc tả:  
  > - **Tình huống 1A (Happy Path — `S00001`):** Chọn *Tập đoàn ABC* mua 50 ream `ST-001` -> Odoo tự khóa giá hợp đồng 65.000 ₫ (tổng 3.575.000 ₫) -> xác nhận `S00001` -> xuất kho `WH/OUT/00002` (*Done*) -> xuất & khớp thanh toán `INV/2026/00001` qua Vietcombank.  
  > - **Tình huống 1B (Ngoại lệ / Gap — `S00003`):** Chọn *Cty Hoàng Gia* có nợ vượt 50 triệu VNĐ -> kiểm tra cảnh báo hạn mức nợ và phân quyền duyệt 2 cấp."

---

# SLIDE 6: LUỒNG 1 — MINH CHỨNG ODOO (PHẦN 1/2): `S00001` & `WH/OUT/00002`
**Người nói:** Võ Duy Bình (Speaker 1) | **Thời lượng:** ~35 giây

* **🇬🇧 English Script:**
  > "Slide 6 zooms into the first two live Odoo records for Scenario 1A: on the left is `S00001` locked at 65,000 VND/ream under Net 30 terms; on the right is `WH/OUT/00002` completed 50/50 reams picked from Bin-04."

* **🇻🇳 Lời nói Tiếng Việt:**
  > "Slide 6 phóng to 2 bằng chứng đầu tiên của Tình huống 1A: bên trái là đơn `S00001` tự áp giá 65.000 ₫/ream (tổng 3.575.000 ₫, Net 30); bên phải là phiếu xuất kho `WH/OUT/00002` hoàn tất xuất 50/50 ream tại Bin-04."

---

# SLIDE 7: LUỒNG 1 — MINH CHỨNG ODOO (PHẦN 2/2): `INV/2026/00001` & `S00003`
**Người nói:** Võ Duy Bình (Speaker 1) | **Thời lượng:** ~35 giây

* **🇬🇧 English Script:**
  > "Slide 7 shows the final two proofs for UC-01: on the left, `INV/2026/00001` is 3-way matched and marked *In Payment* via Vietcombank; on the right, `S00003` triggers Odoo's amber Credit Limit Warning ribbon—our empirical proof for GAP-03. Let me now switch directly to live Odoo for Flow 1!"

* **🇻🇳 Lời nói Tiếng Việt:**
  > "Slide 7 là 2 bằng chứng tiếp theo của `UC-01`: bên trái là hóa đơn `INV/2026/00001` đối soát 3 bên đã khớp Vietcombank (*In Payment*); bên phải là báo giá `S00003` bật cảnh báo vượt nợ—bằng chứng sống cho `GAP-03`. Ngay bây giờ em xin chuyển sang màn hình Odoo thực tế để thao tác Luồng 1!"

> **🖥️ HƯỚNG DẪN CHI TIẾT TỪNG CÚ CLICK CHUỘT TRÊN ODOO (VÕ DUY BÌNH — ~1.5–2 PHÚT TẠI SLIDE 7):**
>
> **0. Vai trò (Role) & Phân quyền của Võ Duy Bình trên Odoo (khớp `Table 6.1.1` trong BRD):**
> - **Tài khoản & Badge:** `Võ Duy Bình` (`binh.vd22301500@sinhvien.hoasen.edu.vn`) | Badge ID: **`041223015001`**
> - **Chức danh:** *Administrator / Lead BA & Sales Lead*
> - **Nhóm quyền Odoo:** **`Sales: Administrator`** | **`Purchase: Administrator`** | **`Settings: System Admin`**
> - **Phạm vi được phép thao tác:** Cấu hình Bảng giá (`Bảng giá Hợp đồng 2026`) & Quy tắc bù kho (`RR/ST-001/01`), xác nhận `S00001` & `P00001`, kiểm tra & duyệt ngoại lệ vượt nợ `S00003`.
> - **Nguyên tắc tách quyền (Segregation of Duties):** Không tự bấm *Validate* phiếu xuất kho `WH/OUT/00002` và không tự hạch toán hóa đơn `INV/2026/00001` (phần này do **Phạm Nguyễn Gia Thuận** — *Inventory Admin & Invoicing/Accountant* — demo ở Slide 10).
>
> **A. Demo chuẩn trên chứng từ có sẵn (`S00001` & `S00003`):**
> 1. **Chuyển sang Tab 2 (`S00001` — Tình huống 1A):** Chỉ chuột lần lượt theo đúng 6 vị trí trên màn hình:
>    - **Góc trên trái form — ô `Customer`:** Chỉ vào dòng **`Tập đoàn ABC`**.
>    - **Góc trên phải form — 2 ô `Pricelist` & `Payment Terms`:** Chỉ vào **`Bảng giá Hợp đồng 2026 - Tập đoàn ABC (VND)`** và **`30 Days`**.
>    - **Ở giữa màn hình — tab `Order Lines`:** Chỉ vào dòng **`[ST-001] A4 Copy Paper Double A 70gsm`** → cột **`Quantity`** (`50.00`) → cột **`Unit Price`** (**`65,000.00`** — nhấn mạnh giá bán lẻ là `75,000 ₫`) → cột **`Taxes`** (`10%`) → góc dưới phải **`Total: 3,575,000 ₫`**.
>    - **Ngay bên cạnh số `50.00` ở cột `Quantity`:** **Click chuột trái vào icon biểu đồ cột nhỏ (Forecast / ATP)** để bật pop-up tồn kho khả dụng (`FR-02` & `GAP-02` — nhấn mạnh SOP bắt buộc bấm kiểm tra ATP trước khi chốt đơn).
>    - **Cột phải màn hình (Chatter / Lịch sử hệ thống):** Chỉ vào dòng log tự động **`Quotation -> Sales Order`** ghi nhận ngày giờ và người thực hiện *Võ Duy Bình* để chứng minh dấu vết kiểm toán (*Audit Trail*).
>    - **Góc trên phải màn hình (Smart Buttons):** Chỉ vào 2 nút **`Delivery`** (`WH/OUT/00002`) và **`Invoices`** (`INV/2026/00001`).
>    - *Nói:* *"Dạ thưa cô, khi chọn Tập đoàn ABC, Odoo tự khóa giá hợp đồng **65.000 ₫/ream** thay vì 75.000 ₫ (`FR-01`), kiểm tra tồn kho ATP trực tiếp tại icon biểu đồ (`FR-02`), lưu dấu vết Chatter tự động, và sau khi bấm Confirm sẽ tự sinh phiếu xuất kho & hóa đơn 3 bên."*
> 2. **Chuyển sang Tab 3 (`S00003` — Tình huống 1B / `GAP-03`):**
>    - **Ngay phía trên / ghi chú đơn hàng:** Chỉ chuột vào cảnh báo **`Credit Limit Warning`** / **`CẢNH BÁO TÍN DỤNG UC-ACC-02`** (Khách *Cty TNHH Giấy & Bao Bì Hoàng Gia* đang nợ vượt 50 triệu VNĐ, tổng đơn `8,250,000 ₫`).
>    - **Góc trên phải:** Chỉ vào thanh trạng thái đang dừng ở chữ **`Quotation`** (chưa chuyển sang `Sales Order`).
>    - **Góc trên trái:** Chỉ vào nút **`Confirm`**.
>    - *Nói:* *"Ở Tình huống 1B, Odoo lập tức bật cảnh báo vượt nợ. Tuy nhiên theo `GAP-03`, bản chuẩn chỉ cảnh báo mềm nên nút Confirm vẫn bấm được với quyền Admin. Nhóm xử lý bằng **Phân quyền 2 cấp**: Sales Rep chỉ tạo Draft `Quotation`, chỉ Sales Director / Kế toán trưởng mới có quyền bấm Confirm — không cần viết code."*
>
> **B. Thao tác tạo thử đơn mới từ đầu tại chỗ (nếu Cô yêu cầu "làm thử 1 đơn mới"):**
> 1. Trên màn hình `S00001`, nhìn góc trên trái thanh breadcrumb → bấm chữ **`Quotations`** (hoặc thanh menu trên cùng bấm **`Orders → Quotations`**).
> 2. Bấm nút màu tím **`New`** (góc trên bên trái).
> 3. Click chuột vào ô trống bên phải chữ **`Customer`** → gõ **`Tập đoàn ABC`** → bấm chọn dòng **`Tập đoàn ABC`** hiện ra.
>    - *Chỉ cho cô thấy ngay:* Ô **`Pricelist`** tự nhảy sang `Bảng giá Hợp đồng 2026...`, ô **`Payment Terms`** tự nhảy **`30 Days`**.
> 4. Di chuyển xuống bảng **`Order Lines`** → bấm vào dòng chữ xanh **`Add a product`** → gõ **`ST-001`** → bấm chọn **`[ST-001] A4 Copy Paper Double A 70gsm`**.
> 5. Bấm sang ô **`Quantity`** → gõ **`10`** → nhấn phím **`Tab`** (hoặc click chuột ra ngoài).
>    - *Chỉ cho cô thấy:* Cột **`Unit Price`** tự động điền **`65,000.00`** và góc dưới phải tự cộng **`Total: 715,000 ₫`**.
> 6. Click chuột vào **icon biểu đồ cột nhỏ** ngay bên cạnh số `10` → cho cô xem pop-up **ATP Forecast** (`On Hand` / `Forecasted`).
> 7. **Kết thúc đơn test:**
>    - Nếu cô chỉ xem tới báo giá: bấm icon mũi tên hoàn tác **`↶` (Discard)** ngay cạnh nút `New` để hủy bản nháp, không tạo rác dữ liệu.
>    - Nếu cô bảo xác nhận luôn: bấm nút tím **`Confirm`** (góc trên trái) → chỉ vào Smart Button **`Delivery`** vừa tự sinh ở góc trên phải.
>
> **C. Thao tác dự phòng nếu Cô hỏi kiểm chứng Phân quyền, Hạn mức nợ, Pricelist hoặc 10 SKUs:**
> - **Xem cài đặt Hạn mức nợ 50 triệu (`S00003`):** Trên đơn `S00003`, bấm thẳng vào tên xanh **`Cty TNHH Giấy & Bao Bì Hoàng Gia`** ở ô `Customer` → bấm tab **`Accounting`** → chỉ vào mục **`Credit Limits` / `Sales Credit Limit = 50,000,000 ₫`**.
> - **Xem Phân quyền 2 cấp (`Table 6.1.1` & `GAP-03`):** Bấm **icon 9 ô vuông** góc trên trái → chọn **`Settings`** → menu trên cùng bấm **`Users & Companies → Users`** → mở dòng **`Võ Duy Bình`** để chỉ rõ quyền `Sales: Administrator`, `Purchase: Administrator`, `Administration: Settings` (và giải thích tài khoản *Sales Rep* chỉ gắn `User: Own Documents Only`).
> - **Xem Pricelist (`GAP-01`):** Trên thanh menu ngang của Sales bấm **`Products → Pricelists`** → click vào **`Bảng giá Hợp đồng 2026`** → chỉ vào bảng **`Price Rules`** có dòng `ST-001` đặt **Fixed Price = `65,000.00`**.
> - **Xem 10 SKUs:** Trên thanh menu ngang của Sales bấm **`Products → Products`** → click vào thanh **`Search...`** → gõ **`ST-`** → nhấn **`Enter`** (hiện đủ 10 sản phẩm `ST-001` đến `ST-010`).
>
> **D. Chuyển tiếp sang Slide 8 (Gap BP1):** Quay lại **Tab 1 (Slide 8)** để Bình chốt luôn 5 Gaps của Luồng 1.

---

# SLIDE 8: LUỒNG 1 — BẢNG PHÂN TÍCH 5 GAPS BP1 (`GAP-01` → `GAP-05`)
**Người nói:** Võ Duy Bình (Speaker 1) | **Thời lượng:** ~65 giây

* **🇬🇧 English Script:**
  > "Wrapping up Flow 1, Slide 8 summarizes our **BP1 ERP Gap Analysis** backed by the live Odoo records we just demonstrated:  
  > - **GAP-01 & GAP-04 (Configuration Gaps):** Solved natively by enabling *Advanced Pricelists* (`S00001`) and setting *Invoicing Policy = Delivered Quantities* (`WH/OUT/00002` → `INV/2026/00001`).  
  > - **GAP-02 (Process / UX Gap):** Solved via Sales SOP requiring mandatory ATP forecast inspection.  
  > - **GAP-03 (Process & Role/Permission Gap on `S00003`):** Standard Odoo shows a **Soft Warning** while leaving Confirm clickable. Instead of risky Python customization, we implemented **Two-Tier Role Authorization** (Sales Reps only draft; only Sales Director/Chief Accountant can confirm flagged orders).  
  > - **GAP-05 (Integration Gap — `NFR-03`):** Circular 78 Tax Authority XML signing requires a Phase 3 RESTful API connector to VNPT or Viettel S-Invoice.  
  > Now I will hand over to Thuan for Flow 2."

* **🇻🇳 Lời nói Tiếng Việt:**
  > "Khép lại Luồng 1, Slide 8 trình bày **Bảng Phân tích 5 Gaps của BP1** gắn trực tiếp với các màn hình Odoo em vừa chạy:  
  > - **GAP-01 & GAP-04 (Configuration Gap):** Giải quyết bằng *Advanced Pricelists* (`S00001`) và *Delivered Quantities* (`INV/2026/00001`).  
  > - **GAP-02 (Process / UX Gap):** Chuẩn hóa SOP bắt buộc nhân viên bấm xem dự báo ATP.  
  > - **GAP-03 (Process & Role/Permission Gap trên `S00003`):** Giải quyết bằng **Phân quyền 2 cấp** (NV chỉ tạo báo giá nháp, Giám đốc/Kế toán trưởng duyệt đơn vượt nợ)—không cần viết code.  
  > - **GAP-05 (Integration Gap — `NFR-03`):** Hóa đơn điện tử Thông tư 78 cần tích hợp API với VNPT/Viettel S-Invoice ở Giai đoạn 3.  
  > Tiếp theo xin mời bạn Thuận trình bày trọn vẹn Luồng 2!"

---

# SLIDE 9: LUỒNG 2 — TO-BE SWIMLANE 2 (`BP2: AUTOMATED REPLENISHMENT`)
**Người nói:** Phạm Nguyễn Gia Thuận (Speaker 2) | **Thời lượng:** ~50 giây

* **🇬🇧 English Script:**
  > "Thank you, Binh. Moving to **Flow 2**, Slide 9 illustrates our second **TO-BE Swimlane (BP2): Automated Inventory Replenishment & Inbound Procurement** across 4 lanes: Warehouse, Central ERP, Purchasing & Accounting, and External Supplier.  
  > Whenever stock drops below the 100-ream safety minimum, Odoo's Reordering Rule (`RR/ST-001/01`) automatically generates Purchase Order `P00001`, tracks barcode inbound receipt `WH/IN/00001`, and completes 3-way matching on Vendor Bill `BILL/2026/11/0001`."

* **🇻🇳 Lời nói Tiếng Việt:**
  > "Cảm ơn Bình. Chuyển sang **Luồng 2**, Slide 9 là sơ đồ **TO-BE Swimlane thứ hai (`BP2`): Tự động Bù tồn kho & Thu mua nhập kho 3 bên** qua 4 làn.  
  > Khi tồn kho chạm ngưỡng dưới 100 ream, quy tắc `RR/ST-001/01` tự động sinh đơn mua `P00001`, theo dõi nhập kho barcode `WH/IN/00001` và đối soát 3 bên hóa đơn nhà cung cấp `BILL/2026/11/0001`."

---

# SLIDE 10: LUỒNG 2 — ĐẶC TẢ `UC-02` & SƠ ĐỒ USE CASE BP2
**Người nói:** Phạm Nguyễn Gia Thuận (Speaker 2) | **Thời lượng:** ~60 giây

* **🇬🇧 English Script:**
  > "Slide 10 combines our Cockburn specification for **UC-02** with the dedicated **BP2 Use Case Diagram** on the right—mapping Warehouse Keeper, Procurement Officer, External Supplier, and Accountant across `UC01` to `UC09` and three `<<include>>` relationships. Under **Test Scenario 2A**, running `RR/ST-001/01` (Min 100 / Max 300) auto-creates Purchase Order `P00001` for 230 reams (13,156,000 VND) to *Ben Cat Paper Supplier*."

* **🇻🇳 Lời nói Tiếng Việt:**
  > "Slide 10 kết hợp đặc tả **`UC-02`** chuẩn Cockburn bên trái và **Sơ đồ Use Case BP2** bên phải gồm 4 tác nhân (*Warehouse Keeper, Procurement Officer, External Supplier, Accountant*), 9 use cases (`UC01–UC09`) và 3 quan hệ `<<include>>`. Với **Tình huống 2A**, khi chạy `RR/ST-001/01` (Min 100 / Max 300), Odoo tự động sinh đơn mua `P00001` đặt 230 ream (13.156.000 ₫) từ *NCC Giấy Bến Cát*."

---

# SLIDE 11: LUỒNG 2 — MINH CHỨNG CHẠY THỰC TẾ `UC-02` & SỔ TỒN KHO ODOO
**Người nói:** Phạm Nguyễn Gia Thuận (Speaker 2) | **Thời lượng:** ~45 giây

* **🇬🇧 English Script:**
  > "Slide 11 presents our live Odoo proof for UC-02: on the left is auto-generated Purchase Order `P00001` for 230 reams (13,156,000 VND); on the right is our live 10-SKU Inventory ledger showing real-time On-Hand balances (with `ST-001` restored to 278 reams after inbound receipt)."

* **🇻🇳 Lời nói Tiếng Việt:**
  > "Slide 11 là ảnh thực tế trên Odoo cho `UC-02`: bên trái là đơn mua `P00001` tự động sinh 230 ream (13.156.000 ₫), và bên phải là sổ tồn kho thực tế của 10 mã SKUs (`ST-001` đã được bù lên 278 ream sau nhập kho). Em xin mở Odoo thao tác trực tiếp phần Kho, Hóa đơn 3 bên và Đơn mua tự động cho Cô xem!"

> **🖥️ THAO TÁC DEMO ODOO LIVE NGAY TẠI SLIDE 11 (PHẠM NGUYỄN GIA THUẬN — ~2 PHÚT):**
> 1. **Chuyển sang Tab 2 (`S00001`) → Bấm Smart Button `1 Delivery`:** Mở **`WH/OUT/00002`**.  
>    *Nói:* *"Từ đơn `S00001`, kho tự nhận phiếu xuất `WH/OUT/00002`, xuất đủ 50/50 ream từ `WH/Stock` (`Aisle-02/Bin-04`) trạng thái **Done**, trừ tồn kho On-hand tức thời."*
> 2. **Bấm quay lại `S00001` → Bấm Smart Button `1 Invoices`:** Mở **`INV/2026/00001`**.  
>    *Nói:* *"Kế toán không cần nhập lại; hóa đơn `INV/2026/00001` tự động đối chiếu 3 bên theo lượng thực giao và đã khớp thanh toán Vietcombank (**In Payment**)."*
> 3. **Chuyển sang Tab 4 (`Purchase`) → Mở đơn `P00001` & ghé qua `Inventory → Products` (`ST-001`):**  
>    *Nói:* *"Và đây là đơn mua **`P00001`** do Reordering Rule `RR/ST-001/01` tự động sinh đặt 230 ream (13.156.000 ₫) từ NCC Giấy Bến Cát, đã nhập kho `WH/IN/00001` giúp `ST-001` lên lại 278 ream."*
> 4. **Quay lại Tab 1 (Slide 12):** Tiếp tục trình bày Bảng Phân tích Gap BP2 và kết quả UAT 8/8.

---

# SLIDE 12: BẢNG PHÂN TÍCH 5 GAPS — BP2 (REPLENISHMENT & INBOUND PROCUREMENT)
**Người nói:** Phạm Nguyễn Gia Thuận (Speaker 2) | **Thời lượng:** ~65 giây

* **🇬🇧 English Script:**
  > "Slide 12 covers our **BP2 ERP Gap Analysis** from automated replenishment and inbound testing:  
  > - **GAP-01 (Configuration):** Product screen showed *'No rule found'* despite Min=100/Max=300—resolved by reviewing Buy Routes and warehouse rules for `ST-001`.  
  > - **GAP-02 (Functional):** With Forecast=229 (> Min 100), To Order stayed 0—needs testing when Forecast drops below 100.  
  > - **GAP-03 & GAP-04 (Data Gaps):** PO `P00004` shows 271 units (vs. expected 71 from `300 - 229`) and the Bill Matching result screenshot for `Bill/2026/12/4` must be archived to prove 3-way matching.  
  > - **GAP-05 (No Confirmed Gap):** Inbound Receipt `WH/IN/00004` matched 271/271 units with status **Done**."

* **🇻🇳 Lời nói Tiếng Việt:**
  > "Slide 12 là **Bảng Phân tích 5 Gaps của BP2** ở quy trình bù tồn kho và nhập kho:  
  > - **GAP-01 (Configuration):** Dù đã cài Min=100/Max=300 nhưng trang sản phẩm báo thiếu rule—cần rà soát lại Buy Route và kho cho `ST-001`.  
  > - **GAP-02 (Functional):** Khi Forecast=229 (> Min 100) nên To Order=0—cần test thêm kịch bản Forecast dưới 100.  
  > - **GAP-03 & GAP-04 (Data Gaps):** PO `P00004` ghi 271 đơn vị (khác mức 71 từ công thức `300 - 229`) và cần chụp bổ sung màn hình Bill Matching của `Bill/2026/12/4`.  
  > - **GAP-05 (No Confirmed Gap):** Phiếu nhập `WH/IN/00004` đã khớp 271/271 đơn vị ở trạng thái **Done**."

---

# SLIDE 13: KẾT QUẢ KIỂM THỬ UAT (`8/8 PASS`)
**Người nói:** Phạm Nguyễn Gia Thuận (Speaker 2) | **Thời lượng:** ~40 giây

* **🇬🇧 English Script:**
  > "All 8 User Acceptance Testing scenarios (`TC-01` to `TC-08`) comparing Expected vs. Actual results across both Use Cases achieved a **100% Pass Rate** on our live Odoo Cloud database."

* **🇻🇳 Lời nói Tiếng Việt:**
  > "Toàn bộ 8 kịch bản kiểm thử UAT (`TC-01` đến `TC-08`) đối chiếu Kỳ vọng vs. Thực tế cho cả 2 Use Case đều đạt **PASS 100%** trên hệ thống Odoo Cloud thực tế."

---

# SLIDE 14: TỔNG KẾT ROI & CHUYỂN SANG DEMO ODOO TRỰC TIẾP
**Người nói:** Võ Duy Bình & Phạm Nguyễn Gia Thuận (Co-Speakers) | **Thời lượng:** ~45 giây

* **🇬🇧 English Script:**
  > *(Binh):* "In conclusion, our solution delivers **0% contract pricing errors** (saving ~50M VND/month), **95% fewer stockouts**, **90% less AR reconciliation work**, and **100% credit compliance**."  
  > *(Thuan):* "We will now switch directly to our live Odoo instance (`edu-officeprodistribution.odoo.com`) to demonstrate Flow 1 and Flow 2 live before welcoming your questions."

* **🇻🇳 Lời nói Tiếng Việt:**
  > *(Bình):* "Tổng kết lại, giải pháp giúp OfficePro đạt **0% sai giá** (tiết kiệm ~50 triệu/tháng), **giảm 95% đứt hàng**, **giảm 90% giờ làm kế toán** và **100% kiểm soát nợ**."  
  > *(Thuận):* "Ngay sau đây, Bình và em xin chuyển sang màn hình Odoo thực tế để demo trực tiếp Luồng 1 và Luồng 2 trước khi lắng nghe câu hỏi phản biện từ Cô!"

---

## PHẦN B: 6 CÂU HỎI PHẢN BIỆN Q&A DỰ PHÒNG (KHỚP 100% TUẦN 12 & CHECKLIST)

1. **Tại sao `FR-01` (Bảng giá Hợp đồng) là Must-Have quan trọng nhất?** *(Bình trả lời)*  
   * **EN:** *"Manual Excel lookups caused a 5–8% billing error rate (~50M VND/month). By enforcing `Bảng giá Hợp đồng 2026` on `S00001` and restricting Sales Rep write access, Odoo locks the 65,000 VND rate with 0% human error."*
   * **VN:** *"Tra Excel thủ công gây sai giá 5–8% (~50 triệu/tháng). Khi gắn bảng giá hợp đồng vào hồ sơ khách hàng trên Odoo và khóa quyền sửa giá của Sales Rep, đơn `S00001` tự động khóa mức 65.000 ₫ với 0% sai sót."*

2. **Tồn kho On-Hand và Forecasted (ATP) khác nhau thế nào?** *(Thuận trả lời)*  
   * **EN:** *"On-Hand is physical stock on shelves. ATP (`Forecasted`) equals On-Hand minus reserved quantities for confirmed SOs plus incoming POs—preventing double-selling and cutting post-SO stockouts by 95%."*
   * **VN:** *"On-Hand là tồn vật lý trên kệ. Còn ATP (`Forecasted`) bằng tồn thực tế trừ hàng đã giữ chỗ cho SO khác cộng hàng đang về từ PO—giúp ngăn bán trùng hàng và giảm 95% đứt hàng sau chốt đơn."*

3. **Cơ chế Credit Limit trên Odoo (`S00003`) hoạt động thế nào — có cần viết code không?** *(Bình trả lời)*  
   * **EN:** *"Standard Odoo triggers an amber **Soft Warning Ribbon** on `S00003` when debt exceeds 50M VND, leaving Confirm clickable. Rather than risky custom Python code, we resolved this `GAP-03` via **Two-Tier Role Authorization**: Sales Reps only draft quotes; only Sales Director/Chief Accountant can confirm flagged orders."*
   * **VN:** *"Odoo bản chuẩn hiện cảnh báo mềm (**Soft Warning**) trên đơn `S00003` khi nợ vượt 50 triệu. Thay vì viết code tùy biến tốn kém, nhóm giải quyết `GAP-03` bằng **Phân quyền 2 cấp**: Sales Rep chỉ tạo nháp, chỉ Giám đốc Kinh doanh/Kế toán trưởng mới có quyền bấm Confirm."*

4. **Đối soát 3 bên (`WH/OUT/00002` → `INV/2026/00001`) hoạt động ra sao?** *(Thuận trả lời)*  
   * **EN:** *"We set `Invoicing Policy = Delivered Quantities`. Invoices can only generate from validated delivery orders (`WH/OUT/00002`), automating 3-way matching and cutting AR reconciliation from 15–20h/week to under 2 hours."*
   * **VN:** *"Nhóm cấu hình `Invoicing Policy = Delivered Quantities`. Hóa đơn `INV/2026/00001` chỉ được sinh từ phiếu xuất kho đã xác thực `WH/OUT/00002`, giúp giảm 90% thời gian đối chiếu thủ công (từ 15–20h xuống < 2h/tuần)."*

5. **Gap lớn nhất của Odoo với doanh nghiệp Việt Nam là gì?** *(Thuận trả lời)*  
   * **EN:** *"Compliance with Vietnamese Decree 123 / Circular 78 signed e-Invoice XML transmission (`GAP-05 / NFR-03`). While Odoo tracks internal VAT accounting (`INV/2026/00001`), we recommend a Phase 3 RESTful API integration with VNPT or Viettel S-Invoice."*
   * **VN:** *"Đó là `GAP-05`: ký số và truyền XML hóa đơn điện tử lên Tổng cục Thuế theo Thông tư 78/Nghị định 123. Odoo xử lý hoàn hảo hạch toán kế toán nội bộ, còn khâu truyền thuế nhóm đề xuất tích hợp RESTful API với VNPT/Viettel ở Giai đoạn 3."*

6. **Bằng chứng nào chứng minh nhóm chạy Odoo thật chứ không chỉ vẽ lý thuyết?** *(Bình & Thuận cùng trả lời)*  
   * **EN:** *"Our live database at `edu-officeprodistribution.odoo.com` contains 25 apps, 10 SKUs, and 20+ verifiable audit records (`S00001`, `WH/OUT/00002`, `INV/2026/00001`, `P00001`, `WH/IN/00001`, `BILL/2026/11/0001`, `S00003`)—and we are ready to click through them live right now."*
   * **VN:** *"Hệ thống thật của nhóm tại `edu-officeprodistribution.odoo.com` có 25 Apps, 10 SKUs và hơn 20 giao dịch có mã chứng từ kiểm chứng được (`S00001`, `WH/OUT/00002`, `INV/2026/00001`, `P00001`, `WH/IN/00001`, `BILL/2026/11/0001`, `S00003`), và hai em sẵn sàng thao tác trực tiếp ngay bây giờ."*
