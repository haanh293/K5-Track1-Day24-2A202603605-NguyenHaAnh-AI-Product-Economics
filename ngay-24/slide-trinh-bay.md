# Ba slide trình bày · Nhiệm vụ 5

Tự viết bằng lời của bạn, kể cả khi nhóm chiếu chung một bộ slide: trên lớp ai cũng có thể bị bốc thăm trình bày. Mọi số lấy từ file Excel của bạn; chạy `python3 scripts/tom_tat.py` (Windows: `py scripts/tom_tat.py`) để xem số. Cách viết: [docs/08](../docs/08-nhiem-vu-5-trinh-bay-va-nop.md).

## Slide 1 · Kết luận

Đề xuất **Thử nghiệm nhỏ** sản phẩm SổSạch trong **3 tháng** với **15 văn phòng kế toán** (5 văn phòng lớn, ngân sách tối đa 300 triệu), giá **1.990.000 đồng/tháng** (gồm 1.000 hoá đơn) cộng **2.200 đồng/hoá đơn vượt**, vì kịch bản cơ sở có NPV **+935,5 triệu** nhưng kịch bản xấu **hết tiền ngay tháng 7** (NPV −5.001,5 triệu).

- **Sản phẩm & chi phí 1 việc:** AI đọc ảnh/file 1 hoá đơn đầu vào, đối chiếu mã số thuế và nhập phần mềm kế toán; giá vốn **704 đồng/việc** (tiền gọi AI **254 đồng** nhỉnh hơn người kiểm tra **250 đồng**; phần chìm ngoài token **176,9%**).
- **Lý do giữ gói kết hợp:** Phí vượt **2.200 đồng** cao hơn giá sàn **2.113 đồng**, chặn được lỗ biên **−41,6%** nếu bán gói không giới hạn cho văn phòng lớn; bán trực tiếp (chia đối tác 0%) giữ biên gộp **68,8%**.
- **Điều kiện mở rộng & cắt giảm:** Chỉ đầu tư đủ 900 triệu khi doanh thu bình quân ≥ **3,8 triệu/khách** và giữ ≥ **4/5** văn phòng lớn; nếu kịch bản xấu xảy ra, từ tháng 4 hoãn tuyển 2 nhân sự, hạ chi cố định từ 200 triệu còn **130 triệu/tháng** và cắt quảng cáo.

## Slide 2 · Bằng chứng

Số của kịch bản cơ sở, trừ dòng ghi "xấu". Giữ nguyên chữ ở cột "Con số" để script đối chiếu được.

| Con số | Giá trị | Ở đâu trong file |
|---|---|---|
| Chi phí mỗi việc | 704 đồng | Sheet 1, B24 |
| Biên lợi nhuận gộp | 68,8% | Sheet 4, C7 |
| LTV ÷ CAC | 10,1 lần | Sheet 4, C11 |
| LTV ÷ CAC, kịch bản xấu | 2,6 lần | Sheet 4, D11 |
| Hoàn vốn CAC (tháng) | 3,3 tháng | Sheet 4, C12 |
| Hoàn vốn CAC (tháng), kịch bản xấu | 8,0 tháng | Sheet 4, D12 |
| NPV 24 tháng | 935,5 triệu đồng | Sheet 5, C44 |
| NPV 24 tháng, kịch bản xấu | −5.001,5 triệu đồng | Sheet 5, D44 |
| Tháng hết tiền, kịch bản xấu | Tháng 7 | Sheet 5, D47 |

*Nguồn số liệu:* Đề bài 1 · SổSạch (`docs/02-ba-de-gia-dinh.md`); giá Claude Haiku 4.5 (1 / 5 USD/1 triệu token) và tỷ giá Vietcombank `26.170 đ/USD` tra ngày `04/10/2026` (`sheet 9_Số tham khảo`). LTV tính trên **lợi nhuận gộp** (`91,0 triệu` cơ sở / `35,2 triệu` xấu); tiền mặt thấp nhất `+173,3 triệu` (cơ sở) và `−3.088,7 triệu` (xấu).

## Slide 3 · Rủi ro

- **Biến nguy hiểm nhất (`Sheet 5, B66`):** **Doanh thu bình quân giảm** — chỉ giảm 20% kéo NPV giảm **2.900,6 triệu** (xuống **−1.965,1 triệu**, hết tiền tháng 8).
- **Vì sao rất dễ xảy ra:** **64,9%** doanh thu đến từ **30%** văn phòng lớn, nhưng nhóm này đang trả **8,59 triệu/tháng = 107,4%** lương 1 nhân viên nhập liệu (`8 triệu`, tiền AI/doanh thu `32,8%`) nên có lý do rõ để mặc cả hoặc bỏ đi; nếu mất văn phòng lớn, NPV sụt **4.762,9 triệu** (xuống **−3.827,4 triệu**) và **hết tiền ngay tháng 7**.
- **Luật xử lý:** **NẾU** doanh thu bình quân dưới **3.714.000 đồng/khách/tháng** hoặc biên lợi nhuận gộp dưới **62,3%**, **TRONG** 2 tháng liên tiếp trên ít nhất **15 văn phòng**, **THÌ** dừng mở rộng bán hàng, cắt giảm **35%** chi phí cố định và thiết kế lại gói giá riêng cho văn phòng lớn. **KHÔNG THÌ** không hạ phí vượt hạn mức xuống dưới giá sàn **2.113 đồng/hoá đơn** hay mở gói không giới hạn.
- **Mức cảnh báo theo dõi hằng tuần** *(PM, Kế toán dự án & Trưởng bán hàng)*: Doanh thu bình quân `< 3,71 triệu` (đệm chỉ `−6,5%`), biên gộp `< 62,3%`, CAC `> 11,1 triệu`, khách mới tháng đầu `< 11` (mức `10,1`), chi phí cố định `> 245,4 triệu/tháng`, tỷ lệ chia đối tác `> 6,5%`.
- **Giả định cần đo trước khi đầu tư tiếp:** Tỷ lệ văn phòng lớn chấp nhận mức phí `8,59 triệu/tháng` và doanh thu bình quân thực thu hằng tháng.

## Link slide của nhóm (nếu có)

<!-- Dán link Google Slides / Canva / PDF ở chế độ ai có link cũng xem được. Không có thì để trống. -->
