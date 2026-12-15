# Nhật ký giao việc

**CNTT1 · AIDD · Session 07 · Bài 04**

[Bảng đối chiếu ban đầu](bang-cho-ho.md) được lập trước khi mở hội thoại mới. Agent duyệt độc lập chỉ nhận đường dẫn đến hai tài liệu gốc.

## 1. Lời giao đã dùng

| Lần | Lời giao (chép nguyên văn) | Agent trả về gì | Bạn kiểm thế nào |
|---|---|---|---|
| 1 | Hãy duyệt độc lập bản nháp ex04/docs/specs/booking-window.md theo ex04/docs/team-answers.md. Chỉ đọc hai tệp này. Trích câu, ghi số dòng, phân loại bỏ ngỏ, tự thêm, đổi điều đã chốt hoặc thiếu và đề xuất cách chốt. Tách rõ điều nhóm đã chốt với phần cần tự quyết. Trả lời ngắn gọn bằng tiếng Việt trong hội thoại này. Chưa sửa tệp, không viết code. | [Agent phát hiện thêm vấn đề múi giờ](docs/phan-hoi-agent.md) và đề nghị kiểm cả khi đổi ngày. | Đối chiếu từng nhận xét với bảng 11 mục và sáu câu trả lời của nhóm. Dòng 5 chỉ nói về việc giữ lịch cũ. |
| 2 | Viết bản sửa vào CNTT1_AIDD_Session07_Ex04/docs/specs/booking-window.md bằng apply_patch. Chỉ sửa tệp này, giữ năm mục và sáu quyết định của nhóm. Bỏ các ý về hạn mức cá nhân, duyệt ngoại lệ và đổi giờ. Gọi D là hôm nay, dẫn đến ../../ai-log.md cho quy ước xác định D. Minh họa D là 15/12/2026, kiểm D−1, D, D+7, D+14, D+15, gửi thẳng máy chủ và lịch cũ vượt hạn. Nêu rõ khi từ chối thì không lưu, lời báo ghi ngày xa nhất. Chỉ viết tài liệu tiếng Việt, không viết code. Báo lại tệp đã sửa. | Agent viết [spec](docs/specs/booking-window.md) gồm năm mục và bảy dòng nghiệm thu. | Đọc phần thay đổi so với bản gốc. Làm rõ lời báo trên màn hình, ghi quy ước D ngay trong spec và bổ sung ngày đã qua vào ca gửi thẳng máy chủ. |

## 2. Quyết định đã chốt

| Tình huống | Bạn chọn | Lý do |
|---|---|---|
| Nhóm đã chốt sáu ý | Giữ cả hai đầu D và D+14, từ chối ngày quá khứ và ngày vượt hạn tại máy chủ, báo ngày cuối, giữ lịch cũ, không làm màn quản trị. | [Biên bản](docs/team-answers.md) là căn cứ để sửa bản nháp. |
| Nhóm chưa quy định cách xác định hôm nay | Lấy ngày theo giờ Việt Nam (UTC+7) lúc máy chủ nhận yêu cầu. | Hai người gửi cùng lúc từ thiết bị có múi giờ khác nhau sẽ có cùng hạn cuối. Đây là quy ước tự chọn cho bài. |
| Nhóm chưa quy định câu chữ | Dùng ngày/tháng/năm trong ví dụ và nêu ngày cuối cho cả hai lỗi. | Ngày cụ thể giúp người đặt chọn lại mà không phải tự cộng 14 ngày. |
| Đổi giờ, đổi ngày, hạn mức cá nhân và duyệt ngoại lệ | Bỏ các quy tắc này khỏi spec đặt mới. | Không có căn cứ để quyết định cách sửa lịch hoặc đặt ra ngoại lệ. |

## 3. Một chỗ agent làm lệch, làm thiếu hoặc tự đoán

- **Tự đoán** — Agent đề xuất “chỉ kiểm khi tạo mới hoặc đổi ngày”. Đề xuất này ngầm miễn kiểm tra khi chỉ đổi giờ và thêm quy tắc khi đổi ngày.
- **Cách phát hiện** — So lại dòng 17 của bản nháp với dòng 5 của biên bản. Cam kết giữ một lịch đã có chỉ cho biết điều gì xảy ra khi áp dụng giới hạn mới. Nhóm chưa nói cách xử lý yêu cầu sửa lịch.
- **Xử lý và kiểm lại** — Bỏ đề xuất. Đọc lại phần Phạm vi, Hành vi và bảng nghiệm thu. Cùng là 30/12/2026, yêu cầu đặt mới bị từ chối còn lịch có sẵn vẫn nguyên vẹn nếu hôm nay là 15/12/2026.
