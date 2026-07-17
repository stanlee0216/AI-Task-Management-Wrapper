# Parcel Scanner Project (包裹掃描與收貨管理系統)

這是一個全端包裹掃描與收貨管理系統，結合了行動裝置掃描、自動化測試、AI 光學字元辨識（OCR）、RAG 圖像比對、LINE 通知與異常監控服務。

## 專案架構

本專案由多個子系統組成，各自分工如下：

- **`api/` (Node.js API 伺服器)**
  - 提供後端 RESTful API 服務。
  - 負責處理來自 App 的掃描資料、任務管理以及包裹狀態更新。
- **`parcel-scanner-android/` (Android App)**
  - 原生 Android 應用程式 (Kotlin)。
  - 提供現場人員掃描包裹條碼、拍照上傳以及確認收貨任務的介面。
- **`services/` (背景服務與 AI 模組)**
  - `anomaly-monitor.js` / `line-messaging.js`: 異常監控與 LINE Bot 通知推播。
  - `auto-submit.js`: 自動化提交與排程任務。
  - `rag-indexer.py` / `rag-server.py`: 基於 Python 的 RAG (Retrieval-Augmented Generation) 服務與 ChromaDB 向量資料庫。
    - **RAG 圖像比對核心功能**：當上傳包裹照片時，系統會先呼叫 **Google Gemini Vision AI** 分析影像特徵並產生詳細的語意描述（例如：包裝材質、物流商、顏色標籤等）。接著透過 **Sentence Transformers** 將這段描述轉換為多語系語意向量，並在 **ChromaDB** 中進行相似度比對（Vector Search），藉此精準找出最吻合的歷史包裹資料。
- **`src/` & `playwright.config.ts` (E2E 自動化測試)**
  - 使用 Playwright 進行端對端 (End-to-End) 自動化測試，包含收貨流程、API 驗證等。
- **部署與環境**
  - `Dockerfile` / `docker-compose.yml`: 提供容器化部署設定。
  - `Makefile`: 封裝了常用的建置、啟動與部署指令。

## 快速開始 (Quick Start)

### 1. 環境需求
- Node.js (建議 v18+)
- Python (建議 v3.10+，用於 services 中的 AI 模組)
- JDK & Android Studio (用於編譯 Android App)
- Docker (若需容器化運行)

### 2. 環境變數設定
請複製專案根目錄的 `.env.example` 並重新命名為 `.env`，根據您的環境修改設定：
```bash
cp .env.example .env
```
主要需要設定的變數包括：
- `API_PORT` / `API_URL`
- `GEMINI_API_KEY` (用於 Google Gemini AI 分析)
- 舊收貨系統 URL 等等

### 3. 安裝依賴套件
```bash
# 安裝 Node.js 套件
npm install
```

### 4. 啟動服務
可以透過 `Makefile` 或手動啟動：
```bash
# 啟動 Node.js API
npm start

# 或使用 Docker 啟動所有相關服務
docker-compose up -d
```

## 測試 (Testing)

本專案使用 Playwright 進行 E2E 測試：
```bash
# 執行所有測試
npx playwright test

# 顯示 HTML 測試報告
npx playwright show-report
```

## 開發指南
- **Android 開發**: 請使用 Android Studio 開啟 `parcel-scanner-android` 目錄，專案使用 Gradle 進行建置。
- **API 開發**: 主要路由與商業邏輯位於 `api/` 資料夾中。
- **背景服務**: 各項獨立運作的微服務配置位於 `services/` 資料夾，請確認環境變數與 Python 虛擬環境 (`.venv`) 已正確設定。

