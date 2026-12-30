# 您好，我是 Vincent

我做資料工程、Python 後端與 AI 應用。從釐清需求開始，把分散的資料和重複的人工作業，整理成能執行、能測試、也說得清楚限制的系統。

Data engineering, Python backend and applied AI, from requirements to tested delivery.

## 代表作品

### [YouBike Pipeline｜共享單車資料管線](https://github.com/VincentJ9209/youbike-data-pipeline)

臺北與新北的即時資料欄位不同，重跑時也容易重複寫入。這條管線把兩邊整理成同一種格式，以來源更新時間判斷重複，再由 dbt 建模、Airflow 每 10 分鐘排程。

**成果**：4 個 dbt 模型、15 項資料品質測試，CI 通過後自動發布 Docker image。

### [AI Command Center｜AI 任務中控](https://github.com/VincentJ9209/AI-command-center)

AI 回覆需要時間，LINE Webhook 不能一直等。訊息先存成 PostgreSQL 任務並立即回覆，再由背景 Worker 執行；重複事件不會重複建立任務，同一任務也只會被領取一次。

**成果**：完成 LINE 到 OpenAI 再回到 LINE 的實機流程，97 項自動測試通過。

### [RAG Assistant｜知識檢索助手](https://github.com/VincentJ9209/rag-knowledge-assistant)

先固定語料和題目，再比較關鍵字與向量檢索，讓選型有數字可看。回答附上來源，也能改用 Ollama 在本機執行。

**成果**：209 題保留測試中，向量檢索 Hit Rate@5 為 0.9809，關鍵字為 0.9713。

### [FleetVision｜車況影像治理](https://github.com/VincentJ9209/FleetVision)

車損模型的結果要可信，得先知道影像從哪來、標註有沒有人看過、資料切分有沒有洩漏。我負責其中的資料治理、人工複核與模型評估流程。

**成果**：完成外部資料匯入、去重、標註檢查與可中斷續做的複核工具。模型仍是歷史基準，尚未達到正式使用。

### Mission Control｜多來源營運整合

把 Plane、Google Sheets 等來源整合到同一個畫面，保留各系統原本的權責，並區分「沒有資料」「數值為零」與「來源異常」。以 TypeScript、Next.js 開發，程式碼未公開。

## 常用技術

- **資料工程**：PostgreSQL、dbt、Airflow、資料品質測試
- **後端與整合**：Python、FastAPI、SQLAlchemy、Webhook、TypeScript、Next.js
- **AI 應用**：RAG、檢索評估、Embeddings、OpenAI API、Ollama、YOLOv8

我用 AI 加快理解、實作與除錯，再以測試、資料檢查和實際執行結果確認產出。
