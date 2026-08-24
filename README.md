# Hi, I'm Vincent 👋

### Data Engineering × Python Backend × AI / LLM Application
### 資料工程 × Python 後端 × AI／LLM 應用

我專注在把**實際需求、資料流程、後端系統與 AI 應用**整理成可執行、可驗證的工程成果。

過去經驗涵蓋需求溝通、系統整合與問題釐清；目前的作品集聚焦 Data Engineering、Python Backend、AI Application 與多來源系統整合。

---

## Featured Projects｜代表作品

### 🚲 [YouBike Data Pipeline](https://github.com/VincentJ9209/youbike-data-pipeline)
**Data Engineering × ELT × PostgreSQL × dbt × Airflow**

整合臺北、新北官方 YouBike API，處理來源 schema 差異、重複載入與歷史快照，建立可重現的 ELT pipeline、資料模型、品質驗證與自動化排程。

**Key Evidence**
- Python adapters → canonical `StationSnapshot`
- PostgreSQL idempotency: `(source_city, station_id, source_updated_at)`
- dbt: 4 models + 15 data-quality tests
- Airflow: `extract_and_load → dbt_run → dbt_test`
- Docker + GitHub Actions + Docker Hub

---

### 🤖 [AI Command Center](https://github.com/VincentJ9209/AI-command-center)
**Python Backend × AI Integration × PostgreSQL × Background Execution**

以 LINE 作為任務入口，透過 FastAPI、PostgreSQL 與 OpenAI API 建立可追蹤的 AI 任務流程，處理 Webhook 驗證、重複事件、任務狀態與背景執行。

**Key Evidence**
- LINE Webhook HMAC-SHA256 verification
- PostgreSQL task lifecycle + audit trail
- Idempotency + atomic task claim
- JobDispatcher + background worker
- Worker-owned DB session
- Real LINE → OpenAI → LINE E2E verified

---

### 🧭 Mission Control OS｜多來源營運整合
**TypeScript / Next.js × Multi-source Integration × Data Contract**  
_Private project / private deployment_

將 Plane、Google Sheets 等既有資料來源整合到單一 operational view，保留各來源的 Source of Truth，透過 server-side adapters、validation 與 composer 建立一致的 Mission domain model。

**Key Evidence**
- Next.js App Router + TypeScript
- Source of Truth / Data Contract / Server-side Adapter
- Required / optional source composition
- Missing / empty / zero / unavailable semantics
- Fail-closed integration behavior
- 232-test final regression
- Private Netlify deployment + standalone PWA

---

### 🔎 [RAG Knowledge Assistant](https://github.com/VincentJ9209/rag-knowledge-assistant)
**RAG × Retrieval Evaluation × FastAPI**

建立 frozen corpus 與固定 holdout protocol，比較 Keyword / Vector Retrieval，並將 Top-K evidence 接入 grounded answer service。

**Key Evidence**
- 139 frozen FAQ documents
- 695 Ground Truth questions
- 486 tuning / 209 holdout
- Vector Hit Rate@5: `0.9809`
- Vector MRR: `0.9120`
- FastAPI + 27 offline pytest + Docker + CI

---

### 🚗 [FleetVision｜車況之眼](https://github.com/VincentJ9209/FleetVision)
**Computer Vision × Data Governance × Human-in-the-Loop**

聚焦車況影像的資料治理、Annotation QA、Deduplication、Leakage Prevention、模型評估與人工複核流程。

---

## Core Stack｜核心技術

**Backend & Data**  
`Python` · `SQL` · `PostgreSQL` · `FastAPI` · `dbt` · `Apache Airflow` · `ETL / ELT`

**AI / ML / LLM**  
`RAG` · `OpenAI API` · `Embeddings` · `Vector Search` · `Function Calling` · `YOLOv8`

**Full-stack / Integration**  
`TypeScript` · `Next.js` · `React` · `Data Contract` · `Source of Truth` · `API Integration`

**Engineering & Delivery**  
`pytest` · `Docker` · `Git` · `GitHub Actions` · `CI/CD` · `Netlify`

---

## Engineering Focus｜工程實作重點

**Requirements → Data → Backend / AI → Validation → Delivery**

我會透過執行結果、測試、資料檢查與明確的系統邊界確認產出，讓專案能清楚說明問題、設計、驗證方式與取捨。
