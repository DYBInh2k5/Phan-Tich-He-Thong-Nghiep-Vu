# FACULTY OF TECHNOLOGY — HOA SEN UNIVERSITY
## COURSE: BUSINESS SYSTEMS ANALYSIS (BSA) — ACADEMIC YEAR 2026–2027, SEMESTER 1
### WEEK 12: GROUP ASSIGNMENT REPORT
**Topic:** TO-BE Validation & ERP Gap Analysis

---

# BÁO CÁO KẾT QUẢ THỰC HÀNH NHÓM (TUẦN 12)
## XÁC THỰC QUY TRÌNH TO-BE & PHÂN TÍCH KHOẢNG TRỐNG HỆ THỐNG ERP ODOO

* **Môn học:** Business Systems Analysis (BSA) — Mã môn: 2631
* **Giảng viên hướng dẫn:** ThS. Nguyễn Thị Thanh Thanh
* **Nhóm thực hiện:** **Nhóm 6**
* **Kịch bản doanh nghiệp:** Scenario B — B2B Wholesale & Distribution (Office Supplies & Stationery)
* **Doanh nghiệp mô phỏng:** Công ty TNHH Phân phối Văn phòng phẩm OfficePro (`OfficePro Distribution Co., Ltd.`)
* **Thành viên nhóm:**
  1. **Võ Duy Bình (MSSV: 22301500)** — Nhóm trưởng / Lead BA & Solutions Architect
  2. **Phạm Nguyễn Gia Thuận (MSSV: 22204631)** — QA Specialist & Inventory/Operations Analyst
* **Hệ thống ERP thực nghiệm:** Odoo Enterprise Cloud SaaS v18.0 ([https://edu-officeprodistribution.odoo.com/odoo](https://edu-officeprodistribution.odoo.com/odoo))
* **Thời gian thực hiện:** Ngày 30 tháng 11 năm 2026

---

## 1. SELECTED USE CASES FOR VALIDATION (LỰA CHỌN USE CASES ĐỂ XÁC THỰC)

Theo hướng dẫn tại Slide 5, nhóm lựa chọn **03 Use Cases cốt lõi** gắn liền với hoạt động kinh doanh sống còn của OfficePro, có các yêu cầu nghiệp vụ rõ ràng và tương tác trực tiếp với các phân hệ Odoo trên database thực tế:

```
+---------------------------------------------------------------------------------------------------+
|                                 CORE BUSINESS USE CASES (NHÓM 6)                                  |
+----------------------------------+----------------------------------+-----------------------------+
| UC-01: B2B Contract Sales Order | UC-02: Available-to-Promise &    | UC-03: 3-Way Matching &     |
| (Tạo & Xác nhận Đơn bán B2B)     | Warehouse Delivery Fulfillment   | Electronic Invoicing        |
| -> App: Sales                    | -> App: Inventory                | -> App: Invoicing           |
+----------------------------------+----------------------------------+-----------------------------+
```

### Chi tiết 03 Use Cases được lựa chọn:

#### 1.1. Use Case 1 (`UC-01`): Tạo và Xác nhận Đơn bán hàng B2B theo Hợp đồng khung (Create and Confirm B2B Sales Order with Contract Pricing)
* **Mục tiêu nghiệp vụ (Business Goal):** Loại bỏ hoàn toàn tỷ lệ sai lệch đơn giá hợp đồng 5–8% trên bảng tính Excel thủ công, bảo vệ biên lợi nhuận và ngăn chặn thất thoát ~50 triệu VNĐ/tháng.
* **Tác nhân chính (Primary Actor):** Nhân viên Kinh doanh (Sales Staff / B2B Account Manager).
* **Quy trình nghiệp vụ liên quan:** `BP1: B2B Order Fulfillment` (Xử lý đơn hàng B2B).
* **Hoạt động TO-BE liên quan:**
  1. Tiếp nhận đơn đặt hàng từ khách hàng doanh nghiệp qua Cổng thông tin/Email.
  2. Tạo Báo giá B2B trên hệ thống, chọn khách hàng đã ký hợp đồng khung.
  3. Hệ thống tự động kích hoạt Bảng giá Hợp đồng (`Pricelist`), tự động tính chiết khấu và kiểm tra hạn mức công nợ (`Credit Limit`).
  4. Xác nhận Báo giá thành Đơn bán hàng chính thức (`Sales Order`).
* **Kết quả kỳ vọng (Expected Business Outcome):** Đơn bán hàng được tạo với đơn giá chiết khấu chuẩn xác 100% theo hợp đồng, tự động khóa không cho nhân viên tự ý chỉnh sửa giá tùy tiện.

#### 1.2. Use Case 2 (`UC-02`): Kiểm tra Khả năng Cung ứng và Xuất kho Giao hàng (Check Product Availability & Process Delivery Order)
* **Mục tiêu nghiệp vụ (Business Goal):** Ngăn chặn triệt để tình trạng đứt hàng sau khi đã cam kết giao (Post-confirmation stockout: 3–4 vụ/tuần), rút ngắn thời gian chuẩn bị hàng từ 24–48 giờ xuống dưới 2 giờ.
* **Tác nhân chính (Primary Actor):** Nhân viên Thủ kho / Điều phối kho (Warehouse Staff / Inventory Controller).
* **Quy trình nghiệp vụ liên quan:** `BP1: B2B Order Fulfillment` & `BP3: Real-Time Inventory Control`.
* **Hoạt động TO-BE liên quan:**
  1. Kiểm tra tồn kho khả dụng thời gian thực (`Available-to-Promise - ATP`) trước khi cam kết ngày giao.
  2. Tiếp nhận Phiếu xuất kho giao hàng (`Delivery Order`) tự động sinh từ đơn bán hàng đã duyệt.
  3. Thực hiện Pick & Pack tại các vị trí kệ chính xác (`Aisle-02/Bin-04`) bằng mã vạch Barcode.
  4. Xác nhận xuất kho giao hàng (`Validate Delivery`), tự động trừ số lượng tồn kho vật lý (`On Hand`).
* **Kết quả kỳ vọng (Expected Business Outcome):** Hàng hóa được giao đúng tiến độ, số lượng tồn kho thực tế và dự báo được đồng bộ tức thời trên toàn hệ thống.

#### 1.3. Use Case 3 (`UC-03`): Đối soát 3 Bên và Phát hành Hóa đơn VAT Điện tử (3-Way Matching & Electronic Invoicing)
* **Mục tiêu nghiệp vụ (Business Goal):** Xóa bỏ 15–20 giờ làm việc thủ công mỗi tuần của phòng Kế toán trong việc đối chiếu giấy tờ, đảm bảo hóa đơn phát hành khớp đúng 100% với số lượng thực giao và điều khoản thanh toán Net 30.
* **Tác nhân chính (Primary Actor):** Kế toán viên Công nợ (Accounts Receivable Accountant).
* **Quy trình nghiệp vụ liên quan:** `BP1: B2B Order Fulfillment` (Giai đoạn Kế toán & Tài chính).
* **Hoạt động TO-BE liên quan:**
  1. Nhận thông báo xuất kho hoàn tất từ phân hệ Kho vận.
  2. Tạo Hóa đơn GTGT điện tử từ Đơn bán hàng (`Create Invoice based on Delivered Quantities`).
  3. Hệ thống thực hiện cơ chế đối soát 3 chiều tự động giữa SO - Phiếu xuất kho (DO) - Hóa đơn (INV).
  4. Ghi sổ hóa đơn (`Post Invoice`), tự động theo dõi hạn nợ 30 ngày (`Net 30`) và khớp thanh toán ngân hàng.
* **Kết quả kỳ vọng (Expected Business Outcome):** Hóa đơn điện tử hợp lệ được phát hành ngay lập tức sau khi giao hàng, giảm thời gian thu hồi công nợ quá hạn.

---

## 2. TO-BE TO ODOO WORKFLOW MAPPING (ÁNH XẠ HOẠT ĐỘNG TO-BE SANG ODOO)

Bảng ánh xạ toàn diện từ các hoạt động trong mô hình TO-BE Swimlane/BPMN sang các ứng dụng và hành vi phản hồi của Odoo:

| Mã bước | Hoạt động TO-BE (TO-BE Activity) | Vai trò phụ trách (Role) | Phân hệ Odoo (Odoo App) | Hành vi kỳ vọng của hệ thống (Expected System Behavior) | Đánh giá độ tương thích (Compatibility Classification) |
| :---: | :--- | :--- | :---: | :--- | :---: |
| **ACT-01** | Tiếp nhận đơn và nhập Báo giá B2B | Nhân viên Kinh doanh | **Sales** | Mở form tạo Báo giá mới (`Quotation`), chọn khách hàng doanh nghiệp đã cấu hình hợp đồng. | **Supported by Standard Odoo** |
| **ACT-02** | Tự động áp dụng giá theo hợp đồng | Hệ thống | **Sales** | Tự động chọn Bảng giá hợp đồng (`B2B Pricelist`), giảm giá 10% cho các SKU hợp đồng (ví dụ: `ST-001` từ 75.000₫ -> 65.000₫). | **Requiring Configuration** *(Cần bật tính năng Advanced Price Rules)* |
| **ACT-03** | Kiểm tra hạn mức công nợ khách hàng | Hệ thống | **Sales** | Kiểm tra tổng nợ khách hàng. Nếu nợ > 50.000.000₫, hiển thị cảnh báo Credit Limit Warning và chặn xác nhận. | **Needing Process Adjustment** *(Odoo Standard chỉ cảnh báo mềm, cần phân quyền duyệt)* |
| **ACT-04** | Kiểm tra tồn kho khả dụng (ATP) | Nhân viên Kinh doanh | **Sales / Inventory** | Hiển thị biểu tượng dự báo tồn kho thời gian thực; cảnh báo nếu số lượng đặt mua vượt quá tồn khả dụng. | **Supported by Standard Odoo** |
| **ACT-05** | Xác nhận Đơn bán hàng chính thức | Trưởng phòng KD | **Sales** | Chuyển Báo giá thành Sales Order (`S00001`); tự động kích hoạt lệnh giao hàng sang phân hệ Kho. | **Supported by Standard Odoo** |
| **ACT-06** | Tự động sinh Phiếu xuất kho giao hàng | Hệ thống | **Inventory** | Tự động tạo phiếu xuất kho `WH/OUT/00002` liên kết 1-1 với đơn `S00001` ở trạng thái chờ xử lý. | **Supported by Standard Odoo** |
| **ACT-07** | Soạn hàng và quét Barcode tại kệ | Thủ kho | **Inventory / Barcode** | Hiển thị vị trí kệ lưu kho `Aisle-02/Bin-04`; quét mã vạch EAN-13 để xác nhận số lượng Pick & Pack. | **Supported by Standard Odoo** |
| **ACT-08** | Hoàn tất xuất kho giao hàng | Thủ kho | **Inventory** | Nhấn `Validate` để hoàn tất phiếu xuất; hệ thống chuyển trạng thái `Done` và trừ tồn kho On Hand. | **Supported by Standard Odoo** |
| **ACT-09** | Tự động sinh yêu cầu mua hàng bù kho | Hệ thống | **Purchase** | Khi tồn kho giảm xuống dưới mức an toàn (Min: 100 Ream), tự động sinh đơn mua hàng `P00001` gửi NCC. | **Requiring Configuration** *(Cấu hình Reordering Rule `RR/ST-001/01`)* |
| **ACT-10** | Phát hành Hóa đơn bán hàng khớp 3 bên | Kế toán viên | **Invoicing** | Tự động tạo Hóa đơn điện tử `INV/2026/00001` căn cứ theo số lượng thực xuất trên `WH/OUT/00002`. | **Supported by Standard Odoo** |
| **ACT-11** | Ghi sổ và theo dõi công nợ Net 30 | Kế toán viên | **Invoicing** | Chuyển hóa đơn sang trạng thái `Posted`, ghi nhận nợ Tài khoản 131 với thời hạn thanh toán 30 ngày. | **Supported by Standard Odoo** |
| **ACT-12** | Khớp đối soát sao kê ngân hàng | Kế toán viên | **Accounting** | Tự động đối chiếu sao kê tài khoản Vietcombank với hóa đơn `INV/2026/00001`, chuyển trạng thái `In Payment`. | **Supported by Standard Odoo** |

---

## 3. ODOO DEMONSTRATION EVIDENCE (BẰNG CHỨNG THAO TÁC GIAO DỊCH TRÊN ODOO)

Nhóm 6 đã vận hành quy trình End-to-End hoàn chỉnh trên database đám mây độc lập của nhóm ([https://edu-officeprodistribution.odoo.com/odoo](https://edu-officeprodistribution.odoo.com/odoo)). Dưới đây là 04 giao dịch minh chứng đại diện:

### 3.1. Bảng tổng hợp chứng từ giao dịch thực tế đã ghi sổ:

| Giao dịch | Mã chứng từ thực tế | Phân hệ Odoo | Trạng thái ghi nhận | Giá trị / Khối lượng | Bằng chứng kiểm thử |
| :---: | :---: | :---: | :---: | :---: | :---: |
| **Đơn bán hàng B2B** | `S00001` | Sales | **Sales Order** (Confirmed) | 50 Ream ST-001 (3.575.000 ₫) | Áp tự động giá hợp đồng 65.000 ₫, VAT 10%. |
| **Phiếu xuất kho** | `WH/OUT/00002` | Inventory | **Done** (Completed) | 50 Ream xuất từ `Aisle-02/Bin-04` | Kho đã Pick & Pack và xuất hàng thành công. |
| **Hóa đơn GTGT** | `INV/2026/00001` | Invoicing | **In Payment** (Reconciled) | 3.575.000 ₫ (Khớp đối soát Vietcombank) | Đối soát 3 bên khớp 100% giữa SO - DO - INV. |
| **Đơn mua bù tồn kho** | `P00001` | Purchase | **Purchase Order** (Confirmed) | 230 Ream ST-001 (13.156.000 ₫) | Tự động sinh từ Reordering Rule `RR/ST-001/01`. |
| **Báo giá chặn nợ quá hạn** | `S00003` | Sales | **Quotation** (Credit Hold) | 8.250.000 ₫ (Khách nợ > 50 triệu) | Kích hoạt cảnh báo Credit Limit Warning (Minh chứng GAP-03). |

---

### 3.2. Hình ảnh minh chứng các giao dịch thực tế:

#### Hình 3.1: Trung tâm điều hành 25 ứng dụng Odoo của OfficePro Distribution Co., Ltd.
![Odoo Dashboard Overview](image/Week12/odoo_dashboard_overview.png)
*Hình 3.1: Màn hình Home Dashboard của doanh nghiệp OfficePro Distribution Co., Ltd. trên hệ thống Odoo SaaS Enterprise 18.0.*

#### Hình 3.2: Đơn bán hàng B2B `S00001` áp dụng tự động giá hợp đồng
![Đơn bán hàng S00001](image/Week12/odoo_sales_order_s00001.png)
*Hình 3.2: Đơn hàng S00001 bán cho Tập đoàn ABC — Hệ thống Odoo tự động nhận diện Bảng giá hợp đồng, áp dụng mức giá chiết khấu 65.000 ₫/ream và gắn Smart Buttons liên kết trực tiếp sang Phiếu xuất kho và Hóa đơn.*

#### Hình 3.3: Phiếu xuất kho giao hàng `WH/OUT/00002` hoàn tất xuất kho
![Phiếu xuất kho WH/OUT/00002](image/Week12/odoo_delivery_whout00002.png)
*Hình 3.3: Phiếu giao hàng WH/OUT/00002 ở trạng thái Done — Toàn bộ 50 ream giấy đã được thủ kho xuất khỏi vị trí lưu kho Aisle-02/Bin-04, tự động trừ tồn kho On-hand tức thời.*

#### Hình 3.4: Hóa đơn GTGT bán lẻ `INV/2026/00001` đối soát 3 chiều và thanh toán
![Hóa đơn bán lẻ INV/2026/00001](image/Week12/odoo_invoice_inv00001.png)
*Hình 3.4: Hóa đơn điện tử INV/2026/00001 được sinh tự động từ đơn hàng và phiếu xuất, hiển thị trạng thái In Payment sau khi kế toán khớp lệnh đối soát qua tài khoản ngân hàng Vietcombank.*

#### Hình 3.5: Đơn mua hàng tự động bù kho `P00001` gửi Nhà cung cấp
![Đơn mua hàng P00001](image/Week12/odoo_purchase_order_p00001.png)
*Hình 3.5: Đơn mua hàng P00001 trị giá 13.156.000 ₫ gửi Nhà cung cấp Giấy Bến Cát được hệ thống tự động khởi tạo khi tồn kho kho chính chạm ngưỡng tối thiểu 100 ream.*

#### Hình 3.6: Quản lý tồn kho thực tế và danh mục Master Data sản phẩm
![Danh mục tồn kho sản phẩm](image/Week12/odoo_products_inventory.png)
*Hình 3.6: Màn hình quản lý sản phẩm trong phân hệ Inventory — Hiển thị tồn kho On Hand thực tế của ST-001 (278 ream), ST-002 (149 ream), ST-003 (189 hộp), CB-001 (110 bộ).*

#### Hình 3.7: Bằng chứng phân tích Gap — Cảnh báo hạn mức công nợ trên báo giá `S00003`
![Cảnh báo công nợ S00003](image/Week12/odoo_quotation_credit_hold_s00003.png)
*Hình 3.7: Báo giá S00003 cho Cty Hoàng Gia bị hệ thống kích hoạt cảnh báo Credit Limit Warning (Minh chứng GAP-03 trong Bảng phân tích khoảng trống ERP).*

---

## 4. ERP GAP ANALYSIS TABLE (BẢNG PHÂN TÍCH KHOẢNG TRỐNG ERP CHUẨN SLIDE 23)

Theo đúng cấu trúc chuẩn được quy định tại **Slide 23 của bài giảng Tuần 12**, nhóm tổng hợp bảng phân tích khoảng trống chi tiết giữa yêu cầu nghiệp vụ doanh nghiệp và phần mềm Odoo:

| ID | Related Use Case / FR | TO-BE Activity | Actual Odoo Behavior | Gap Description | Gap Category (6 Types) | Evidence | Recommended Solution |
| :---: | :---: | :--- | :--- | :--- | :---: | :--- | :--- |
| **GAP-01** | `UC-01` / `FR-01` | Áp dụng đơn giá cố định theo hợp đồng khung B2B (`CTR-2026-001`). | Odoo mặc định chỉ có một giá niêm yết bán lẻ chung cho mọi khách hàng. | Cần cơ chế tự động nhận diện giá riêng cho từng đối tác doanh nghiệp mà không để nhân viên tự sửa giá. | **Configuration Gap** | Đơn `S00001` cấu hình bảng giá `B2B Pricelist Net 30`. | **Configure Odoo:** Kích hoạt tính năng `Pricelists (Advanced price rules)` và phân quyền không cho phép Sales User ghi đè giá. |
| **GAP-02** | `UC-01` / `FR-02` | Nhân viên kinh doanh phải kiểm tra tồn kho khả dụng thời gian thực trước khi chốt đơn. | Nhân viên có thể tạo báo giá mà không cần mở phân hệ kho, nhưng dễ bỏ qua cảnh báo nếu không chú ý biểu tượng nhỏ. | Báo giá hiển thị cảnh báo tồn kho nhưng không bắt buộc xem chi tiết ngày hàng về dự kiến. | **Process / Usability Gap** | Cảnh báo tồn kho ATP `Forecasted Stock: 0 Available` trên đơn `S00001`. | **Process Reengineering (BPR):** Huấn luyện SOP bán hàng: bắt buộc nhân viên nhấp vào widget dự báo tồn kho trước khi gửi báo giá cho khách. |
| **GAP-03** | `UC-01` / `FR-05` | Khóa cứng không cho xuất đơn bán hàng nếu khách nợ quá hạn hoặc vượt hạn mức 50 triệu VNĐ. | Odoo Standard chỉ hiển thị dải ruy-băng cảnh báo màu cam (Soft Warning), nút Confirm vẫn có thể nhấp được nếu có quyền. | Thiết kế TO-BE yêu cầu Hard Blocking, trong khi Odoo Standard chỉ cung cấp Soft Warning. | **Process & Role/Permission Gap** | Báo giá `S00003` cho Cty Hoàng Gia bị cảnh báo Credit Limit Warning. | **Process Adjustment & Role Permissions:** Thiết lập phân quyền hai cấp: chỉ có Giám đốc Kinh doanh mới có quyền xác nhận đơn vượt hạn mức nợ. Không cần viết code customize. |
| **GAP-04** | `UC-03` / `FR-04` | Kế toán chỉ được xuất hóa đơn VAT khi kho đã xuất giao hàng thực tế (Đối chiếu 3 chiều). | Nếu cấu hình sai, Odoo cho phép xuất hóa đơn ngay từ số lượng đặt hàng (`Ordered Quantities`). | Nguy cơ xuất hóa đơn khống trước khi kho có hàng giao, gây sai lệch báo cáo thuế và tranh chấp khách hàng. | **Configuration Gap** | Hóa đơn `INV/2026/00001` sinh từ phiếu xuất `WH/OUT/00002`. | **Configure Odoo:** Thiết lập chính sách xuất hóa đơn mặc định của công ty là `Invoicing Policy = Delivered Quantities` (Chỉ xuất theo số lượng thực giao). |
| **GAP-05** | `UC-03` / `NFR-03` | Xuất Hóa đơn điện tử có mã của Cơ quan Thuế theo Nghị định 123/2020/NĐ-CP & Thông tư 78/2021/TT-BTC. | Odoo Enterprise quốc tế chỉ hỗ trợ định dạng hóa đơn PDF tiêu chuẩn, chưa có kết nối trực tiếp với Tổng cục Thuế Việt Nam. | Thiếu phân hệ truyền nhận dữ liệu hóa đơn điện tử với nhà cung cấp dịch vụ hóa đơn Việt Nam (VNPT, Viettel, M-Invoice). | **Integration Gap** | Hóa đơn `INV/2026/00001` hiện chỉ lưu nội bộ trên Odoo dưới dạng chứng từ kế toán. | **System Integration:** Sử dụng RESTful API tích hợp Odoo với đơn vị cung cấp giải pháp Hóa đơn điện tử được cấp phép tại Việt Nam (VNPT-Invoice). |

---

## 5. SOLUTION RECOMMENDATIONS (ĐỀ XUẤT VÀ LÝ GIẢI GIẢI PHÁP)

Theo nguyên tắc cốt lõi của bài giảng Tuần 12 (Slide 12 & 13):
> **Thứ tự ưu tiên xử lý khoảng trống ERP:**  
> `(1) Chuẩn hóa phần mềm Odoo sẵn có` ➔ `(2) Cấu hình hệ thống (Configuration)` ➔ `(3) Tái thiết kế quy trình (BPR)` ➔ `(4) Tùy biến viết code (Customization)` hoặc `(5) Tích hợp bên ngoài (Integration)`.

Nhóm 6 đưa ra lập luận chi tiết cho từng giải pháp được đề xuất:

### 5.1. Lý giải lựa chọn Cấu hình hệ thống (Configuration) cho GAP-01 & GAP-04
* **Lý do lựa chọn:** Cả hai yêu cầu về Bảng giá hợp đồng B2B và Chính sách xuất hóa đơn theo hàng thực giao đều đã được Odoo hỗ trợ sẵn trong nhân hệ thống lõi (`Core Features`).
* **Lợi ích:** Không tốn chi phí phát triển, thời gian triển khai tức thì (dưới 1 giờ cấu hình), không bị xung đột khi Odoo nâng cấp lên các phiên bản sau này.

### 5.2. Lý giải lựa chọn Tái thiết kế quy trình & Phân quyền (BPR & Role Gap) cho GAP-02 & GAP-03
* **Lý do KHÔNG chọn Customization:** Việc viết code can thiệp để khóa cứng nút `Confirm` khi vượt hạn mức nợ tuy đơn giản về kỹ thuật, nhưng sẽ làm mất đi tính linh hoạt của doanh nghiệp thương mại (trong thực tế, có những khách hàng VIP nợ quá hạn nhưng Ban Giám đốc vẫn muốn châm chước xuất hàng để giữ quan hệ kinh doanh).
* **Giải pháp BPR hợp lý:** Thay vì cấm tuyệt đối bằng code, doanh nghiệp chuyển giao quyền quyết định lên cấp quản lý cao hơn (Trưởng phòng/Giám đốc). Điều này giúp kiểm soát rủi ro mà không làm đóng băng hoạt động kinh doanh.

### 5.3. Lý giải lựa chọn Tích hợp hệ thống (Integration) cho GAP-05
* **Lý do bắt buộc phải tích hợp:** Đây là khoảng trống mang tính pháp lý bắt buộc của thị trường Việt Nam (Tuân thủ pháp luật thuế). Odoo là phần mềm quốc tế nên không thể tự động phát hành hóa đơn có mã xác thực của Tổng cục Thuế Việt Nam.
* **Phương án tối ưu:** Không tự xây dựng hệ thống hóa đơn mới mà kết nối Odoo với cổng API của các nhà cung cấp uy tín (VNPT, Viettel) thông qua Webhook / OpenAPI chuẩn.

---

## 6. GROUP REFLECTION (BÀI HỌC KINH NGHIỆM CỦA NHÓM KHI THỰC HIỆN)

Sau khi hoàn thành việc xác thực quy trình TO-BE trên Odoo và thực hiện phân tích khoảng trống ERP trong Tuần 12, Nhóm 6 đúc kết được **03 bài học thực tiễn đắt giá**:

1. **Ranh giới giữa "Lỗi phần mềm" và "Quy trình chưa tối ưu":**  
   Khi mới bắt đầu chạy thử nghiệm, nhóm từng nghĩ Odoo thiếu chức năng vì không thấy nút khóa nợ tự động. Nhưng sau khi phân tích kỹ lưỡng, nhóm nhận ra đây là một Best Practice quốc tế về tính linh hoạt trong quản trị bán hàng. Điều này dạy cho BA bài học: *Trước khi kết luận phần mềm dở hay thiếu, hãy tự hỏi xem quy trình của mình đã tối ưu hay chưa.*
2. **Quy tắc vàng về Chi phí Tùy biến (Customization Pitfall):**  
   Tùy biến phần mềm (Customization) thoạt nhìn có vẻ thỏa mãn ngay ý muốn tức thời của người dùng, nhưng lại là "con dao hai lưỡi" làm tăng chi phí bảo trì, gây lỗi hệ thống và khiến doanh nghiệp không thể nâng cấp Odoo khi có phiên bản mới. Giải pháp thông minh nhất của một BA luôn là tận dụng tối đa cấu hình và tái thiết kế quy trình.
3. **Giá trị của Bằng chứng thực nghiệm (Evidence-Based BA):**  
   Một bài phân tích Fit-Gap sẽ trở nên vô giá trị nếu chỉ dựa trên lý thuyết suy diễn. Nhờ việc tự tay tạo các giao dịch thật (`S00001`, `WH/OUT/00002`, `INV/2026/00001`, `P00001`) và chụp lại các thông báo cảnh báo thực tế của Odoo, nhóm có được những luận cứ thuyết phục, vững chắc 100% khi bảo vệ đồ án trước Hội đồng chấm thi.

---
*Báo cáo được hoàn thành và đóng góp công bằng 50/50 bởi các thành viên Nhóm 6:*  
* **Võ Duy Bình (22301500)** — Chịu trách nhiệm Sections 1, 2, 4 (Phần Sales & Invoicing).  
* **Phạm Nguyễn Gia Thuận (22204631)** — Chịu trách nhiệm Sections 2, 3, 4 (Phần Inventory & Purchase), tổng hợp UAT và bằng chứng giao dịch.
