# Nhật ký hỗ trợ AI

Ghi rõ việc AI làm, bạn làm, và bạn đã kiểm lại thế nào. Không dùng AI thì thay bảng bằng dòng `Không dùng AI trong bài này.` Xem [hướng dẫn](../docs/08-nhiem-vu-5-trinh-bay-va-nop.md#ai-log).

| Việc | AI làm gì? | Bạn làm gì? | Đã kiểm lại và sửa thế nào? |
|---|---|---|---|
| Đọc repo & NV0 | Tóm tắt cấu trúc repo, thang điểm RUBRIC và hỗ trợ điền thông tin người nộp vào README mục 1, sheet `0_Đầu vào` | Cung cấp thông tin cá nhân, chọn Đề bài 1 · SổSạch và xác nhận trạng thái `Chưa` cho 6 đầu vào | Đối chiếu lại thông tin cá nhân, mã học viên, lớp và chạy `check_setup.py`, `kiem_nop_bai.py` xác nhận qua NV0 |
| Phần A · Ba báo cáo tài chính | Giải thích phân loại 11 giao dịch theo nguyên tắc ghi nhận theo kỳ, lập số liệu 3 báo cáo Trợ Lý Xanh và nháp trả lời câu 1–4, Bài 5 | Kiểm tra logic doanh thu chưa thực hiện (180 triệu), phải thu (90 triệu), dòng tiền tháng 2 (−88 triệu) và rà soát diễn đạt | Kiểm tra 23/23 ô tự kiểm cột G báo `Đạt` (gồm `G33`, `G52`, `G71` khớp tuyệt đối) và chạy `kiem_nop_bai.py` |
| NV1–NV3 · Mô hình SổSạch | Nhập dữ liệu Đề bài 1 vào sheet 1–3 đúng đơn vị đồng/%, giữ nguyên ô công thức xanh, tổng hợp chỉ số sheet 4–5 và bảng độ nhạy | Đối chiếu từng dòng số với `docs/02-ba-de-gia-dinh.md`, phân tích cảnh báo văn phòng lớn (107,4% lương) và kịch bản xấu hết tiền tháng 7 | Chạy `tom_tat.py` và `kiem_nop_bai.py` kiểm tra không gõ đè công thức, đủ nguồn/lý do, `B18`, `B19`, `B21`, `B22` đều `Đạt` |
| NV4–NV5 · Quyết định & 3 slide | Gợi ý cấu trúc 5 câu quyết định (sheet 7) đúng khuôn NẾU–TRONG–THÌ–KHÔNG THÌ, rút gọn dung lượng dưới 450 chữ và soạn khung 3 slide | Chốt quyết định `Thử nghiệm nhỏ`, kiểm tra đủ 3 câu hỏi riêng của Đề 1, 3 phép thử NV2, kế hoạch cắt giảm và rà lại lời nói 3 phút | Chạy `kiem_nop_bai.py` xác nhận khớp 9/9 dòng bảng Slide 2, đủ 6/6 mức cảnh báo, 0 lỗi `✗` và 0 cảnh báo `!` |
