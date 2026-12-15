# Bài 04 · Duyệt spec giới hạn đặt phòng trước

Nếu hôm nay là **15/12/2026**, người dùng được đặt đến hết **29/12/2026**. Với ngày 30/12/2026, máy chủ từ chối yêu cầu đặt mới và giữ nguyên lịch đã có. Hai trường hợp này giúp kiểm tra ngay phần dễ hiểu sai nhất của bản nháp.

**[Đọc spec đã sửa](docs/specs/booking-window.md)** · [Bảng 11 chỗ hở](bang-cho-ho.md) · [Nhật ký giao việc](ai-log.md)

## Đối chiếu với lần duyệt độc lập

Bảng ban đầu được lập từ [bản nháp](docs/booking-window-goc.md) và [biên bản hỏi đáp](docs/team-answers.md). Sau đó, agent đọc riêng hai tệp gốc trong hội thoại mới. [Xem phản hồi của agent](docs/phan-hoi-agent.md).

| Kết quả | Nhận xét và quyết định |
|---|---|
| Tìm thêm | Agent hỏi nên lấy “hôm nay” theo múi giờ nào. Bài làm chọn giờ Việt Nam tại thời điểm máy chủ nhận yêu cầu để mọi thiết bị dùng chung mốc ngày. |
| Bỏ sót | Lượt duyệt chưa đề xuất kiểm một ngày ở giữa khoảng như mục 10 của bảng ban đầu. Giữ ca D+7 để phát hiện trường hợp hệ thống chỉ nhận đúng hai đầu mốc. |
| Phân loại khác | Ở dòng 9, agent xếp màn quản trị vào “tự thêm” và cũng nhận ra mâu thuẫn. Bảng chọn “đổi điều đã chốt” vì nhóm đã nói rõ không làm. |
| Đề xuất vượt phạm vi | Agent gợi ý kiểm cả khi đổi ngày. Nhóm chỉ xác nhận lịch cũ được giữ nguyên. Bản sửa bỏ quy tắc sửa lịch và hai ý không có căn cứ ở dòng 8. |

## Đọc lại phần thay đổi

| Điều đã chốt trong biên bản | Kết quả đối chiếu bản sửa |
|---|---|
| Dòng 3 · Tối đa 14 ngày, tính cả ngày cuối | Mục Trường hợp biên cho phép D+14 và từ chối D+15. |
| Dòng 4 · Hôm nay được đặt, ngày đã qua bị từ chối | Hai ca 15/12 và 14/12 có kết quả khác nhau. |
| Dòng 5 · Giữ lịch cũ | Lịch 30/12 đã có vẫn giữ nguyên mọi thông tin. |
| Dòng 6 · Máy chủ phải từ chối | Gửi thẳng từng yêu cầu cho 14/12 và 30/12 đều bị từ chối, không tạo lịch. |
| Dòng 7 · Lời báo ghi ngày xa nhất | Cả hai ví dụ báo lỗi trên màn hình đều nêu 29/12/2026. |
| Dòng 8 · Không làm màn quản trị | Mục Phạm vi loại bỏ lựa chọn thêm màn quản trị. |

Đây là kết quả rà soát tài liệu. Các ca nghiệm thu mô tả hành vi mong đợi của ứng dụng.

## Ảnh minh chứng

Ảnh chụp bản xem trước Markdown của [bảng ban đầu](evidence/01-bang-cho-ho.png), [trích phản hồi agent](evidence/02-phan-hoi-agent.png), [spec đã sửa](evidence/03-spec-da-sua.png) và [nhật ký giao việc](evidence/04-ai-log.png).
