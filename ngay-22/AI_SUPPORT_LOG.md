# Nhật ký hỗ trợ AI

Ghi rõ việc AI làm, bạn làm và bạn đã kiểm lại thế nào. Không dùng AI thì thay bảng bằng dòng `Không dùng AI trong bài này.` Xem [hướng dẫn](../docs/07-submission.md#ai-log).

Công cụ: Claude Code (Claude Opus 5.5), có công cụ tìm kiếm web và đọc trang/PDF.

| Việc | AI làm gì? | Bạn làm gì? | Đã kiểm lại và sửa thế nào? |
|---|---|---|---|
| Chọn ngành và tìm case | Gợi ý ngành Mobility và 3 case có báo cáo của cơ quan nhà nước: Uber ATG Tempe (NTSB), Tesla Autopilot EA22-002 (NHTSA), Cruise San Francisco | Đồng ý chọn Mobility; kiểm 3 case là 3 sự kiện khác nhau, cùng ngành | Cả 3 case đều có báo cáo/bài báo gốc mở được; không dùng case nào chỉ có ở bài tổng hợp |
| Đọc nguồn gốc, lấy số liệu | Tải và đọc PDF báo cáo NTSB/HAR-19/03 (lấy text bằng pdftotext) và PDF ODI Resume EA22002 của NHTSA; đọc 3 bài TechCrunch | Đối chiếu từng con số trong mục 5 với câu gốc trong nguồn | Bỏ các số chỉ xuất hiện ở kết quả tìm kiếm mà không thấy trong nguồn đã dẫn: tốc độ kéo lê "7 mph" (Cruise), "1,3 giây" (bản sơ bộ của NTSB, báo cáo cuối ghi 1,2 giây), khoản phạt 500.000 USD của Bộ Tư pháp (trang DOJ không đọc được). Trang báo chí NHTSA về Cruise trả lỗi 403 nên dùng bài TechCrunch có dẫn lại nội dung lệnh phạt |
| Viết nháp Brief Case, Harm Map, Snapshot, bảng của bàn | Viết nháp các bảng theo khung đề, gắn [n] cho từng số liệu | Đọc lại, sửa chỗ quá tay | Bỏ câu không có nguồn (ví dụ "nhân viên cứu hộ bị đâm" ở case Tesla thuộc một cuộc điều tra khác). Severity case 3, Probability/Frequency case 1–2 ghi "Chưa đủ dữ liệu để đánh giá" thay vì đoán |
| Kiểm hình thức | Chạy `scripts/kiem_nop_bai.py` | Đọc các dòng cảnh báo `!` | Script in "Sẵn sàng nộp"; các dòng `!` là 2/4 trường "Chưa đủ dữ liệu" mỗi case (đã giải thích ở trường 11); phần 6 có đủ 2 ngành của bàn 10 |
| Bảng tổng hợp của bàn | Ghép dòng ngành của tôi với thông tin bạn cùng bàn Vũ Đình Đăng (Giáo dục, case Ofqual A-level 2020) do tôi cung cấp, nháp 4 kết luận phần B | Cung cấp ngành, mức high stakes, harm lens, layer, guardrail của Đăng; đọc lại kết luận | Chỉ dùng thông tin Đăng đã ghi, không thêm số liệu nào cho case Ofqual; giữ nhãn "giả thuyết" cho layer của case Ofqual |
