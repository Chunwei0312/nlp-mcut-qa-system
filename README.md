# NLP 自然語言處理 (115 S1) - 課程專案

本專案為 NLP 課程開發環境與實作練習區。

---

## 開發者資訊 (Developer Info)
* **學號**：U12627017
* **姓名**：徐淳葳

## 硬體與環境狀態 (Environment Setup)
* **PyTorch 執行環境**：Windows CPU

---

## 課程任務清單 (Task Checklist)

### Week 2：開發環境與專案架構初始化
請在完成下列任務後，將 `[ ]` 改為 `[x]`：
- [x] 成功建立 GitHub 帳號並 Clone 本專案至本機端。
- [x] 成功建立 `.venv` 虛擬環境，並透過 `.gitignore` 隱藏底層檔案。
- [x] 成功於虛擬環境內安裝通用套件清單 (`requirements.txt`) 與專屬硬體版本的 PyTorch。
- [x] 更新本 README 文件，填寫學號、姓名與 PyTorch 環境狀態。
- [x] 成功使用 Git 完成 `commit` 並 `push` 同步至 GitHub 雲端。

### Week 4 / 8: Data Ingestion & Topology-Aware Chunking
- [x] **環境建置與版控防護**：更新 `.gitignore` 成功阻擋原始 PDF 與暫存 JSON，並保留 `.keep` 目錄結構。
- [x] **資料擷取與合併**：任務 1-A 頁首頁尾清除、1-B 雙語標題合併、1-C 雙語條文合併 (完成者分別打勾)。
  - [x] 1-A
  - [x] 1-B
  - [x] 1-C
- [x] **結構健全度 (Mechanical Sanity)**：
  - [x] 拓撲錨定率
  - [x ] 運用「中位數 (Median)」計算文本長度。
- [x] **語意品質 (Semantic Quality)**：
  - [x ] (選修) 成功計算 Shannon Information Entropy (夏農資訊熵)，比較 Cleaned 與 Raw 資料的中位數資訊熵。
- [x] **觀測儀表板與報告**：
  - [x] 成功繪製 4 拼圖資料觀測儀表板 (4-Panel Dashboard)。
  - [x] 成功將核心評估指標匯出為根目錄下的 `metrics.json`。

### Week 10：從計數到向量——關鍵字檢索與語意檢索比較

本週課程目前只教完第 1 節，使用第 8 週切好的校規 chunks，練習 jieba 斷詞、TF-IDF 與 BM25 關鍵字檢索（任務 1-A、1-B；TODO 1、2）。第 2、3 節待後續授課。

- [x] **環境設定**：新增 `jieba`、`rank_bm25`、`scikit-learn`、`sentence-transformers`，並將 `models/` 與 `data/embeddings/` 加入 `.gitignore`。
- [x] **資料載入**：讀取教務、圖書資訊、學務三類資料，共 9 份文件、345 個 chunks。
- [x] **關鍵字檢索**：使用 jieba 斷詞，建立 TF-IDF 與 BM25 檢索，依分數由高到低取出前三名。
- [x] **第 1 節檢查與觀察**：任務 1-B 的保存輸出顯示回傳筆數與分數排序斷言通過；比較精確用詞與口語問法，觀察關鍵字檢索的限制。

本週相關檔案與目前用途：

| 檔案 | 變更與用途 |
|---|---|
| [notebooks/10_setup.ipynb](notebooks/10_setup.ipynb) | 課前設定：安裝套件與設定環境；模型與向量預先計算供第 2 節使用。 |
| [notebooks/10_vector_similarity.ipynb](notebooks/10_vector_similarity.ipynb) | 第 1 節：資料載入、jieba 斷詞、TF-IDF 與 BM25，保留本節執行輸出；第 2、3 節待後續授課與驗證。 |
| [requirements.txt](requirements.txt) | 更新：加入本週使用的四個 NLP 與檢索套件。 |
| [.gitignore](.gitignore) | 更新：排除模型與向量快取。 |
| [AI_USAGE.md](AI_USAGE.md) | 更新：記錄 Week 10 第 1 節的 AI 協作、輸出核對與學習觀察。 |
