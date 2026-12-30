<img src="assets/hero.svg" width="100%" alt="您好，我是 Vincent。把分散的資料和重複的人工作業，做成能測試、能追蹤的系統。資料工程、Python 後端、AI 應用。">

<p align="center">
<a href="#代表作品"><b>代表作品</b></a>　｜　<a href="#我怎麼做專案"><b>我怎麼做專案</b></a>　｜　<a href="#目前"><b>目前</b></a>
</p>

我能從釐清需求、設計、開發一路做到驗證。

*I build data pipelines, Python backends and applied AI systems, from requirements to tested delivery.*

## 代表作品

點圖片可以直接看專案，下方可以展開細節。

<p align="center">
<a href="https://github.com/VincentJ9209/youbike-data-pipeline"><img src="assets/youbike.svg" width="390" alt="YouBike Pipeline，共享單車資料管線：臺北與新北資料統一格式後建成 4 個模型，每 10 分鐘更新，15 項品質測試。"></a>
<a href="https://github.com/VincentJ9209/AI-command-center"><img src="assets/ai-command-center.svg" width="390" alt="AI Command Center，用 LINE 指派 AI 任務：LINE、建立任務、AI 執行、回覆，97 項測試通過。"></a>
<a href="https://github.com/VincentJ9209/rag-knowledge-assistant"><img src="assets/rag-assistant.svg" width="390" alt="RAG Assistant，知識檢索助手：前 5 筆命中率關鍵字 97.1%、向量 98.1%，209 題只差 2 題，選免費的關鍵字檢索。"></a>
<a href="https://github.com/VincentJ9209/FleetVision"><img src="assets/fleetvision.svg" width="390" alt="FleetVision，車況影像治理：匯入檢查、去重、標註檢查、人工複核。"></a>
</p>

<details>
<summary><b>YouBike Pipeline</b>：解決兩市資料欄位不同、重跑重複寫入</summary>

[![CI](https://github.com/VincentJ9209/youbike-data-pipeline/actions/workflows/ci.yml/badge.svg)](https://github.com/VincentJ9209/youbike-data-pipeline/actions)

- **問題**：臺北與新北的即時資料欄位不同，重跑時也容易重複寫入。
- **做法**：先整理成同一種格式，再以來源更新時間判斷重複；dbt 建模，Airflow 每 10 分鐘排程。
- **成果**：4 個資料模型、15 項資料品質測試，CI 通過後自動發布 Docker image。

`Python` `PostgreSQL` `dbt` `Airflow` `Docker`

</details>

<details>
<summary><b>AI Command Center</b>：處理 AI 回覆的等待時間與訊息重送</summary>

[![CI](https://github.com/VincentJ9209/AI-command-center/actions/workflows/ci.yml/badge.svg)](https://github.com/VincentJ9209/AI-command-center/actions)

- **問題**：AI 回覆需要時間，LINE 不能一直等，也可能重送同一則訊息。
- **做法**：訊息先存成任務並立即回覆，再由背景 Worker 執行；同一則訊息只建立一筆任務，同一任務只會被領取一次。
- **成果**：LINE 到 OpenAI 再回到 LINE 的實機流程已走通，97 項自動測試通過。

`Python` `FastAPI` `PostgreSQL` `LINE Messaging API` `OpenAI API`

</details>

<details>
<summary><b>RAG Assistant</b>：用數據選檢索方式，不憑感覺</summary>

[![CI](https://github.com/VincentJ9209/rag-knowledge-assistant/actions/workflows/ci.yml/badge.svg)](https://github.com/VincentJ9209/rag-knowledge-assistant/actions)

- **問題**：檢索方式常憑感覺選，沒有數字可以比較。
- **做法**：固定語料和題目，用 209 題保留測試比較關鍵字與向量檢索。
- **成果**：前 5 筆命中率分別為 97.1% 與 98.1%，只差 2 題，所以預設採用免費、可在本機執行的關鍵字檢索。

`Python` `FastAPI` `SQLite` `Embeddings` `Ollama`

</details>

<details>
<summary><b>FleetVision</b>：讓車損影像的來源和標註可以查證</summary>

- **問題**：影像來源不明、標註沒人看過，車損模型的結果就難以相信。
- **做法**：負責三階段車況系統中的資料治理，建立匯入檢查、去重、標註檢查與人工複核流程。
- **成果**：複核工具可中斷續做並保留紀錄。模型仍是歷史基準，尚未達到正式使用。

`Python` `OpenCV` `YOLOv8` `Streamlit` `SQLite`

</details>

<details>
<summary><b>Mission Control</b>（未公開）：把散在各系統的營運資訊放到同一個畫面</summary>

- **問題**：營運資訊散在 Plane、Google Sheets 等不同系統。
- **做法**：整合到同一個畫面，保留各系統原本的權責，並區分「沒有資料」「數值為零」與「來源異常」。
- **現況**：私人專案，程式碼未公開。

`TypeScript` `Next.js`

</details>

## 我怎麼做專案

<p align="center">
<img src="assets/step-1.svg" width="258" alt="1 先釐清需求：確認問題和範圍，以及怎樣才算完成。">
<img src="assets/step-2.svg" width="258" alt="2 先測試再改：每次只改必要的部分，交由 CI 重跑。">
<img src="assets/step-3.svg" width="258" alt="3 說清楚限制：沒有驗證過的功能，不寫成已完成。">
</p>

AI 工具用來加快理解、實作與除錯，結果仍以測試、資料檢查和實際執行確認。

## 目前

獨立負責部門內部系統的開發，內容涉及公司資料，因此不在這裡公開。
