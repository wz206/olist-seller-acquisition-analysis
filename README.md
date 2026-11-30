# Olist 商家获客漏斗分析

**用 SQL + Python 分析巴西电商平台 Olist 的商家获客漏斗：获客渠道 → 商家签约 → 签约后销售。**

🔗 **完整分析（Kaggle Notebook）**：https://www.kaggle.com/code/wantingzhao123/olist-seller-acquisition-analysis

## 项目摘要

Olist 销售团队想知道：从哪些渠道获得的潜在商家更容易签约，并在签约后真正卖出商品？我用 SQL 关联了线索、签约、订单商品、订单 4 张表（8,000 条抽样线索、842 位签约商家），定义了 30 天签约率和 30 天有效首单率两个漏斗指标，并处理了观察窗口不一致、一单多件、订单数据尾部中断等口径问题，用 95% 置信区间判断差异是否可靠。

分析发现：渠道主要影响**能不能签约**。social（3.6%）和 email（2.8%）的签约率显著低于整体的 8.9%，而签约率最高的线索（15.7%）来源未被追踪。签约后，只有 16.9% 的商家在 30 天内开单，各渠道之间没有显著差异；真正拉开差距的是**商家类型**：线上大卖家的首单率为 35.4%，纯线下商家只有 5.4%。

## 主要建议
1. **补全渠道追踪**：占 25% 签约量的 unknown 线索签约率最高，需要先识别来源，再评估渠道投入。
2. **复盘 social / email 线索的跟进流程**：结合销售跟进记录，排查签约率低的原因。
3. **对线下和工厂类新签商家试点入驻陪跑**：通过上架辅导、首单激励等方式提升首单率，并用对照组验证效果。

## 图表

![各渠道线索数](fig1_mqls_by_channel.png)
![各渠道 30 天签约率](fig2_sign_rate.png)
![各渠道 30 天有效首单率](fig3_first_order_rate.png)

## 工具与方法
- **SQL（SQLite）**：多表关联（LEFT JOIN）、CTE、窗口函数（ROW_NUMBER）
- **Python**：pandas 数据处理，matplotlib 可视化
- **统计**：Wilson 95% 置信区间；用 SQL 和 pandas 交叉验证关键结果

## 局限
数据为历史抽样数据；没有渠道成本数据，因此不评估 ROI；部分渠道样本较小，结论以置信区间为准。

## 数据来源
- [Marketing Funnel by Olist](https://www.kaggle.com/datasets/olistbr/marketing-funnel-olist)
- [Brazilian E-Commerce Public Dataset by Olist](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce)
