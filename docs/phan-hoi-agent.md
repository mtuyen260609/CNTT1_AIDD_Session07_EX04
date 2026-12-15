# Phản hồi của agent trong hội thoại mới

Trích kết quả lần duyệt độc lập, trước khi giao sửa. [Xem lời giao](../ai-log.md).

## 1. Điều nhóm đã chốt

Đối chiếu `ex04/docs/specs/booking-window.md` với `ex04/docs/team-answers.md`.

| Dòng bản nháp và trích dẫn | Phân loại | Đề xuất chốt theo nhóm |
|---|---|---|
| 7 – “khoảng một tháng tới” | Đổi điều đã chốt | Tối đa 14 ngày kể từ hôm nay (dòng 3). |
| 9 – “Nếu muốn, thêm màn quản trị” | Tự thêm, trái quyết định | Không làm màn quản trị (dòng 8). |
| 12 – “báo lỗi phù hợp” | Thiếu | Lời báo ghi rõ ngày xa nhất còn đặt được (dòng 7). |
| 13 – “bị hủy hoặc giữ nguyên” | Bỏ ngỏ | Giữ nguyên mọi lịch cũ, kể cả lịch vượt giới hạn (dòng 5). |
| 16 – “có thể được tính hoặc không” | Bỏ ngỏ | Tính cả ngày thứ 14 (dòng 3). |
| 18 – “kiểm ở màn Đặt phòng” | Thiếu | Máy chủ bắt buộc từ chối yêu cầu vi phạm (dòng 6). |
| 7, 12 – chưa nêu rõ hôm nay | Thiếu | Cho đặt hôm nay, từ chối ngày đã qua (dòng 4). |
| 21–22 – “trong khoảng”, “xử lý hợp lý” | Bỏ ngỏ, thiếu | Nghiệm thu cụ thể hôm qua, hôm nay, ngày +14, +15, lịch cũ, máy chủ và lời báo (dòng 3–7). |

## 2. Phần cần tự quyết

Nhóm chưa chốt các nội dung sau.

- **Dòng 8 – Tự thêm:** “hạn mức theo người; duyệt ngoại lệ”. Đề xuất giữ ngoài phạm vi, ghi rõ đây là giả định.
- **Dòng 17 – Tự thêm:** “Đổi giờ một lịch không cần kiểm giới hạn”. Đề xuất chỉ kiểm khi tạo mới hoặc đổi ngày.
- **Thiếu quy ước thời gian:** Đề xuất thống nhất múi giờ dùng để xác định hôm nay.

**Kết luận:** Bản nháp chưa đủ rõ để triển khai và nghiệm thu. Cần khôi phục các quyết định đã chốt và xác nhận riêng các giả định.
