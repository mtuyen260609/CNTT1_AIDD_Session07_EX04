# Bảng chỗ hở trước khi nhờ agent duyệt

Đối chiếu [bản nháp](docs/booking-window-goc.md) với [sáu câu trả lời của nhóm](docs/team-answers.md). Số dòng tính theo bản nháp. Gọi D là hôm nay, D+14 là ngày cách hôm nay 14 ngày.

| STT | Câu trong spec | Loại | Chốt lại thế nào |
|---|---|---|---|
| 1 | Dòng 7 · “chỉ cho đặt trong khoảng một tháng tới” | Đổi điều đã chốt | Cho đặt từ D đến hết D+14. Một tháng có thể cho lọt cả D+15. |
| 2 | Dòng 8 · “hạn mức theo người” và “duyệt ngoại lệ” | Tự thêm | Bỏ cả hai ý. Nhóm chưa bàn về hạn mức cá nhân hay duyệt ngoại lệ. |
| 3 | Dòng 9 · “Nếu muốn, thêm màn quản trị để đổi số ngày.” | Đổi điều đã chốt | Ghi rõ không làm màn quản trị. Nhóm đã loại hẳn lựa chọn này. |
| 4 | Dòng 12 · “ngày quá xa hoặc ngày đã qua” | Thiếu | Ghi rõ được đặt hôm nay. Giữ quy tắc từ chối ngày đã qua. |
| 5 | Dòng 12 · “báo lỗi phù hợp” | Thiếu | Lời báo phải ghi ngày xa nhất còn đặt được bằng ngày cụ thể, chẳng hạn 29/12/2026 nếu D là 15/12/2026. |
| 6 | Dòng 13 · “sẽ bị hủy hoặc giữ nguyên” | Bỏ ngỏ | Giữ nguyên mọi lịch đã đặt trước đó, kể cả lịch sau D+14. |
| 7 | Dòng 16 · “có thể được tính hoặc không” | Bỏ ngỏ | Tính cả D+14. D+15 là ngày đầu tiên vượt hạn. |
| 8 | Dòng 17 · “Đổi giờ một lịch không cần kiểm giới hạn vì ngày không đổi.” | Tự thêm | Bỏ câu miễn kiểm tra. Việc giữ lịch cũ chưa quyết định cách xử lý yêu cầu đổi giờ. |
| 9 | Dòng 18 · “Giới hạn được kiểm ở màn Đặt phòng.” | Thiếu | Máy chủ phải từ chối yêu cầu ngoài khoảng, kể cả khi gửi trực tiếp. Không tạo lịch khi từ chối. |
| 10 | Dòng 21 · “Đặt một ngày trong khoảng cho phép thì thành công.” | Thiếu | Kiểm riêng hôm nay, một ngày ở giữa và đúng ngày thứ 14 với các điều kiện khác hợp lệ. |
| 11 | Dòng 22 · “Đặt một ngày quá xa thì hệ thống xử lý hợp lý.” | Bỏ ngỏ | Nêu kết quả cho D+15 và D−1, gồm từ chối tại máy chủ, không lưu và báo ngày cuối. Kiểm riêng việc giữ lịch cũ vượt hạn. |

Các dòng 10 và 11 xét cách nghiệm thu. Một lần đặt thành công ở giữa khoảng vẫn có thể che mất lỗi ở hai đầu.
