# KỊCH BẢN THUYẾT TRÌNH BẢO VỆ ĐỒ ÁN CUỐI KỲ (SONG NGỮ ANH - VIỆT)
## BSA FINAL CAPSTONE DEFENSE SCRIPT — GROUP 6 (10 SLIDES TINH GỌN, ĐỒNG BỘ 1:1)
**Doanh nghiệp nghiên cứu:** Công ty TNHH Phân phối OfficePro (`OfficePro Distribution Co., Ltd.`)  
**Kịch bản nghiệp vụ:** Scenario B — B2B Wholesale & Distribution (Văn phòng phẩm & Thiết bị văn phòng)  
**Giảng viên hướng dẫn:** ThS. Nguyễn Thị Thanh Thanh  
**Trọng tâm trình bày Phase 2:** **2 TO-BE Swimlanes (BP1 & BP2) ➔ 2 Use Cases + Tình huống Test ➔ Thực thi trên Odoo Live ➔ Bảng Gap + Minh chứng & Giải pháp ➔ Demo Live**

---

### 👥 PHÂN CÔNG THUYẾT TRÌNH CÂN BẰNG 50/50 (10 SLIDES + DEMO LIVE)

| Diễn giả (Speaker) | Vai trò & Phân hệ Phụ trách | Số Slide | Thứ tự Slide & Phần Demo Live |
| :--- | :--- | :---: | :--- |
| **Speaker 1: Võ Duy Bình**<br>*(MSSV: 22301500)* | **Team Leader / Lead BA & SA**<br>*(Sales & Purchasing)* | **5 Slides** | **Slide 1, 2, 3, 5, 6** + Chốt ROI (**Slide 10**)<br>*(Demo Live: `S00001` & `P00001`)* |
| **Speaker 2: Phạm Nguyễn Gia Thuận**<br>*(MSSV: 22204631)* | **QA & Solution Configurator**<br>*(Inventory, AR, UAT & Fit-Gap)* | **5 Slides** | **Slide 4, 7, 8, 9** + Điều phối Q&A (**Slide 10**)<br>*(Demo Live: `WH/OUT/00002`, `INV/2026/00001` & `S00003`)* |

---

# SLIDE 1: TRANG TIÊU ĐỀ & PHÂN CÔNG NHÓM
**Người trình bày:** Võ Duy Bình (Speaker 1) | **Thời lượng:** 45 giây

* **EN:** *"Good morning MSc. Nguyen Thi Thanh Thanh and the Examination Board. I am Vo Duy Binh, Team Leader of Group 6, alongside my teammate Pham Nguyen Gia Thuan. Today we present our Final Capstone Defense for OfficePro Distribution Co., Ltd. (Scenario B), walking through our 2 core TO-BE Swimlanes, derived Use Cases with concrete Odoo test scenarios, live Odoo execution, and empirical Fit-Gap analysis."*
* **VN:** *"Kính chào Cô ThS. Nguyễn Thị Thanh Thanh và Hội đồng. Em là Võ Duy Bình, nhóm trưởng Nhóm 6, cùng đồng hành là bạn Phạm Nguyễn Gia Thuận. Hôm nay nhóm xin trình bày đồ án cuối kỳ cho OfficePro Distribution (Kịch bản B) theo đúng mạch: từ 2 sơ đồ TO-BE Swimlane ➔ 2 Use Case kèm tình huống kiểm thử cụ thể ➔ chạy thực tế trên Odoo ➔ phân tích các loại Gap kèm minh chứng và giải pháp."*

---

# SLIDE 2: BỐI CẢNH DOANH NGHIỆP, 3 PAIN POINTS & PHẠM VI
**Người trình bày:** Võ Duy Bình (Speaker 1) | **Thời lượng:** 60 giây

* **EN:** *"OfficePro serves 250+ B2B clients across Tan Binh and Bien Hoa hubs with 10 core SKUs. Our Phase 1 investigation uncovered 3 quantified pain points: (1) 5–8% contract pricing errors costing ~50M VND/month due to personal Excel files; (2) 24–48h warehouse receiving lag causing 3–4 weekly post-SO stockouts; and (3) 15–20h/week manual 3-way matching plus verbal credit limit bypasses."*
* **VN:** *"OfficePro phục vụ hơn 250 khách hàng B2B qua 2 kho Tân Bình và Biên Hòa với 10 mã SKU chủ lực. Ba nỗi đau lớn nhất là: (1) Sai lệch giá hợp đồng 5–8% gây thất thoát ~50 triệu/tháng; (2) Nhập kho trễ 24–48h gây 3–4 vụ đứt hàng/tuần; và (3) Kế toán mất 15–20h/tuần đối chiếu giấy tay kèm tình trạng xin duyệt nợ bằng miệng."*

---

# SLIDE 3: TO-BE SWIMLANE 1 — `BP1: ORDER FULFILLMENT & 3-WAY AR`
**Người trình bày:** Võ Duy Bình (Speaker 1) | **Thời lượng:** 60 giây

* **EN:** *"From Phase 1, our primary 5-lane TO-BE Swimlane (BP1) introduces a Central ERP Engine lane. It automates contract pricelist retrieval (FR-01), multi-hub ATP stock verification (FR-02), credit gating (FR-03), bin-guided warehouse picking (FR-07), and automated 3-way invoice matching (FR-05)."*
* **VN:** *"Đây là sơ đồ TO-BE Swimlane thứ nhất (BP1 từ Phase 1) gồm 5 làn. Làn Hệ thống ERP Trung tâm tự động hóa hoàn toàn từ khâu áp giá hợp đồng (FR-01), kiểm tra tồn kho khả dụng ATP (FR-02), kiểm soát nợ (FR-03), soạn hàng theo kệ (FR-07) đến đối soát hóa đơn 3 bên (FR-05)."*

---

# SLIDE 4: TO-BE SWIMLANE 2 — `BP2: AUTOMATED REPLENISHMENT & PROCUREMENT`
**Người trình bày:** Phạm Nguyễn Gia Thuận (Speaker 2) | **Thời lượng:** 60 giây

* **EN:** *"Our second TO-BE Swimlane (BP2) models Automated Inventory Replenishment across 4 lanes. Whenever fast-moving stock such as ST-001 drops below the 100-ream safety minimum, the Reordering Rule triggers Purchase Order P00001 for 230 reams, tracks inbound receipt WH/IN/00001, and completes 3-way matching on Vendor Bill BILL/2026/11/0001."*
* **VN:** *"Sơ đồ TO-BE Swimlane thứ hai (BP2) mô hình hóa quy trình Tự động Bù Tồn kho và Mua hàng qua 4 làn. Khi tồn kho mã ST-001 xuống dưới ngưỡng tối thiểu 100 ream, hệ thống tự động kích hoạt quy tắc tái đặt hàng để sinh PO `P00001` mua 230 ream, kiểm đếm nhập kho `WH/IN/00001` và đối soát hóa đơn NCC `BILL/2026/11/0001`."*

---

# SLIDE 5: TỪ 2 SWIMLANE RA 2 USE CASE & TÌNH HUỐNG KIỂM THỬ ODOO
**Người trình bày:** Võ Duy Bình (Speaker 1) | **Thời lượng:** 75 giây

* **EN:** *"Deriving directly from our 2 TO-BE Swimlanes, we formalized 2 core Use Cases with concrete Odoo test scenarios embedded inside each specification: UC-01 (from BP1) tests Scenario 1A (Happy Path: Tap doan ABC ordering 50 reams ST-001 -> S00001 -> WH/OUT/00002 -> INV/2026/00001) and Scenario 1B (Exception: Hoang Gia Paper exceeding 50M credit ceiling -> S00003). UC-02 (from BP2) tests Scenario 2A (Automated Reordering Rule RR/ST-001/01 triggering P00001 for 230 reams)."*
* **VN:** *"Từ 2 sơ đồ Swimlane trên, nhóm rút ra 2 Use Case cốt lõi kèm tình huống test cụ thể viết trực tiếp trong đặc tả: UC-01 (từ BP1) gồm Tình huống 1A (Happy Path: Tập đoàn ABC mua 50 ream ST-001 -> S00001 -> WH/OUT/00002 -> INV/2026/00001) và Tình huống 1B (Ngoại lệ công nợ: Cty Hoàng Gia vượt 50 triệu -> S00003). UC-02 (từ BP2) gồm Tình huống 2A (Khi tồn ST-001 giảm dưới 100 ream -> Tự động sinh đơn mua P00001 đặt 230 ream)."*

---

# SLIDE 6: KẾT QUẢ CHẠY THỰC TẾ `UC-01` (TÌNH HUỐNG 1A) TRÊN ODOO
**Người trình bày:** Võ Duy Bình (Speaker 1) | **Thời lượng:** 60 giây

* **EN:** *"Here is our live Odoo evidence for UC-01 Scenario 1A: Sales Order S00001 auto-applied the 65,000 VND contract rate (3,575,000 VND total, Net 30). Delivery WH/OUT/00002 dispatched 50/50 reams from Aisle-02/Bin-04 in Done status. Invoice INV/2026/00001 matched delivered quantities and reconciled via Vietcombank in In Payment status."*
* **VN:** *"Đây là bằng chứng chạy thật trên Odoo cho Tình huống 1A: Đơn hàng `S00001` tự động áp đúng giá hợp đồng 65.000 ₫ (tổng 3.575.000 ₫, hạn Net 30). Phiếu xuất kho `WH/OUT/00002` đã xuất đủ 50 ream tại `Aisle-02/Bin-04` trạng thái Done. Hóa đơn `INV/2026/00001` đối soát 3 bên chuẩn xác và khớp thanh toán Vietcombank (`In Payment`)."*

---

# SLIDE 7: KẾT QUẢ CHẠY THỰC TẾ `S00003` (1B) & `P00001` (2A) TRÊN ODOO
**Người trình bày:** Phạm Nguyễn Gia Thuận (Speaker 2) | **Thời lượng:** 60 giây

* **EN:** *"For Scenario 1B, Quotation S00003 for Hoang Gia Paper immediately triggered Odoo's amber Credit Limit Warning ribbon. For UC-02 Scenario 2A, Reordering Rule RR/ST-001/01 automatically generated Purchase Order P00001 for 230 reams (13,156,000 VND) to Ben Cat Paper Supplier."*
* **VN:** *"Với Tình huống 1B, báo giá `S00003` cho Công ty Hoàng Gia lập tức kích hoạt dải cảnh báo vượt hạn mức nợ `Credit Limit Warning`. Với Tình huống 2A của UC-02, quy tắc `RR/ST-001/01` tự động sinh đơn mua hàng `P00001` mua 230 ream (13.156.000 ₫) gửi Nhà cung cấp Giấy Bến Cát."*

---

# SLIDE 8: BẢNG PHÂN TÍCH GAP, MINH CHỨNG & GIẢI PHÁP
**Người trình bày:** Phạm Nguyễn Gia Thuận (Speaker 2) | **Thời lượng:** 90 giây

* **EN:** *"Comparing our TO-BE design against live Odoo revealed 5 classified gaps with empirical screenshot proof: GAP-01 & GAP-04 (Configuration Gaps) are solved by enabling Advanced Pricelists and Delivered-Quantity invoicing. GAP-02 (Process/UX) is solved via Sales SOP. Crucially, GAP-03 (Process & Role/Permission Gap on S00003): standard Odoo issues a Soft Warning rather than hard-blocking Confirm; we resolved this without risky custom code via Two-Tier Role Authorization. Finally, GAP-05 (Integration Gap): Circular 78 Tax Authority XML requires a Phase 3 VNPT/Viettel e-Invoice API connector."*
* **VN:** *"Đối chiếu thực tế trên Odoo giúp nhóm nhận diện 5 Gap kèm minh chứng hình ảnh cụ thể: GAP-01 & GAP-04 (Configuration Gap) giải quyết bằng cấu hình Bảng giá và chính sách xuất hóa đơn theo lượng thực giao. GAP-02 (Process Gap) giải quyết bằng quy trình SOP kiểm tra ATP. Đặc biệt là GAP-03 (Process & Role/Permission Gap trên `S00003`): Odoo chuẩn chỉ cảnh báo mềm, nhóm giải quyết bằng Phân quyền 2 cấp (Sales Rep chỉ tạo Draft, Giám đốc mới được Confirm) mà không cần viết code tùy biến. Cuối cùng là GAP-05 (Integration Gap): Hóa đơn điện tử Thông tư 78 cần tích hợp API VNPT/Viettel ở Giai đoạn 3."*

---

# SLIDE 9: KẾT QUẢ KIỂM THỬ UAT (8/8 PASS)
**Người trình bày:** Phạm Nguyễn Gia Thuận (Speaker 2) | **Thời lượng:** 45 giây

* **EN:** *"All 8 UAT scenarios (TC-01 through TC-08) tracing back to our 8 Functional Requirements passed 100% on the live Odoo Cloud instance."*
* **VN:** *"Toàn bộ 8 kịch bản kiểm thử UAT (`TC-01` đến `TC-08`) bám sát 8 Yêu cầu Chức năng đều đạt trạng thái **PASS 100%** trên hệ thống Odoo Cloud thực tế."*

---

# SLIDE 10: TỔNG KẾT ROI & DEMO ODOO TRỰC TIẾP
**Người trình bày:** Võ Duy Bình & Phạm Nguyễn Gia Thuận | **Thời lượng:** 45 giây (+ 3.5 phút Demo Live)

* **EN:** *"In summary, our solution eliminates contract billing errors (~50M VND/month saved), cuts stockouts by 95%, and reduces accounting reconciliation by 90%. We will now demonstrate these live workflows directly on `edu-officeprodistribution.odoo.com` and welcome your questions."*
* **VN:** *"Tổng kết lại, giải pháp giúp doanh nghiệp triệt tiêu sai giá (~50 triệu/tháng), giảm 95% đứt hàng và giảm 90% giờ làm việc kế toán. Ngay bây giờ nhóm xin demo trực tiếp luồng này trên `edu-officeprodistribution.odoo.com` và kính mời Cô đặt câu hỏi phản biện!"*
