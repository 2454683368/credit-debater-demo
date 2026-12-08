# 工银智审 Credit-Debater · 在线演示（DEMO）

**科技企业信贷风控与财报辅助审查多智能体原型** 的离线展示版（工行杯金融科技创新竞赛提交原型）。

🔗 在线体验：https://zealous-flower-091618b00.4.azurestaticapps.net

[![界面截图](docs/screenshot.png)](https://zealous-flower-091618b00.4.azurestaticapps.net)

## 这是什么
科创企业的财报、税票与授信资料分散，人工复核容易遗漏。工银智审设计了七节点审查链路：
案卷解析 → 风险预警 → 客户经理 Agent 与风控 Agent 正反质询 → 事实核查 → 偿债压力测试 → 模拟授信建议 → 人工复核签署。

- **多智能体辩论 + 规则兜底**：FactChecker 与 12 项编号风险规则校验财务数值与证据。
- **压力情景**：三种偿债压力情景测算 DSCR。
- **人在回路**：内置人工复核签署位，结论仅作辅助参考。

## 关于本演示
- 3 套**构造案卷**（非真实企业数据），静态结果回放，全程标注“构造案例 / 离线展示 / 非正式审批”。
- 零后端、零 API Key。
- 完整版技术栈：LangGraph · FastAPI · SQLite。

作者：鲍相宇（Xiangyu Bao）· 2026
