# AI 智能業務助理（AI BA Agent）

## Architecture Canvas 1：項目概覽（Overview）

| Section | Content |
| --- | --- |
| WHAT：目標（Goals） | 建立一個專為 Business Analyst / IT 專案團隊 而設嘅 AI 工具，能夠將 會議錄音、電郵、文件 自動轉化為 結構化會議紀錄、業務需求（BRD / URS）、合約及條款初稿，並支援 版本控制、審批流程及可搜尋知識庫（RAG）。 |
| WHAT：使用者／目標對象（Users / Target Audiences） | Business Analyst / IT BA（需求分析、文件撰寫）<br>Project Manager / Scrum Master（跟進事項、風險、進度）<br>Technical Lead / Architect（NFR、系統影響分析）<br>Business Owner / Stakeholder（需求確認及簽批）<br>Compliance / Legal（合約、條款及風險審查）<br>IT 同事（透過 Chatbot 查詢項目知識） |
| WHY：商業價值／ROI（Value） | 節省時間：減少 BA 整理文件及跟進溝通時間約 40–60%。<br>一致性與質素：透過標準模板及 AI 分類，減少需求遺漏及理解偏差。<br>管治與審計：內建版本、審批及 audit log。<br>知識保留：將項目決策、假設及討論集中儲存，避免人員流失造成知識斷層。 |
| HOW：整體策略（Strategy） | 以 MVP 方式逐步落地：<br>第一階段集中「會議／電郵 → 需求整理 → URS/BRD 草稿 → 版本及審批」。<br>第二階段再擴展至 RAG Chatbot、合約／條款審查及成本分析。<br>所有法律、金額及高風險內容必須加入 Human-in-the-loop。 |

## Architecture Canvas 2：技術與實作（Implementation）

| Section | Content |
| --- | --- |
| HOW：技術架構（Technologies） | Workflow 編排：n8n（無代碼流程、審批、人手介入）<br>語音轉文字（STT）：Whisper / Deepgram / Azure Speech（會議錄音）<br>LLM 存取：OpenRouter / DeepSeek（摘要、需求抽取、文件生成）<br>RAG 向量庫：Qdrant / pgvector（以 Project 為單位）<br>文件儲存：Google Drive / SharePoint / S3<br>項目追蹤：Excel / Google Sheets（簡化版 Jira）<br>通知：Email / Telegram |
| 核心流程（Core Workflows） | 1️⃣ 會議錄音／電郵／文件輸入<br>2️⃣ 文字清洗及結構化抽取（Minutes / Action / Requirement）<br>3️⃣ 人工確認（Human-in-loop）<br>4️⃣ 知識寫入 RAG（按 Project 分類）<br>5️⃣ 自動生成 BRD / URS / 合約草稿（模板化）<br>6️⃣ 版本比較及變更紀錄<br>7️⃣ 審批流程（可配置）<br>8️⃣ 發佈文件 + 更新 backlog + 提醒<br>9️⃣ Chatbot 以項目知識作查詢 |
| 主要資料物件（Data Objects） | Project（項目設定、審批流程、模板）<br>Source Record（會議、電郵、文件來源）<br>Requirement Item（分類、優先次序、證據）<br>Document Version（版本、差異摘要、狀態）<br>Approval Record（審批人、時間、結果）<br>Backlog Item（Epic / Story / Task）<br>Contract Clause（風險標記、建議修改） |
| 風險（Risks） | 成本風險：文件過長導致 token 成本高（需分段、摘要先行）。<br>準確性風險：LLM 幻覺（需 evidence 引用 + 人工確認）。<br>私隱與合規：涉及 PII 及合約內容（需遮罩、權限控制、保留政策）。<br>用戶接受度：BA 未必即時信任 AI（定位為「草稿助手」）。 |
| 管控與保護措施（Guardrails） | 以 Project 作檢索邊界；<br>高風險章節必須人工批核；<br>所有輸出附原文證據；<br>完整 audit log；<br>token budget 及長度限制；<br>資料不足時自動產生「待確認問題清單」。 |
| 替代方案（Alternatives） | 如 n8n 功能不足，可將核心 AI 邏輯遷移至 Python / Node.js 微服務，n8n 保留作流程編排。<br>如 LLM 成本過高，可「抽取用平模型、最終文件用高階模型」。<br>如 RAG 效果不足，可加強結構化欄位及檢索條件。 |

## Solution Blueprint（落地方案）

### MVP 交付物（Phase 1）

- **輸入通道**：會議錄音、電郵、文件（拖放 / SharePoint 連結）。
- **輸出成果**：會議紀錄、行動事項清單、需求條目（含證據）、URS/BRD 草稿。
- **治理機制**：版本控制、審批流程、審計記錄、待確認問題清單。

### 核心流程（可配置）

1. **收集輸入**：錄音/電郵/文件進入流程並歸檔至 Project。
2. **自動處理**：STT 轉錄 → 清洗 → 分段 → 摘要 → 結構化抽取。
3. **人工審核**：BA/PM 審閱需求、補充證據、確認風險段落。
4. **生成草稿**：按模板產生 URS/BRD，附 evidence 引用與版本編號。
5. **審批發佈**：走可配置審批流程並發佈至文件庫。
6. **知識回寫**：需求與會議決策寫入 RAG 以支援查詢。

### 技術落地建議（示例）

- **流程引擎**：n8n 編排（Webhook / Schedule / Approval）。
- **AI 服務**：
  - STT：Whisper / Azure Speech。
  - 摘要/抽取：OpenRouter / DeepSeek。
- **資料層**：
  - 檔案：SharePoint / Google Drive。
  - 版本與審批：PostgreSQL + 審計表。
  - 向量庫：Qdrant / pgvector。

### 成功指標（KPI）

- BA 文件整理時間下降 **40–60%**。
- 需求漏項率降低、回溯問題減少。
- 需求/文件可追溯性提升（版本 + evidence）。

### Human-in-the-loop 規則

- 高風險、法律、金額、合規相關段落必須人工確認。
- 資料不足時自動產生「待確認問題清單」。
