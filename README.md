## Bước 1: Rà soát phát hiện lỗi

### 1. Đánh giá khung prompt C.R.A.F.T (P1, P2, P3)

| Prompt | Thành phần đã có | Thành phần thiếu / yếu | Tác động đến kết quả AI |
| :--- | :--- | :--- | :--- |
| **P1** | Action *(chung chung)* | **Thiếu 4/5 thành phần:** Context, Role, Format, Tone | AI tự đoán tình huống lỗi, viết giọng máy móc, đổ lỗi cho người dùng và chèn mã lỗi kỹ thuật. |
| **P2** | Context, Role, Action, Tone | **Yếu ở Format** *(chỉ ghi "Ngắn gọn", không chốt giới hạn ≤ 20 ký tự)* & **Context** *(chưa rõ hành động đặt đơn)* | AI viết câu dài 44 ký tự, gây tràn khung nút bấm (UI overflow) trên thiết bị di động. |
| **P3** | Context, Action, Format, Tone | **Thiếu Role** *(UX Copywriter)* & **thiếu dữ liệu đầu vào ở Context** *(không cung cấp tiền món hiện tại là 64.000đ)* | AI thiếu dữ liệu nền nên tính nhầm số tiền món cần mua thêm. |

---

### 2. Phân tích lỗi trong 3 bản nháp của AI (D1, D2, D3)

| Bản nháp | Nội dung gốc của AI | Lỗi phát hiện & Phân tích chi tiết |
| :--- | :--- | :--- |
| **D1**<br>*(Nhắc ưu đãi)* | `"Giỏ 64.000đ: Mua thêm 26.000đ để được giảm 15.000đ phí giao hàng"`<br>*(66 ký tự)* | • **Sai lệch toán học / nghiệp vụ:** Mốc ưu đãi tính trên tiền món là `100.000đ - 64.000đ = 36.000đ`, nhưng AI tính sai thành `26.000đ` (thiếu 10.000đ).<br>• **Tràn số lượng ký tự:** Dài **66 ký tự**, vượt giới hạn cho phép (60 ký tự) **6 ký tự**. |
| **D2**<br>*(Nút CTA)* | `"Xác nhận đặt món và thanh toán 80.000đ ngay"`<br>*(44 ký tự)* | • **Tràn số lượng ký tự thiết kế:** Giới hạn nút CTA tối đa là **20 ký tự**, bản nháp dài **44 ký tự** → **vượt quá 24 ký tự**. |
| **D3**<br>*(Báo quán đóng cửa)* | `"Rất tiếc, quán đã đóng cửa vì bạn đặt quá muộn. Lỗi 503."`<br>*(57 ký tự)* | • **Vi phạm 3 nguyên tắc Heuristic & UX Writing:**<br>  1. **Đổ lỗi người dùng:** Dùng cụm *"vì bạn đặt quá muộn"* gây trải nghiệm tiêu cực.<br>  2. **Dùng mã lỗi kỹ thuật vô nghĩa:** Hiển thị *"Lỗi 503"* không thân thiện với người dùng phổ thông.<br>  3. **Thiếu lối ra (Error Recovery):** Không gợi ý hướng giải quyết tiếp theo (tìm quán tương tự). |

---

## Bước 2: Chuẩn hóa Prompt và Viết lại 3 nội dung

### 1. Chuẩn hóa Prompt P1 theo đầy đủ 5 thành phần C.R.A.F.T

> - **Context:** Khách hàng đang ở màn hình Giỏ hàng trên ứng dụng đặt đồ ăn ShopeeFood và chuẩn bị đặt món, nhưng quán ăn vừa ngừng nhận đơn/đóng cửa.
> - **Role:** Bạn là UX Copywriter chuyên viết microcopy cho ứng dụng di động.
> - **Action:** Viết 1 câu thông báo quán đã đóng cửa và gợi ý người dùng tìm các quán tương tự đang mở.
> - **Format:** Chỉ trả về 1 câu duy nhất, độ dài tối đa 60 ký tự (tính cả dấu cách và dấu câu).
> - **Tone:** Tự nhiên, lịch sự, đồng cảm, không đổ lỗi cho khách hàng và không dùng mã lỗi kỹ thuật.

---

### 2. Viết lại 3 nội dung chuẩn hóa

#### D1 — Dòng nhắc ưu đãi (Giới hạn ≤ 60 ký tự)
- **Nội dung chuẩn hóa:** `Mua thêm 36.000đ tiền món để giảm 15.000đ phí giao hàng`
- **Số ký tự thực tế:** **58 ký tự** *(tính cả dấu cách — đúng số tiền 36.000đ, đạt chuẩn ≤ 60 ký tự)*

#### D2 — Nút bấm CTA (Giới hạn ≤ 20 ký tự)
- **Nội dung chuẩn hóa:** `Đặt đơn • 80.000đ`
- **Số ký tự thực tế:** **17 ký tự** *(tính cả dấu cách — thể hiện rõ hành động và tổng thanh toán 80.000đ, đạt chuẩn ≤ 20 ký tự)*

#### D3 — Thông báo quán đóng cửa (Giới hạn ≤ 60 ký tự)
- **Nội dung chuẩn hóa:** `Quán tạm đóng cửa. Xem các quán tương tự đang mở nhé!`
- **Số ký tự thực tế:** **56 ký tự** *(tính cả dấu cách và dấu câu — ngôn ngữ tự nhiên, không đổ lỗi, bỏ mã lỗi 503, có gợi ý lối ra, đạt chuẩn ≤ 60 ký tự)*