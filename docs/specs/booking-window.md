# Giới hạn đặt phòng trước

## Vấn đề

Có người giữ chỗ trước cả quý rồi không dùng.

## Phạm vi

Áp dụng giới hạn 14 ngày cho các yêu cầu đặt phòng mới. Không làm màn quản trị.

## Hành vi

Gọi **D** là hôm nay. Theo [quy ước của bài làm](../../ai-log.md), máy chủ lấy ngày theo giờ Việt Nam (UTC+7) khi nhận yêu cầu.

Máy chủ kiểm tra ngày đặt phòng trước khi lưu, kể cả khi người dùng gửi yêu cầu trực tiếp đến máy chủ. Người dùng được đặt phòng từ **D đến D+14**, tính cả hai ngày này.

Nếu ngày đặt đã qua hoặc sau D+14, máy chủ từ chối yêu cầu và không lưu lịch. Lời báo cho người đặt phải ghi rõ ngày xa nhất còn đặt được (D+14). Khi đặt qua web, người dùng thấy ngày này trên màn hình.

## Trường hợp biên

- D−1 đã qua nên không được đặt. D là ngày sớm nhất được đặt.
- D+14 vẫn được đặt. D+15 là ngày đầu tiên vượt giới hạn.
- Giữ nguyên mọi lịch đã đặt từ trước, kể cả lịch sau D+14.

## Tiêu chí nghiệm thu

Giả sử **D là 15/12/2026**. Ngày xa nhất còn đặt được là **29/12/2026**. Các yêu cầu đặt mới đều thỏa mãn những điều kiện khác.

| Trường hợp | Ngày đặt phòng | Kết quả mong đợi |
| --- | --- | --- |
| D−1 | 14/12/2026 | Từ chối, không lưu lịch. Màn hình báo “Ngày này đã qua. Bạn có thể đặt đến hết 29/12/2026.” |
| D | 15/12/2026 | Đặt thành công và lưu lịch. |
| D+7 | 22/12/2026 | Đặt thành công và lưu lịch. |
| D+14 | 29/12/2026 | Đặt thành công và lưu lịch. |
| D+15 | 30/12/2026 | Từ chối, không lưu lịch. Màn hình báo “Bạn chỉ có thể đặt đến hết 29/12/2026.” |
| Gửi thẳng đến máy chủ | 14/12/2026 và 30/12/2026 | Máy chủ từ chối từng yêu cầu, không lưu lịch và báo ngày cuối là 29/12/2026. |
| Lịch cũ vượt giới hạn | 30/12/2026 | Lịch vẫn tồn tại và giữ nguyên mọi thông tin. |

Hai lời báo trên minh họa cách diễn đạt. Khi nghiệm thu, kiểm tra ngày cuối hiển thị cho người đặt.
