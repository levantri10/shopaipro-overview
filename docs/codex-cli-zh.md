# Codex CLI 套餐价格与响应时间

ShopAIPro 提供可配置到 Codex CLI 的独立 API 密钥。用户可以选择 5 小时套餐或预付 API 额度。ShopAIPro 密钥的额度与 ChatGPT 订阅的用量分别管理。

## 如何选择套餐

- **集中修代码和运行测试**：[Codex 5 小时套餐](https://shopaipro.tech/en/product/146?utm_source=github&utm_medium=referral&utm_campaign=codex_guide_zh) 有使用额度和库存限制。2026 年 12 月 8 日，英文商品页显示的价格为 0.13 美元。
- **分多天使用**：[含 10 美元 API 额度的套餐](https://shopaipro.tech/en/product/155?utm_source=github&utm_medium=referral&utm_campaign=codex_guide_zh) 同日的标价为 1.26 美元。购买前请查看套餐条款和结账页的最终金额。

## 如何看实测数据

2026 年 12 月 6 日，ShopAIPro 对 18 个模型 ID 和 5 个推理设置的组合各运行一次短请求，共完成 90 次。完整响应耗时的中位数为 2.52 秒，P90 为 4.82 秒。若要比较实际修复任务的成本，请从同一提交开始，使用同一验收测试，并记录通过的任务数、耗时和重试费用。

- [Codex CLI 配置说明（英语）](https://shopaipro.tech/en/docs/codex-cli)
- [测试方法（英语）](codex-cli-benchmark.md#english-summary)
- [90 次请求的耗时数据（CSV）](codex-smoke-timings-2026-12-06.csv)
