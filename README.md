# OSD Agent 協作決策模型
**v0.2.1 · 2026-12-02｜知識圖卡與協作決策任務卡**

當三個 Agent 都交了稿，誰負責合併？這套教材協助企業團隊與講師從工作關係出發，決定單一 Agent 能否完成、哪些工作值得接力或分工，以及何時用工作流處理例外。

## 從一件真實工作開始

1. [閱讀十張知識圖卡（PDF）](assets/OSD-cards.pdf)。第 05 頁比較成本，第 06 頁初選架構，第 07 頁示範把判斷寫成規則。
2. [打開協作決策任務卡（PNG）](assets/OSD-decision-card.png)，或複製[可填寫的文字版](docs/OSD-Agent-Decision-Card.md)。填入目標、資料與權限、期限與預算、驗收人與證據。
3. 將填好的卡交給 Agent，請它先評估單一 Agent，再解釋每項分工的必要性。交付物是一張決策單，由人決定採用哪個方案或調整分工。

![OSD 協作決策任務卡](assets/OSD-decision-card.png)

## 十張知識圖卡

| 頁碼 | 主題 |
|---|---|
| 01 | [AI 模型越強、Agent 越多，效率就越高嗎？](assets/cards/OSD-01.png) |
| 02 | [會思考的負責規劃，會做事的負責執行](assets/cards/OSD-02.png) |
| 03 | [任務可以拆分，就讓 Agent 分工協作](assets/cards/OSD-03.png) |
| 04 | [成功的工作流程，不應該每次重新設計](assets/cards/OSD-04.png) |
| 05 | [Agent 越多，不代表成本越低](assets/cards/OSD-05.png) |
| 06 | [如何選擇正確的 Agent 協作架構？](assets/cards/OSD-06.png) |
| 07 | [如何讓 Agent 自主選擇協作架構？](assets/cards/OSD-07.png) |
| 08 | [三個實測案例，如何進行決策判斷？](assets/cards/OSD-08.png) |
| 09 | [從視覺代理工程，走向自主協作決策](assets/cards/OSD-09.png) |
| 10 | [未來的競爭力，不只是使用 AI，而是管理 AI](assets/cards/OSD-10.png) |

<p align="center">
  <img src="assets/cards/OSD-01.png" alt="01 AI 模型越強、Agent 越多，效率就越高嗎？" width="49%">
  <img src="assets/cards/OSD-02.png" alt="02 會思考的負責規劃，會做事的負責執行" width="49%">
</p>

<p align="center">
  <img src="assets/cards/OSD-03.png" alt="03 任務可以拆分，就讓 Agent 分工協作" width="49%">
  <img src="assets/cards/OSD-04.png" alt="04 成功的工作流程，不應該每次重新設計" width="49%">
</p>

<p align="center">
  <img src="assets/cards/OSD-05.png" alt="05 Agent 越多，不代表成本越低" width="49%">
  <img src="assets/cards/OSD-06.png" alt="06 如何選擇正確的 Agent 協作架構？" width="49%">
</p>

<p align="center">
  <img src="assets/cards/OSD-07.png" alt="07 如何讓 Agent 自主選擇協作架構？" width="49%">
  <img src="assets/cards/OSD-08.png" alt="08 三個實測案例，如何進行決策判斷？" width="49%">
</p>

<p align="center">
  <img src="assets/cards/OSD-09.png" alt="09 從視覺代理工程，走向自主協作決策" width="49%">
  <img src="assets/cards/OSD-10.png" alt="10 未來的競爭力，不只是使用 AI，而是管理 AI" width="49%">
</p>

## 教學與驗收

[判斷指南與課堂練習](docs/method.md)說明三種機制。[每週校稿決策單](examples/proofreading.md)示範如何寫下選型依據、交接物與退回條件；[雙人解說影片](examples/video.md)延伸到製片交接。讀者能從任務條件推回選型理由，並指出誰驗收哪一份成果，即可完成練習。這是可直接閱讀及填寫的教材，無須安裝程式。

## VAE 系列專案

| Repository | 核心定位 | 解決問題 |
|---|---|---|
| [ai-to-agent-vae](https://github.com/draiagent/ai-to-agent-vae) | VAE 核心方法論 | 如何設計 Agent 工程？ |
| [ai-to-agent-vae-framework](https://github.com/draiagent/ai-to-agent-vae-framework) | VAE 通用工程框架 | 如何建立完整工程架構？ |
| [ai-to-agent-vae-hybrid](https://github.com/draiagent/ai-to-agent-vae-hybrid) | VAE 混合式協作工程 | 如何實現雲地互補與資源配置？ |
| [ai-to-agent-osd](https://github.com/draiagent/ai-to-agent-osd) | 多 Agent 協作決策模型 | 如何選擇協作模式？ |
| [ai-to-agent-re-agent](https://github.com/draiagent/ai-to-agent-re-agent) | 工作流程拆解與重組 | 如何優化現有工作流程？ |
| [ai-to-agent-output-review](https://github.com/draiagent/ai-to-agent-output-review) | 獨立驗收與品質管理 | 如何確保交付成果符合需求？ |
| [ai-to-agent-vae-playbook](https://github.com/draiagent/ai-to-agent-vae-playbook) | VAE 專案啟動手冊 | 如何啟動專案，並把經驗留給下次？ |
| [ai-to-agent-van](https://github.com/draiagent/ai-to-agent-van) | Agent 公司治理網路 | 一人公司如何用一支手機交辦、追蹤並驗收各部門的工作？ |

## 版本與使用條款

[更新紀錄](CHANGELOG.md) · [發布說明與 GitHub About](docs/release.md) · [參與修訂](CONTRIBUTING.md) · [授權（保留所有權利）](LICENSE)

AI Coach 益力康陳董 x CGM Coach 血糖教練 | 2026 AI to Agent | 2027 AI to AGI Agent
