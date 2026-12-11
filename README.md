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

Week 10 完成第 1 節，使用第 8 週切好的校規 chunks，練習 jieba 斷詞、TF-IDF 與 BM25 關鍵字檢索（任務 1-A、1-B；TODO 1、2）。第 2、3 節於 Week 11 接續完成，紀錄見下方。

- [x] **環境設定**：新增 `jieba`、`rank_bm25`、`scikit-learn`、`sentence-transformers`，並將 `models/` 與 `data/embeddings/` 加入 `.gitignore`。
- [x] **資料載入**：讀取教務、圖書資訊、學務三類資料，共 9 份文件、345 個 chunks。
- [x] **關鍵字檢索**：使用 jieba 斷詞，建立 TF-IDF 與 BM25 檢索，依分數由高到低取出前三名。
- [x] **第 1 節檢查與觀察**：任務 1-B 的保存輸出顯示回傳筆數與分數排序斷言通過；比較精確用詞與口語問法，觀察關鍵字檢索的限制。

本週相關檔案與目前用途：

| 檔案 | 變更與用途 |
|---|---|
| [notebooks/10_setup.ipynb](notebooks/10_setup.ipynb) | 課前設定：安裝套件與設定環境；模型與向量預先計算供第 2 節使用。 |
| [notebooks/10_vector_similarity.ipynb](notebooks/10_vector_similarity.ipynb) | Week 10 完成第 1 節：資料載入、jieba 斷詞、TF-IDF 與 BM25，保留執行輸出；Week 11 接續完成第 2、3 節。 |
| [requirements.txt](requirements.txt) | 更新：加入本週使用的四個 NLP 與檢索套件。 |
| [.gitignore](.gitignore) | 更新：排除模型與向量快取。 |
| [AI_USAGE.md](AI_USAGE.md) | 更新：記錄 Week 10 第 1 節的 AI 協作、輸出核對與學習觀察。 |

### Week 11：語意檢索與三種檢索方法比較

本週接續完成 `notebooks/10_vector_similarity.ipynb` 的第 2、3 節（TODO 3–7），沿用原本的檔名。使用 345 個校規 chunks，比較關鍵字檢索與語意檢索找答案的效果。

- [x] **cosine 相似度**：完成函式，通過方向相同與互相垂直的範例檢查。
- [x] **句向量檢索**：使用本機的 `BAAI/bge-small-zh-v1.5` 模型與 512 維 chunk 向量，把問題轉成向量後取出最相近的前三筆，保留檢查與檢索輸出。
- [x] **十題結果比較**：比較 TF-IDF、BM25 與語意檢索，對照條文判斷前三名有沒有能回答問題的內容。
- [x] **自訂問題與反思**：加入表單編號與口語問法兩個問題，觀察哪種檢索比較容易找對，並完成三題白話反思。
- [x] **結果匯出與 AI 紀錄**：保存比較結果 JSON，補上 Week 11 的提問、答案核對與需要補充的觀念。

十題的 `hit@3`（前三名中有正確條文的題目比例）：

| 方法 | 命中題數 | hit@3 |
|---|---:|---:|
| TF-IDF | 4 / 10 | 0.4 |
| BM25 | 5 / 10 | 0.5 |
| 語意檢索（dense） | 8 / 10 | 0.8 |

這組問題中，語意檢索比較能找到口語問法對應的規定，但 Q04、Q08 三種方法都沒命中。正確條文仍在資料裡，因此除了看分數，也要確認找到的內容真的能回答問題。

本週新增或更新的檔案：

| 檔案 | 變更與用途 |
|---|---|
| [notebooks/10_vector_similarity.ipynb](notebooks/10_vector_similarity.ipynb) | 更新：完成第 2、3 節程式、十題命中判斷、兩個自訂問題與三題反思，保留執行輸出。 |
| [week10_retrieval_comparison.json](week10_retrieval_comparison.json) | 新增：記錄模型、chunk 數量、十題前三名、命中判斷、命中率及自訂問題；沿用 Notebook 原本的檔名與 `week: 10` 欄位。 |
| [AI_USAGE.md](AI_USAGE.md) | 更新：新增 Week 11 的 AI 使用與查證紀錄。 |
| [README.md](README.md) | 更新：新增 Week 11 的完成項目、比較結果與檔案說明。 |

### Week 12: Chunking Strategies & Vector Index

本週比較四種切塊方式，用同一組 24 題問題，看看哪種方式比較容易找到答案。

- [x] **依結構切塊**：執行 `src/rechunk_v2.py`，產生 `data/processed_v2/`（策略 C、D）。
- [x] **固定長度 + 重疊**：完成 `fixed_chunks`（策略 B）。
- [x] **向量索引**：儲存 `data/embeddings/week12_v2_emb.npy` (策略 D，第 14 週使用)
- [x] **自動評估**：完成 `hit_at_k`、`topk_chars`，比較四種策略
- [x] **自己出題**：完成「停修後能否取消」和「畢業後能否繼續使用學校信箱」兩題，比較 A、B、D 的排名並寫下觀察，也完成三題反思。
- [x] **選做：改一個設定再比較**：把 D 的切塊上限從 500 字改成 800 字，另外產生 `data/processed_v2_800/`，共 243 個 chunks。

`hit@3`、`hit@5` 分別表示前 3 名、前 5 名中有正確答案的題目比例：

| 策略 | hit@3 | hit@5 |
|---|---:|---:|
| A 第8週 | 0.75 | 0.79 |
| B 固定長度+重疊 | 0.67 | 0.83 |
| C 依條文(無標題) | 0.67 | 0.83 |
| D 依條文+標題 | 0.71 | 0.88 |
| D 依條文+標題 800（選做） | 0.75 | 0.92 |

選做把 D 的切塊上限改成 800 字後，hit@5 從 0.88 提高到 0.92，前 5 名總字數的最大值也從 1,832 字增加到 2,231 字。這次切大塊後比較容易在前 5 名找到答案，但模型需要讀的內容也變多。

### Week 14: RAG Pipeline
- [X] **檢索 R**：retrieve，用第 12 週的索引（策略 D）取前 5 名
- [X] **組合提示 A**：build_prompt，只送中文 embed_text
- [X] **生成 G**：Groq openai/gpt-oss-120b，引用條號、找不到就說找不到
- [X] **11 題測試**：答對 __ / 8，校規沒有時說找不到 __ / 3
- [X] **自己出 3 題並親自查證**
- [] （自學，12/27 前）Streamlit 網頁介面 app/app.py