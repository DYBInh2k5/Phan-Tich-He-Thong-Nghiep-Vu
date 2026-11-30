# FACULTY OF TECHNOLOGY — HOA SEN UNIVERSITY
## COURSE: BUSINESS SYSTEMS ANALYSIS (BSA) — ACADEMIC YEAR 2026–2027, SEMESTER 1
### WEEK 12: INDIVIDUAL ASSIGNMENT & EXIT TICKET
**Topic:** TO-BE Validation & ERP Gap Analysis

---

# BÁO CÁO KẾT QUẢ THỰC HÀNH CÁ NHÂN & PHIẾU EXIT TICKET (TUẦN 12)

* **Họ và tên sinh viên:** **Võ Duy Bình**
* **Mã số sinh viên (MSSV):** **22301500**
* **Lớp:** BA2631 — Semester 1 (2026–2027)
* **Giảng viên hướng dẫn:** ThS. Nguyễn Thị Thanh Thanh
* **Nhóm thực hiện:** Nhóm 6 (Scenario B: B2B Wholesale & Distribution — Office Supplies & Stationery)
* **Doanh nghiệp mô phỏng:** Công ty TNHH Phân phối Văn phòng phẩm OfficePro (`OfficePro Distribution Co., Ltd.`)
* **Vai trò trong nhóm:** **Nhóm trưởng (Team Leader) / Lead Business Analyst**
* **Tài khoản Odoo cá nhân:** `Võ Duy Bình` (Email: `binh.vd22301500@sinhvien.hoasen.edu.vn` — Quyền: Administrator / Lead BA — Mã NV: `041223015001`)
* **Hệ thống ERP thực nghiệm:** Odoo SaaS Enterprise 18.0 ([https://edu-officeprodistribution.odoo.com/odoo](https://edu-officeprodistribution.odoo.com/odoo))

---

## 📌 PHẦN 1: EXIT TICKET (THEO YÊU CẦU SLIDE 20)

### Câu hỏi Exit Ticket:
> *"What is one difference between your TO-BE process and the Odoo workflow? Explain why this difference does or does not require customization."*  
> *(Nêu một điểm khác biệt giữa quy trình TO-BE của nhóm bạn và luồng làm việc thực tế trên Odoo? Giải thích vì sao điểm khác biệt này CẦN hoặc KHÔNG CẦN phải lập trình tùy biến - Customization?)*

---

### Bài làm Exit Ticket của sinh viên Võ Duy Bình:

#### 1. Điểm khác biệt cụ thể giữa quy trình TO-BE và luồng Odoo Standard (The Identified Difference):
* **Thiết kế quy trình TO-BE của nhóm:**
  Trong quy trình xử lý đơn hàng bán sỉ B2B (`BP1: B2B Order Fulfillment`), nhóm đặt ra quy tắc nghiệp vụ kiểm soát rủi ro công nợ **`BR-R03 (Strict Credit Limit Enforcement)`**: Khi nhân viên kinh doanh tạo đơn bán hàng cho khách hàng doanh nghiệp, nếu tổng dư nợ hiện tại cộng với giá trị đơn hàng mới vượt quá hạn mức tín dụng được cấp (ví dụ: 50.000.000 VNĐ) hoặc khách hàng có hóa đơn quá hạn > 30 ngày, hệ thống **bắt buộc phải khóa cứng đơn hàng (Hard Blocking / Credit Hold)**. Nhân viên kinh doanh tuyệt đối không thể tự bấm nút Xác nhận đơn hàng (`Confirm Order`) để ngăn chặn việc tuồn hàng cho khách nợ xấu.
* **Luồng làm việc thực tế trên Odoo Standard:**
  Khi cấu hình tính năng `Sales Credit Limit` mặc định trong phân hệ Bán hàng (Sales App) của Odoo Enterprise, khi nhân viên kinh doanh tạo báo giá cho khách hàng vượt hạn mức nợ (ví dụ: Khách hàng `Cty TNHH Hoàng Gia` với đơn `S00003`), hệ thống hiển thị một **thông báo cảnh báo màu cam/đỏ (Soft Warning Ribbon)** thông báo khách hàng đã vượt hạn mức. Tuy nhiên, nút **"Confirm"** trên giao diện vẫn có thể nhấp được (clickable) nếu nhân viên có quyền Sales User cơ bản, cho phép đơn hàng tiếp tục được chuyển sang trạng thái Sales Order nếu không có phân quyền bổ sung.

#### 2. Phân tích: Điểm khác biệt này KHÔNG CẦN phải lập trình tùy biến (Does NOT Require Customization):
Dựa trên nguyên tắc cốt lõi của bài học Tuần 12: *"A difference between the design and the system does not automatically mean the software must be customized"*, sinh viên kết luận điểm khác biệt này **hoàn toàn KHÔNG CẦN lập trình viết code Python (Customization)**, vì các lý do sau:

1. **Áp dụng Tái thiết kế quy trình kết hợp Phân quyền (Process Reengineering & Role Authorization):**
   * Thay vì can thiệp vào mã nguồn Odoo để khóa nút Confirm (vốn tốn chi phí phát triển và gây khó khăn khi nâng cấp hệ thống Odoo sau này), doanh nghiệp điều chỉnh quy trình quản lý:
   * **Cấu hình phân quyền (Role/Permission):** Thiết lập phân quyền hai cấp: Nhân viên kinh doanh thông thường (`Sales / User: Own Documents Only`) chỉ có quyền tạo Báo giá (`Quotation`). Chỉ có **Trưởng phòng Kinh doanh (Sales Manager)** hoặc **Kế toán trưởng (Billing Officer)** mới có quyền nhấn `Confirm` các đơn hàng bị gắn cờ cảnh báo nợ.
   * Đây là một giải pháp giải quyết khoảng trống theo nhóm **Process Gap & Role/Permission Gap** chuẩn mực, vừa đáp ứng 100% mục tiêu kiểm soát rủi ro tài chính của doanh nghiệp, vừa giữ cho hệ thống Odoo nguyên bản (Pure Standard Out-of-the-box).

2. **Tận dụng công cụ cấu hình không cần code (No-Code Automated Actions):**
   * Trên Odoo Studio / Automated Actions sẵn có, người quản trị có thể dễ dàng thiết lập một Trigger: *"Khi đơn hàng có trường Credit Limit Exceeded = True, chuyển đơn hàng sang trạng thái chờ duyệt (Waiting Approval) và gửi thông báo qua Discuss/Email đến Giám đốc Tài chính"*.
   * Do đó, việc đòi hỏi lập trình code mới là không hợp lý và vi phạm nguyên tắc *"Customization comes last, not first"*.

---

## 📌 PHẦN 2: MINH CHỨNG THỰC THI GIAO DỊCH CÁ NHÂN TRÊN ODOO (INDIVIDUAL VALIDATION EVIDENCE)

Trong buổi thực hành Tuần 12, sinh viên Võ Duy Bình đã trực tiếp vận hành luồng giao dịch bán hàng B2B trên database thực tế của nhóm:

### 1. Bảng tóm tắt giao dịch cá nhân thực hiện:

| Mã chứng từ | Phân hệ Odoo | Hành vi nghiệp vụ được xác thực | Trạng thái ghi nhận | Kết quả đối chiếu với TO-BE |
| :---: | :---: | :--- | :---: | :---: |
| **`S00001`** | Sales | Tạo Báo giá B2B cho Tập đoàn ABC với 50 ream `ST-001`. Tự động áp dụng Bảng giá hợp đồng `CTR-2026-001` (đơn giá 65.000 ₫ thay vì 75.000 ₫). | **Sales Order** | **Trùng khớp 100%** với quy tắc `BR-R01` trong TO-BE. |
| **`INV/2026/00001`** | Invoicing | Xuất hóa đơn GTGT điện tử từ đơn hàng `S00001` và phiếu xuất `WH/OUT/00002`. Đối chiếu 3 bên (3-Way Match) và hạch toán thanh toán qua Vietcombank. | **In Payment** | **Trùng khớp 100%** với quy tắc `BR-R04` (Khớp 3 bên tự động). |
| **`S00003`** | Sales | Tạo báo giá bán hàng cho khách nợ xấu (Cty TNHH Hoàng Gia) có tổng dư nợ vượt hạn mức 50.000.000 VNĐ. Hệ thống kích hoạt cảnh báo Credit Limit Warning. | **Quotation (Hold)** | **Phát hiện Gap nghiệp vụ** (Soft Warning vs Hard Lock). |

---

### 2. Hình ảnh minh chứng giao dịch thực tế do sinh viên thực hiện:

#### Minh chứng 1: Bàn làm việc Odoo và các phân hệ của OfficePro Distribution
![Odoo Dashboard Overview](image/Week12/odoo_dashboard_overview.png)
*Hình 12.1: Giao diện Trung tâm điều hành 25 ứng dụng Odoo SaaS Enterprise của doanh nghiệp OfficePro Distribution Co., Ltd.*

#### Minh chứng 2: Đơn bán hàng `S00001` tự động áp dụng giá hợp đồng
![Đơn bán hàng S00001](image/Week12/odoo_sales_order_s00001.png)
*Hình 12.2: Đơn bán hàng B2B S00001 do Võ Duy Bình tạo lập — Hệ thống tự động áp đơn giá chiết khấu theo hợp đồng 65.000 ₫/ream và tính đúng thuế GTGT 10%.*

#### Minh chứng 3: Hóa đơn điện tử `INV/2026/00001` ghi sổ và đối soát thanh toán
![Hóa đơn bán hàng INV/2026/00001](image/Week12/odoo_invoice_inv00001.png)
*Hình 12.3: Hóa đơn bán lẻ INV/2026/00001 liên kết trực tiếp với SO và DO, đối soát 3 bên và đã khớp thanh toán Vietcombank (In Payment).*

#### Minh chứng 4: Cảnh báo hạn mức tín dụng Credit Limit Warning trên báo giá `S00003` (Bằng chứng Gap Analysis)
![Cảnh báo công nợ S00003](image/Week12/odoo_quotation_credit_hold_s00003.png)
*Hình 12.4: Báo giá S00003 cho Công ty Hoàng Gia bị gắn cờ cảnh báo Credit Limit Warning khi khách nợ vượt 50 triệu và có hóa đơn quá hạn — Bằng chứng thực tế cho bài làm Exit Ticket.*

---

## 📌 PHẦN 3: BÀI HỌC KINH NGHIỆM CÁ NHÂN (PERSONAL LESSON LEARNED)

1. **Tư duy của một Business Analyst hiện đại:** Khi triển khai ERP, BA không phải là người "ép" phần mềm phải làm giống 100% từng thói quen cũ của doanh nghiệp. Vai trò quan trọng nhất của BA là phân tích bản chất nhu cầu nghiệp vụ (Business Need) và hướng dẫn doanh nghiệp tận dụng các Best Practices có sẵn của ERP để tinh gọn quy trình (Business Process Reengineering).
2. **Kỹ năng phân loại Gap:** Việc phân biệt rõ giữa 6 loại khoảng trống (Configuration, Process, Functional, Data, Role/Permission, Integration) giúp BA đưa ra đề xuất chính xác, tránh việc đội ngũ kỹ thuật lao vào viết code tùy biến tốn kém hàng trăm triệu đồng trong khi chỉ cần thay đổi quy trình nội bộ hoặc cấu hình thêm phân quyền là giải quyết xong vấn đề.

---
*Báo cáo được hoàn thành và nộp đúng hạn vào ngày 30/11/2026 bởi sinh viên Võ Duy Bình (MSSV: 22301500).*
