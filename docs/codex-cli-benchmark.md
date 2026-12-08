# Cách tự đo tốc độ Codex CLI trước khi chọn gói

Nếu mục tiêu là sửa một lỗi trong repo, hãy đo từ lúc giao việc đến khi bài test chạy xong. Nếu chỉ muốn kiểm tra kết nối và tốc độ phản hồi API, hãy dùng một prompt ngắn trong thư mục thử nghiệm. Hai phép đo trả lời hai câu hỏi khác nhau.

## Checklist đo lại

1. Chạy `codex --version` và ghi lại phiên bản. Giữ nguyên model, mức reasoning và prompt giữa các lượt.
2. Với API streaming, ghi thời điểm gửi, thời điểm nhận được nội dung đầu tiên và thời điểm kết thúc phản hồi. Với CLI sửa bug, ghi thêm kết quả test và tổng thời gian đến lúc test xong.
3. Chạy lặp lại với cùng điều kiện. Ghi lại cả request lỗi và số mẫu. Báo trung vị cho thời gian điển hình và P90 khi muốn nhìn nhóm phản hồi chậm.
4. Khi chia sẻ kết quả, xóa API key, header xác thực và dữ liệu repo riêng tư.

## Mẫu ghi kết quả

| Cấu hình | Lượt | Tới nội dung đầu tiên (ms) | Tới hết phản hồi (ms) | Tới khi test chạy xong (s) | Kết quả |
| --- | ---: | ---: | ---: | ---: | --- |
| A | 1 | | | | |
| B | 1 | | | | |

Điền từng lượt vào bảng. Với lỗi hoặc timeout, ghi trạng thái ở cột Kết quả và báo riêng tỷ lệ lỗi cùng số mẫu. Khi so hai cấu hình, báo số mẫu và trung vị của từng cấu hình. Nếu chỉ có vài lượt, xem cả các số đo thô trước khi kết luận về đuôi chậm.

## Một mẫu từ ShopAIPro

Ngày 06/12/2026, ShopAIPro chạy thử 90 request prompt ngắn với 18 ID model và 5 mức effort. Kết quả là 90/90 request đạt, trung vị hoàn tất 2,52 giây và P90 4,82 giây. Các số liệu đo đến hết phản hồi và gộp nhiều cấu hình. Khi so sánh hai cấu hình, đo lặp riêng từng cấu hình với cùng prompt.

- [Cấu hình Codex CLI với API key và chạy prompt thử](https://shopaipro.tech/docs/codex-cli?utm_source=github&utm_medium=referral&utm_campaign=codex_cli_benchmark)
- [Xem gói Codex Limit 5 giờ, giá niêm yết và tồn kho](https://shopaipro.tech/product/146?utm_source=github&utm_medium=referral&utm_campaign=codex_cli_benchmark)

## Chọn gói theo cách dùng

- Nếu muốn thử Codex trên một tác vụ nhỏ trong một phiên, xem thời hạn, model hỗ trợ và tồn kho của gói Limit 5 giờ trước khi mua.
- Nếu cần dùng qua nhiều phiên, xem gói credit và kiểm tra cách tính phí theo model. Khi ước tính chi phí, cộng token đầu vào, đầu ra và cache theo bảng giá, rồi đối chiếu với giá mua credit của gói.
- Giá niêm yết ngày 08/12/2026 là 3.500 ₫ cho một gói Limit 5 giờ và 32.930 ₫ cho gói Codex API 10 USD credit. Chín gói Limit có giá 31.500 ₫, mười gói là 35.000 ₫. Phép tính so sánh số tiền trả trước. Để so lượng công việc có thể làm, hãy đo mức dùng trên cùng tác vụ và kiểm tra hạn mức của từng gói. [Xem giá và tồn kho Limit](https://shopaipro.tech/product/146?utm_source=github&utm_medium=referral&utm_campaign=codex_cli_benchmark_pricing) · [Xem gói 10 USD credit](https://shopaipro.tech/product/155?utm_source=github&utm_medium=referral&utm_campaign=codex_cli_benchmark_pricing)
- Với cả hai loại, chạy thử trên một tác vụ đại diện và ghi lại thời gian hoàn tất, số lần thử lại và mức sử dụng nếu có. Những con số này hữu ích hơn thời gian của một prompt ngắn khi chọn gói cho công việc hằng ngày.


Tài liệu do đội vận hành ShopAIPro công bố.

## English summary

Test API latency and end-to-end coding time separately. For a short streaming request, record time to first content and time to completion. For a repo task, also record whether the agent ran the right tests and how long the tests took to finish. Repeat with the same model, reasoning level, input and output limit before comparing configurations.

A ShopAIPro smoke test on December 6, 2026 passed 90 of 90 short requests across 18 model IDs and five reasoning levels. Median completion time was 2.52 seconds and P90 was 4.82 seconds. These numbers pool different configurations and measure the complete response. They do not measure time to first content or predict how long a repository task takes.

![Codex API median and P90 completion time for each reasoning setting](assets/codex-api-response-times.png)

| Reasoning setting | Passed | Median completion | P90 completion |
| --- | ---: | ---: | ---: |
| low | 18/18 | 2.53 s | 4.46 s |
| medium | 18/18 | 3.28 s | 5.49 s |
| high | 18/18 | 2.20 s | 3.01 s |
| xhigh | 18/18 | 2.61 s | 5.17 s |
| max | 18/18 | 2.47 s | 5.95 s |

[Download the 90 timing samples](codex-smoke-timings-2026-12-06.csv). P90 uses the nearest-rank method. Each row combines one short request per model ID. Compare repeated runs on the same model before drawing conclusions about reasoning settings.

The Vietnamese storefront displays prices in VND and the English storefront displays USD equivalents. The five-hour package is a paid plan. If you select PayPal, verify the final USD charge at checkout.

### Measure cost per completed task

Choose a small task with a reproducible check, such as fixing a failing unit test. Keep the starting commit, model and reasoning level constant. For each attempt, record elapsed wall-clock time, credit used and whether the check passed. Include failed attempts and retries in the total. Divide total spend by the number of tasks that passed. For a time-limited plan, record how many tasks passed before the access window or quota ran out. If no tasks passed, report the spend and zero completions.

[Compare five-hour access and prepaid credit on the same task](https://kizetech.me/en/blog/codex-5-hour-vs-api-credit) with the KizeTech guide.

### Does a ShopAIPro plan reset a ChatGPT limit?

ShopAIPro plans use a separate API key configured in Codex CLI. Your ChatGPT subscription and its usage allowance are managed in your ChatGPT account. Choose the ShopAIPro access window or prepaid credit based on how you plan to use that separate API key.

### Choose a plan by how you work

- **One coding session:** Codex Limit gives a five-hour access window, subject to the plan quota and live inventory. The English product page displayed **US$0.13** on December 8, 2026.
- **Usage spread across sessions:** the package with **10 USD of API credit** displayed a purchase price of **US$1.26** on the same date. Check [input and output prices by model](https://shopaipro.tech/en/pricing?utm_source=github&utm_medium=referral&utm_campaign=codex_cli_benchmark_en) and the package conditions before buying.
- Compare the amount you pay separately from the workload you can run. The latency test above did not measure either plan's usable token budget.

[English Codex CLI setup](https://shopaipro.tech/en/docs/codex-cli) · [Codex Limit 5-hour paid package](https://shopaipro.tech/en/product/146?utm_source=github&utm_medium=referral&utm_campaign=codex_cli_benchmark_en) · [Codex API 10 USD credit package](https://shopaipro.tech/en/product/155?utm_source=github&utm_medium=referral&utm_campaign=codex_cli_benchmark_en)
