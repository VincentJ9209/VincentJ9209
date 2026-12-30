# 您好，我是 Vincent

**把分散的資料和重複的人工作業，做成能測試、能追蹤的系統。**

我做資料工程、Python 後端與 AI 應用，能從釐清需求、設計、開發一路做到驗證。

*I build data pipelines, Python backends and applied AI systems, from requirements to tested delivery.*

| 想看什麼 | 直接看這個作品 |
|---|---|
| 資料管線與資料品質 | [YouBike Pipeline](https://github.com/VincentJ9209/youbike-data-pipeline) |
| 後端與 AI 服務串接 | [AI Command Center](https://github.com/VincentJ9209/AI-command-center) |
| 用數據決定 AI 方案 | [RAG Assistant](https://github.com/VincentJ9209/rag-knowledge-assistant) |
| 影像資料治理與人工複核 | [FleetVision](https://github.com/VincentJ9209/FleetVision) |

## 代表作品

### [YouBike Pipeline｜共享單車資料管線](https://github.com/VincentJ9209/youbike-data-pipeline)

[![CI](https://github.com/VincentJ9209/youbike-data-pipeline/actions/workflows/ci.yml/badge.svg)](https://github.com/VincentJ9209/youbike-data-pipeline/actions)

- **問題**：臺北與新北的即時資料欄位不同，重跑時也容易重複寫入。
- **做法**：先整理成同一種格式，再以來源更新時間判斷重複；dbt 建模，Airflow 每 10 分鐘排程。
- **成果**：4 個資料模型、15 項資料品質測試，CI 通過後自動發布 Docker image。

`Python` `PostgreSQL` `dbt` `Airflow` `Docker`

### [AI Command Center｜AI 任務中控](https://github.com/VincentJ9209/AI-command-center)

[![CI](https://github.com/VincentJ9209/AI-command-center/actions/workflows/ci.yml/badge.svg)](https://github.com/VincentJ9209/AI-command-center/actions)

- **問題**：AI 回覆需要時間，LINE 不能一直等，也可能重送同一則訊息。
- **做法**：訊息先存成任務並立即回覆，再由背景 Worker 執行；同一則訊息只建立一筆任務，同一任務只會被領取一次。
- **成果**：LINE 到 OpenAI 再回到 LINE 的實機流程已走通，97 項自動測試通過。

`Python` `FastAPI` `PostgreSQL` `LINE Messaging API` `OpenAI API`

### [RAG Assistant｜知識檢索助手](https://github.com/VincentJ9209/rag-knowledge-assistant)

[![CI](https://github.com/VincentJ9209/rag-knowledge-assistant/actions/workflows/ci.yml/badge.svg)](https://github.com/VincentJ9209/rag-knowledge-assistant/actions)

- **問題**：檢索方式常憑感覺選，沒有數字可以比較。
- **做法**：固定語料和題目，用 209 題保留測試比較關鍵字與向量檢索。
- **成果**：前 5 筆命中率分別為 97.1% 與 98.1%，只差 2 題，所以預設採用免費、可在本機執行的關鍵字檢索。

`Python` `FastAPI` `SQLite` `Embeddings` `Ollama`

### [FleetVision｜車況影像治理](https://github.com/VincentJ9209/FleetVision)

- **問題**：影像來源不明、標註沒人看過，車損模型的結果就難以相信。
- **做法**：負責三階段車況系統中的資料治理，建立匯入檢查、去重、標註檢查與人工複核流程。
- **成果**：複核工具可中斷續做並保留紀錄。模型仍是歷史基準，尚未達到正式使用。

`Python` `OpenCV` `YOLOv8` `Streamlit` `SQLite`

### Mission Control｜多來源營運整合

- **問題**：營運資訊散在 Plane、Google Sheets 等不同系統。
- **做法**：整合到同一個畫面，保留各系統原本的權責，並區分「沒有資料」「數值為零」與「來源異常」。
- **現況**：私人專案，程式碼未公開。

`TypeScript` `Next.js`

## 我怎麼做專案

1. **先釐清需求**：確認要解決的問題、範圍，以及怎樣才算完成。
2. **先寫測試，再改程式**：每次只改必要的部分，交由 CI 重跑。
3. **說清楚限制**：沒有驗證過的功能，不寫成已完成。

AI 工具用來加快理解、實作與除錯，結果仍以測試、資料檢查和實際執行確認。

## 目前

獨立負責部門內部系統的開發，內容涉及公司資料，因此不在這裡公開。
