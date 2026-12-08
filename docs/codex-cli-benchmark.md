# Cách tự đo tốc độ Codex CLI trước khi chọn gói

Nếu mục tiêu là sửa một lỗi trong repo, hãy đo từ lúc giao việc đến khi bài test chạy xong. Nếu chỉ muốn kiểm tra kết nối và tốc độ phản hồi API, hãy dùng một prompt ngắn trong thư mục thử nghiệm. Hai phép đo trả lời hai câu hỏi khác nhau.

## Checklist đo lại

1. Chạy `codex --version` và ghi lại phiên bản. Giữ nguyên model, mức reasoning và prompt giữa các lượt.
2. Với API streaming, ghi thời điểm gửi, thời điểm nhận được nội dung đầu tiên và thời điểm kết thúc phản hồi. Với CLI sửa bug, ghi thêm kết quả test và tổng thời gian đến lúc test xong.
3. Chạy lặp lại với cùng điều kiện. Ghi lại cả request lỗi và số mẫu. Báo trung vị cho thời gian điển hình và P90 khi muốn nhìn nhóm phản hồi chậm.
4. Khi chia sẻ kết quả, xóa API key, header xác thực và dữ liệu repo riêng tư.

## Một mẫu từ ShopAIPro

Ngày 06/12/2026, ShopAIPro chạy thử 90 request prompt ngắn với 18 ID model và 5 mức effort. Kết quả là 90/90 request đạt, trung vị hoàn tất 2,52 giây và P90 4,82 giây. Các số liệu đo đến hết phản hồi và gộp nhiều cấu hình. Khi so sánh hai cấu hình, đo lặp riêng từng cấu hình với cùng prompt.

- [Cấu hình Codex CLI với API key và chạy prompt thử](https://shopaipro.tech/docs/codex-cli?utm_source=github&utm_medium=referral&utm_campaign=codex_cli_benchmark)
- [Xem gói Codex Limit 5 giờ, giá niêm yết và tồn kho](https://shopaipro.tech/product/146?utm_source=github&utm_medium=referral&utm_campaign=codex_cli_benchmark)

Tài liệu do đội vận hành ShopAIPro công bố.
