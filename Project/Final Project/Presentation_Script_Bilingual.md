# KỊCH BẢN THUYẾT TRÌNH BẢO VỆ ĐỒ ÁN CUỐI KỲ (SONG NGỮ ANH - VIỆT)
## BSA FINAL CAPSTONE DEFENSE SCRIPT — GROUP 6 (11 SLIDES CÂN BẰNG 50/50)
**Doanh nghiệp:** Công ty TNHH Phân phối OfficePro (`OfficePro Distribution Co., Ltd.`) — Kịch bản B  
**Giảng viên hướng dẫn:** ThS. Nguyễn Thị Thanh Thanh  
**Nguyên tắc phân vai:** **1 Thành viên = 1 Luồng trọn vẹn (Swimlane ➔ Use Case + Tình huống Test ➔ Chạy Odoo Live ➔ Gap & Giải pháp)**

---

### 👥 PHÂN CÔNG THUYẾT TRÌNH CÂN BẰNG 50/50 (11 SLIDES + DEMO LIVE)

| Diễn giả (Speaker) | Luồng Nghiệp vụ Phụ trách | Số Slide | Thứ tự Slide & Phần Demo Live |
| :--- | :--- | :---: | :--- |
| **Thành viên 1: Võ Duy Bình**<br>*(MSSV: 22301500)* | **Luồng 1 (`BP1`):** Bán hàng B2B, Công nợ & Hóa đơn 3 bên | **5 Slides** + ½ Kết | **Slide 1, 2, 3, 4, 5** + Chốt ROI (**Slide 11**)<br>*(Demo Live: `S00001` & Cảnh báo nợ `S00003`)* |
| **Thành viên 2: Phạm Nguyễn Gia Thuận**<br>*(MSSV: 22204631)* | **Luồng 2 (`BP2`):** Tự động Bù kho, Mua hàng 3 bên, Gaps & UAT | **5 Slides** + ½ Kết | **Slide 6, 7, 8, 9, 10** + Điều phối Q&A (**Slide 11**)<br>*(Demo Live: `P00001`, `WH/OUT/00002` & `INV/2026/00001`)* |

---

# SLIDE 1: TRANG TIÊU ĐỀ & PHÂN CÔNG 1 NGƯỜI = 1 LUỒNG
**Người nói:** Võ Duy Bình | **Thời lượng:** 45 giây
* **EN:** *"Good morning MSc. Nguyen Thi Thanh Thanh and the Examination Board. I am Vo Duy Binh, Team Leader of Group 6, alongside my teammate Pham Nguyen Gia Thuan. Today we present our Phase 2 Final Defense for OfficePro Distribution (Scenario B). To ensure 50/50 ownership, I will present Flow 1 (BP1 Swimlane to UC-01 and live Odoo validation), and Thuan will present Flow 2 (BP2 Swimlane to UC-02, Gap Analysis, and UAT)."*
* **VN:** *"Kính chào Cô ThS. Nguyễn Thị Thanh Thanh và Hội đồng. Em là Võ Duy Bình, nhóm trưởng Nhóm 6, cùng bạn Phạm Nguyễn Gia Thuận. Hôm nay nhóm xin bảo vệ đồ án cuối kỳ theo cấu trúc cân bằng 1 người phụ trách trọn 1 luồng: Em trình bày Luồng 1 (Swimlane BP1 ➔ UC-01 ➔ chạy Odoo `S00001`/`S00003`), còn bạn Thuận trình bày Luồng 2 (Swimlane BP2 ➔ UC-02 ➔ chạy Odoo `P00001`, phân tích Gap và UAT)."*

# SLIDE 2: BỐI CẢNH, 3 PAIN POINTS, TRUY VẾT `BR → FR → UC` & PHÂN QUYỀN
**Người nói:** Võ Duy Bình | **Thời lượng:** 60 giây
* **EN:** *"Our 3 quantified pain points—5–8% pricing errors (~50M VND/month), 3–4 weekly stockouts, and 15–20h/week manual 3-way matching—derive directly into FR-01 through FR-05 and our 2 core Use Cases. We also configured strict role segregation in Odoo: Standard Sales Reps can only draft quotations and are blocked from editing contract rates or overriding credit holds."*
* **VN:** *"Từ 3 nỗi đau định lượng—sai giá 5–8% mất ~50 triệu/tháng, 3–4 vụ đứt hàng/tuần, và 15–20h/tuần đối soát tay—nhóm dẫn xuất thành các yêu cầu chức năng `FR-01` đến `FR-05` và 2 Use Case cốt lõi, đồng thời cấu hình phân quyền rõ ràng trên Odoo để nhân viên kinh doanh không thể tự sửa giá hay tự duyệt vượt nợ."*

# SLIDE 3: LUỒNG 1 — TO-BE SWIMLANE 1 (`BP1: ORDER FULFILLMENT`)
**Người nói:** Võ Duy Bình | **Thời lượng:** 50 giây
* **EN:** *"This is TO-BE Swimlane 1 (BP1) across 5 lanes. The Central ERP Engine lane automates contract pricing (FR-01), multi-hub ATP checks (FR-02), credit limit alerts (FR-03), bin-guided picking (FR-07), and 3-way matching (FR-05)."*
* **VN:** *"Đây là sơ đồ TO-BE Swimlane thứ nhất (`BP1`) qua 5 làn, trong đó làn Hệ thống ERP Trung tâm tự động hóa áp giá hợp đồng (`FR-01`), kiểm tra ATP (`FR-02`), cảnh báo nợ (`FR-03`), soạn hàng theo kệ (`FR-07`) và đối soát hóa đơn 3 bên (`FR-05`)."*

# SLIDE 4: LUỒNG 1 — ĐẶC TẢ `UC-01` & TÌNH HUỐNG TEST (`1A` & `1B`)
**Người nói:** Võ Duy Bình | **Thời lượng:** 60 giây
* **EN:** *"Derived from Swimlane BP1, UC-01 follows Cockburn standards (Trigger, Preconditions, Main & Exception Flows) and embeds two concrete Odoo test scenarios: Scenario 1A (Happy Path) orders 50 reams of ST-001 for Tap doan ABC at 65,000 VND through delivery and bank match. Scenario 1B tests credit exception handling for Hoang Gia Paper (debt > 50M VND)."*
* **VN:** *"Từ Swimlane BP1, nhóm đặc tả `UC-01` theo chuẩn Cockburn và viết trực tiếp 2 tình huống test Odoo: Tình huống 1A (Happy Path) bán 50 ream `ST-001` cho Tập đoàn ABC giá hợp đồng 65.000 ₫ đến xuất kho và khớp thanh toán; Tình huống 1B (Ngoại lệ) kiểm tra cảnh báo vượt hạn mức nợ 50 triệu với Công ty Hoàng Gia."*

# SLIDE 5: LUỒNG 1 — KẾT QUẢ CHẠY THỰC TẾ `UC-01` TRÊN ODOO
**Người nói:** Võ Duy Bình | **Thời lượng:** 60 giây
* **EN:** *"Here is our live Odoo proof for UC-01: Sales Order S00001 auto-applied 65,000 VND (3,575,000 VND total). Delivery WH/OUT/00002 completed 50/50 reams from Bin-04. Invoice INV/2026/00001 reconciled via Vietcombank (In Payment). And Quotation S00003 triggered Odoo's Credit Limit Warning ribbon."*
* **VN:** *"Đây là minh chứng chạy thật trên Odoo cho `UC-01`: Đơn `S00001` tự áp giá 65.000 ₫ (tổng 3.575.000 ₫), phiếu xuất `WH/OUT/00002` hoàn tất xuất 50/50 ream (`Done`), hóa đơn `INV/2026/00001` khớp Vietcombank (`In Payment`), và báo giá `S00003` kích hoạt cảnh báo `Credit Limit Warning`."*

# SLIDE 6: LUỒNG 2 — TO-BE SWIMLANE 2 (`BP2: AUTOMATED REPLENISHMENT`)
**Người nói:** Phạm Nguyễn Gia Thuận | **Thời lượng:** 50 giây
* **EN:** *"Moving to Flow 2, TO-BE Swimlane 2 (BP2) models Automated Inventory Replenishment across 4 lanes. When ST-001 drops below 100 reams, the ERP triggers Reordering Rule RR/ST-001/01 to issue PO P00001, tracks inbound receipt WH/IN/00001, and matches Vendor Bill BILL/2026/11/0001."*
* **VN:** *"Tiếp nối sang Luồng 2, sơ đồ TO-BE Swimlane 2 (`BP2`) mô hình hóa quy trình Tự động Bù kho & Nhập hàng qua 4 làn. Khi tồn kho `ST-001` dưới ngưỡng Min 100 ream, hệ thống tự động sinh PO `P00001`, quét nhập kho `WH/IN/00001` và đối soát hóa đơn NCC `BILL/2026/11/0001`."*

# SLIDE 7: LUỒNG 2 — ĐẶC TẢ `UC-02` & TÌNH HUỐNG TEST (`2A`)
**Người nói:** Phạm Nguyễn Gia Thuận | **Thời lượng:** 60 giây
* **EN:** *"From Swimlane BP2, UC-02 defines our Automated Reorder Trigger with concrete Scenario 2A: when ST-001 drops to 70 reams under Min 100 / Max 300, the scheduler calculates the 230-ream deficit and auto-generates Purchase Order P00001 (13,156,000 VND) to Ben Cat Paper Supplier."*
* **VN:** *"Từ Swimlane BP2, nhóm đặc tả `UC-02` kèm Tình huống 2A: khi tồn `ST-001` giảm xuống 70 ream dưới ngưỡng Min 100 / Max 300, hệ thống tự động tính lượng thiếu 230 ream và sinh đơn mua `P00001` trị giá 13.156.000 ₫ gửi NCC Giấy Bến Cát."*

# SLIDE 8: LUỒNG 2 — KẾT QUẢ CHẠY THỰC TẾ `UC-02` & SỔ TỒN KHO ODOO
**Người nói:** Phạm Nguyễn Gia Thuận | **Thời lượng:** 50 giây
* **EN:** *"Here is our live Odoo evidence for UC-02: Purchase Order P00001 automatically generated for 230 reams, and our live Inventory ledger confirming real-time On-Hand balances across all 10 SKUs (278 reams on hand for ST-001 post-receipt)."*
* **VN:** *"Đây là bằng chứng thực tế trên Odoo cho `UC-02`: Đơn mua `P00001` tự động đặt 230 ream từ Giấy Bến Cát và sổ tồn kho thời gian thực của 10 SKUs (`ST-001` đạt 278 ream sau khi nhập kho)."*

# SLIDE 9: BẢNG PHÂN TÍCH GAP, MINH CHỨNG & GIẢI PHÁP
**Người nói:** Phạm Nguyễn Gia Thuận | **Thời lượng:** 90 giây
* **EN:** *"Here is our Gap Analysis matching the Phase 2 Checklist: GAP-01 & GAP-04 (Configuration Gaps) are solved via Advanced Pricelists and Delivered-Quantity invoicing. GAP-02 (Process/UX) via Sales SOP. Crucially, GAP-03 (Process & Role Gap on S00003): Odoo shows a Soft Warning rather than hard-locking Confirm; we solved this without custom code via Two-Tier Role Authorization without contradicting business rules. GAP-05 (Integration Gap): Circular 78 Tax Authority XML requires a Phase 3 VNPT/Viettel e-Invoice API."*
* **VN:** *"Đây là bảng phân tích 5 Gaps kèm minh chứng hình ảnh: `GAP-01` & `GAP-04` (Configuration) xử lý bằng cấu hình Bảng giá & xuất hóa đơn theo lượng thực giao. `GAP-02` (Process/UX) xử lý bằng quy trình SOP. Trọng tâm là `GAP-03` (Process & Role Gap trên `S00003`): Odoo chỉ cảnh báo mềm, nhóm giải quyết bằng Phân quyền 2 cấp (không viết code) mà vẫn đảm bảo chặt chẽ quy tắc kiểm soát nợ. Cuối cùng `GAP-05` (Integration Gap) đề xuất kết nối API VNPT/Viettel cho Hóa đơn điện tử Thông tư 78."*

# SLIDE 10: KẾT QUẢ KIỂM THỬ UAT (`8/8 PASS`)
**Người nói:** Phạm Nguyễn Gia Thuận | **Thời lượng:** 45 giây
* **EN:** *"All 8 UAT test cases (TC-01 to TC-08) comparing Expected vs. Actual outcomes on live Odoo achieved a 100% pass rate."*
* **VN:** *"Toàn bộ 8 kịch bản UAT (`TC-01` đến `TC-08`) đối chiếu Kỳ vọng vs. Thực tế trên Odoo đều đạt **PASS 100%**."*

# SLIDE 11: TỔNG KẾT ROI & DEMO ODOO TRỰC TIẾP
**Người nói:** Võ Duy Bình & Phạm Nguyễn Gia Thuận | **Thời lượng:** 45 giây (+ Demo Live)
* **EN:** *"Our solution eliminates ~50M VND/month in pricing errors, cuts stockouts by 95%, and reduces AR workload by 90%. We will now demonstrate Flow 1 (S00001, S00003) and Flow 2 (P00001, WH/OUT/00002, INV/2026/00001) live on Odoo."*
* **VN:** *"Giải pháp giúp tiết kiệm ~50 triệu/tháng tiền sai giá, giảm 95% đứt hàng và giảm 90% giờ làm việc kế toán. Ngay bây giờ Bình và Thuận xin demo trực tiếp Luồng 1 và Luồng 2 trên Odoo cho Cô xem!"*
