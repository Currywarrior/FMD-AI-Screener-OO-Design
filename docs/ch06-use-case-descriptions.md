# 第六章：使用案例描述（情節）

每張使用案例圖對應至少一張正常情節與至少一張例外情節。  
所有流程細節依據系統設計文件書 FMD-DD-001 v1.0 的 API 規格（§3.3.2）與作業程序（§3.4）撰寫。

---

## UC-01：進行精細動作測驗

### UC-01-N：正常情節 — 施測者引導兒童完成一個子關卡

| 欄位 | 內容 |
|------|------|
| **使用案例名稱** | 進行精細動作測驗 |
| **使用案例 ID** | UC-01-N |
| **主要執行者** | 施測者、兒童 |
| **簡述** | 施測者在 start.html 輸入兒童 UID，系統確認 UID 存在後進入關卡選擇頁，兒童觀看故事後完成指定任務，施測者拍照並送出影像觸發後端分析。 |
| **前置條件** | 兒童 UID 已由管理者預先建立（`user_list` 資料表）；妙妙屋攝影機正常連線；Mac Mini 分析伺服器可透過 Tailscale 存取（port 3000）。 |
| **後置條件** | 影像已成功送至 Mac Mini，非同步分析任務已建立（`task_id` 取得）；施測者開始輪詢任務狀態。 |
| **主要情節（正常流程）** | 1. 施測者在 `start.html` 輸入兒童 UID，點擊進入。<br>2. 施測端 POST `/session/set-uid`，後端驗證 UID 存在後建立 session。<br>3. 跳轉至 `index.html` 關卡選擇頁，施測者選擇目標子關卡（如 Ch1-t2 堆金字塔）。<br>4. 系統跳轉至 `task.html`，播放故事情境動畫與示範影片。<br>5. 兒童依故事指示完成動作（堆積木）。<br>6. 施測者點擊拍照按鈕，前端呼叫 POST `/opencv-camera/capture`，影像儲存至 `kid/{uid}/Ch1-t2.jpg`。<br>7. 前端 POST `/run-python`（帶入 `{id: "Ch1-t2", uid}`），後端啟動後台分析子行程並回傳 `task_id`。<br>8. 前端開始輪詢 GET `/check-task/{task_id}` 直到 `status: "done"`。<br>9. 取得分析結果（`score: 2, result_img_path: "..."`），顯示評分結果動畫。 |
| **例外情節** | 見 UC-01-E1（攝影機無法開啟）、UC-01-E2（UID 不存在） |

---

### UC-01-E1：例外情節 — 攝影機無法開啟

| 欄位 | 內容 |
|------|------|
| **使用案例名稱** | 進行精細動作測驗（攝影機故障） |
| **使用案例 ID** | UC-01-E1 |
| **主要執行者** | 施測者 |
| **簡述** | 施測者啟動攝影機時，系統偵測到所有攝影機索引均無法開啟，回傳錯誤提示。 |
| **前置條件** | UID 已輸入且有效；攝影機 USB 連線異常。 |
| **後置條件** | 攝影機未啟動；系統提示施測者重新插拔後重試，或改用 DEMO_MODE。 |
| **例外流程** | 1–3. 同正常情節前三步。<br>4. 施測者在 `camera.html` 點擊「開啟攝影機」，前端 POST `/opencv-camera/start`。<br>5. 後端嘗試所有攝影機索引均失敗，回傳 `{success: false, error: "無法開啟任何相機"}`（HTTP 500，MSG-003）。<br>6. 前端顯示錯誤訊息「無法開啟攝影機，請重新插拔後重試」。<br>7a. 施測者重新插拔 USB 後點擊重試，回到步驟 4。<br>7b. 施測者設定 `.env` 中 `DEMO_MODE=true`，系統改讀取 `kid/{uid}/{task_id}.jpg` 預存圖片，分析流程照常繼續。 |

---

### UC-01-E2：例外情節 — UID 不存在

| 欄位 | 內容 |
|------|------|
| **使用案例名稱** | 進行精細動作測驗（UID 不存在） |
| **使用案例 ID** | UC-01-E2 |
| **主要執行者** | 施測者 |
| **簡述** | 施測者在 start.html 輸入的 UID 在 `user_list` 資料表中查無紀錄，系統拒絕進入並提示聯絡管理者。 |
| **前置條件** | 系統資料庫服務正常。 |
| **後置條件** | Session 未建立；施測流程未啟動。 |
| **例外流程** | 1. 施測者輸入 UID 並送出。<br>2. 後端 POST `/session/set-uid` 查詢 `user_list` 找不到對應 UID，回傳 `{success: false, code: "USER_NOT_FOUND"}`（HTTP 404，MSG-001）。<br>3. 前端顯示「此使用者不存在，請請管理者建立帳號」（MSG-001 原文）。<br>4. 施測者需通知管理者，由管理者至 `admin.html` 新增兒童帳號後重試。 |

---

## UC-02：AI 影像分析與評分

### UC-02-N：正常情節 — Mac Mini 完成 Ch1-t2 堆金字塔分析

| 欄位 | 內容 |
|------|------|
| **使用案例名稱** | AI 影像分析與評分 |
| **使用案例 ID** | UC-02-N |
| **主要執行者** | AI 分析引擎（Mac Mini）|
| **簡述** | 施測端非同步觸發分析任務後，Mac Mini 的 `web.py` 接收影像，依序執行 YOLO 偵測、SAM 分割、骨架化層級分組，依 PDMS-2 規則輸出 0–2 分。 |
| **前置條件** | Mac Mini 伺服器（port 3000）透過 Tailscale 可連線；YOLO/SAM 模型權重已載入；任務類型為 Ch1-t2（pyramid）。 |
| **後置條件** | 評分結果寫入 MySQL `pyramid` 子表；標註影像儲存至伺服器並產生簽名 URL。 |
| **主要情節（正常流程）** | 1. 施測端 POST `/api/analysis/submit` 至 Mac Mini（multipart/form-data 含影像 + uid + img_id）。<br>2. `web.py` 接收影像，判斷任務類型為 Ch1-t2。<br>3. 呼叫 `PyramidChecker.run(image)`，內部流程：<br>&nbsp;&nbsp;&nbsp;&nbsp;a. YOLO 偵測積木邊界框清單。<br>&nbsp;&nbsp;&nbsp;&nbsp;b. SAM 精準切割每個積木的像素遮罩。<br>&nbsp;&nbsp;&nbsp;&nbsp;c. `MaskAnalyzer` 分析輪廓，`LayerGrouping` 依 y 座標分組為各層。<br>&nbsp;&nbsp;&nbsp;&nbsp;d. 骨架化後判斷是否符合金字塔結構（每層積木數量遞增且居中）。<br>4. 依 PDMS-2 評分規則回傳分數（0–2）。<br>5. 產生含標註框與層次標記的結果影像，儲存至 `kid/{uid}/Ch1-t2_result.jpg`。<br>6. 回傳 `{ok: true, score: 2, result_img_path: "https://..."}` 至施測端。<br>7. 施測端輪詢 GET `/check-task/{task_id}` 取得 `status: "done"`，更新前端顯示。 |
| **例外情節** | 見 UC-02-E1（遠端 API 逾時） |

---

### UC-02-E1：例外情節 — 遠端 API 逾時

| 欄位 | 內容 |
|------|------|
| **使用案例名稱** | AI 影像分析與評分（遠端逾時） |
| **使用案例 ID** | UC-02-E1 |
| **主要執行者** | AI 分析引擎、施測者 |
| **簡述** | Tailscale 網路不穩導致施測端無法在逾時限制內取得 Mac Mini 分析結果，系統回傳錯誤並提示手動輸入分數。 |
| **前置條件** | 施測端已送出影像並啟動非同步任務。 |
| **後置條件** | 此次任務標記為逾時失敗；管理者可於 admin.html 手動以 `/scores/upsert` 補入分數。 |
| **例外流程** | 1–2. 同正常情節前兩步。<br>3. 施測端呼叫 Mac Mini API，連線超過逾時設定，回傳 `{success: false, error: "遠端 API 請求失敗"}`（HTTP 500）。<br>4. 前端顯示「AI 分析失敗，請確認網路連線（Tailscale）後重試」。<br>5a. 施測者確認 Tailscale 連線後重新拍照送出。<br>5b. 若無法恢復連線，施測者記錄手動評分，由管理者事後於管理後台以 POST `/scores/upsert` 補入分數。 |

---

## UC-03：查看成績報告

### UC-03-N：正常情節 — 家長查看成績報告與 AI 建議

| 欄位 | 內容 |
|------|------|
| **使用案例名稱** | 查看成績報告 |
| **使用案例 ID** | UC-03-N |
| **主要執行者** | 家長 |
| **簡述** | 家長透過施測者提供的 UID，進入 `parent_dashboard.html` 查看兒童各關卡得分概覽、標註影像及 AI 生成的個人化居家建議。 |
| **前置條件** | 測驗已完成，至少有一筆評分紀錄存於 MySQL；`GET /api/ai_advice/{uid}` 的建議已生成。 |
| **後置條件** | 家長已閱覽報告，可列印 HTML 頁面留存。 |
| **主要情節（正常流程）** | 1. 施測者或家長於瀏覽器開啟 `parent_dashboard.html?uid={uid}`。<br>2. 前端 GET `/api/ai_advice/{uid}` 取得 AI 居家建議。<br>3. 頁面顯示各章節（Ch1–Ch5）各關卡得分（0–2 分），以視覺圖表呈現。<br>4. 點擊任一關卡，顯示對應的標註結果影像（含 AI 偵測框與幾何標記）。<br>5. 頁面底部顯示 PDMS2Advisor 生成的 Markdown 格式練習建議（Markdown 渲染為 HTML 後呈現）。<br>6. 家長點擊瀏覽器「列印」，以 HTML 格式儲存報告。 |
| **例外情節** | 見 UC-03-E1（AI 建議不可用） |

---

### UC-03-E1：例外情節 — AI API 金鑰未設定，建議不可用

| 欄位 | 內容 |
|------|------|
| **使用案例名稱** | 查看成績報告（AI 建議不可用） |
| **使用案例 ID** | UC-03-E1 |
| **主要執行者** | 家長 |
| **簡述** | `.env` 中 `AI_API_KEY` 未設定或失效，系統無法呼叫機構 LLM API，報告頁面顯示降級提示。 |
| **前置條件** | 測驗評分已完成，但 `AI_API_KEY` 環境變數未正確設定。 |
| **後置條件** | 成績報告正常顯示，僅 AI 建議區塊顯示降級提示訊息（HTTP 200）。 |
| **例外流程** | 1–3. 同正常情節前三步。<br>4. 前端 GET `/api/ai_advice/{uid}` 觸發 PDMS2Advisor，初始化時偵測到 `AI_API_KEY` 未設定（MSG-008）。<br>5. `rag_advisor.py` 回傳固定訊息 `"AI 顧問不可用。"`（HTTP 200）。<br>6. 頁面 AI 建議區塊顯示「AI 建議功能目前無法使用，請聯絡管理員設定 API 金鑰。」<br>7. 其餘成績分項與影像仍正常顯示。 |

---

## UC-04：生成 AI 居家建議

### UC-04-N：正常情節 — PDMS2Advisor 成功生成個人化建議

| 欄位 | 內容 |
|------|------|
| **使用案例名稱** | 生成 AI 居家建議 |
| **使用案例 ID** | UC-04-N |
| **主要執行者** | PDMS2Advisor（RAG 系統） |
| **簡述** | 前端請求 AI 建議，PDMS2Advisor 計算 score_signature，若快取未命中則篩選弱項關卡、進行 ChromaDB 語義搜尋，組裝 Prompt 呼叫機構 LLM 生成職能治療師等級建議，最終寫入 `ai_advice_history` 快取。 |
| **前置條件** | 兒童至少完成一個子關卡評分；ChromaDB 向量庫（含 PDMS2.md + Clinical_Context.md）已建立；`AI_API_KEY` 已設定。 |
| **後置條件** | 建議文字存入 `ai_advice_history`；後續相同成績指紋的請求直接命中快取，不重複呼叫 LLM。 |
| **主要情節（正常流程）** | 1. 前端 GET `/api/ai_advice/{uid}` 至施測端或 Mac Mini。<br>2. `PDMS2Advisor.generate_advice(uid)` 查詢 `score_list` 與各任務子表，取得所有關卡最新成績。<br>3. 計算 `score_signature`（成績序列化字串）。<br>4. 查詢 `ai_advice_history`：若 `score_signature` 相同則直接回傳快取建議（跳至步驟 9）。<br>5. 快取未命中：篩選 `score < 2` 的弱項關卡列表。<br>6. 對每個弱項使用 all-MiniLM-L6-v2 Embedding，查詢 ChromaDB（Top-K=2 文獻片段）。<br>7. 組裝 Prompt（弱項清單 + 文獻片段）呼叫機構 LLM API（ChatOpenAI）。<br>8. 後處理：移除不當句子。<br>9. 將建議文字與 `score_signature` 更新至 `ai_advice_history`，回傳建議文字。 |
| **例外情節** | 見 UC-04-E1（LLM API 呼叫失敗） |

---

### UC-04-E1：例外情節 — 機構 LLM API 呼叫失敗

| 欄位 | 內容 |
|------|------|
| **使用案例名稱** | 生成 AI 居家建議（LLM 呼叫失敗） |
| **使用案例 ID** | UC-04-E1 |
| **主要執行者** | PDMS2Advisor |
| **簡述** | 呼叫機構 LLM API 時發生錯誤（網路逾時或 API 限制），系統改以純 ChromaDB 檢索原文片段作為降級建議回傳。 |
| **前置條件** | ChromaDB 向量庫正常，但 LLM API 無法存取。 |
| **後置條件** | 回傳 ChromaDB 原文節錄而非生成式建議；`ai_advice_history` 不寫入（避免儲存不完整結果）。 |
| **例外流程** | 1–6. 同正常情節前六步。<br>7. 呼叫機構 LLM API 時發生逾時或拒絕連線錯誤。<br>8. PDMS2Advisor 捕捉例外，改為將 ChromaDB 取回的文獻片段原文串接後回傳（不經 LLM 改寫）。<br>9. 回傳字串前附加說明「（以下為 PDMS-2 知識庫參考資料，AI 摘要功能暫時無法使用）」。<br>10. 後端 log 記錄 LLM 呼叫失敗事件。 |

---

## UC-05：兒童帳號與成績管理

### UC-05-N：正常情節 — 管理者新增兒童帳號

| 欄位 | 內容 |
|------|------|
| **使用案例名稱** | 兒童帳號與成績管理 |
| **使用案例 ID** | UC-05-N |
| **主要執行者** | 管理者 |
| **簡述** | 管理者登入 admin.html（port 8001），填寫新兒童的 UID、姓名、生日，系統寫入 `user_list` 資料表。 |
| **前置條件** | 管理者已登入（level 1 以上）；MySQL 資料庫服務正常。 |
| **後置條件** | 新兒童帳號存入 `user_list`，可立即作為施測 UID 使用。 |
| **主要情節（正常流程）** | 1. 管理者登入 `admin_login.html`，POST `/api/auth/login`（`{account, password}`），驗證成功取得 session。<br>2. 進入 `admin.html`，點擊「新增兒童」按鈕。<br>3. 填寫表單：UID（VARCHAR(50)）、姓名、生日（DATE 格式）。<br>4. 前端 POST `/api/user/add`（`{uid, name, birthday}`）。<br>5. 後端使用 Parameterized Query 插入 `user_list` 資料表，防止 SQL Injection。<br>6. 回傳 `{success: true}`，前端顯示新增成功，UID 卡片出現在列表中。 |
| **例外情節** | 見 UC-05-E1（UID 已存在） |

---

### UC-05-E1：例外情節 — UID 重複

| 欄位 | 內容 |
|------|------|
| **使用案例名稱** | 兒童帳號管理（UID 重複） |
| **使用案例 ID** | UC-05-E1 |
| **主要執行者** | 管理者 |
| **簡述** | 管理者輸入的 UID 在 `user_list` 中已存在，資料庫 UNIQUE 約束觸發錯誤，系統提示修改 UID。 |
| **前置條件** | 管理者已登入；欲新增的 UID 與資料庫既有資料重複。 |
| **後置條件** | 新帳號未建立；前端提示管理者使用不同 UID。 |
| **例外流程** | 1–4. 同正常情節前四步。<br>5. 後端執行 INSERT 時觸發 MySQL UNIQUE 約束違反，PyMySQL 拋出例外，回傳 `{success: false, error: "UID 已存在"}` （MSG-006 原則）。<br>6. 前端在 UID 欄位下方顯示「此 UID 已被使用，請使用其他識別碼」。<br>7. 管理者修改 UID 後重新送出，流程回到步驟 4。 |

---

## UC-06：系統設定與機器管理

### UC-06-N：正常情節 — 施測者完成攝影機 ROI 校正

| 欄位 | 內容 |
|------|------|
| **使用案例名稱** | 系統設定與機器管理 |
| **使用案例 ID** | UC-06-N |
| **主要執行者** | 施測者 |
| **簡述** | 施測者進入 setting.html 選擇攝影機索引，使用 OpenCV selectROI 視窗框選測驗有效區域，系統將 ROI 座標與 px2cm 校正值同步至 Mac Mini 的 `machine_configs` 資料表。 |
| **前置條件** | 攝影機已正常連線；Mac Mini 透過 Tailscale 可連線。 |
| **後置條件** | ROI 座標（x, y, w, h）與 px2cm 值更新至 MySQL `machine_configs`，後續分析任務自動套用新設定。 |
| **主要情節（正常流程）** | 1. 施測者進入 `setting.html`，掃描可用攝影機（GET `/camera-devices`）。<br>2. 選擇上方攝影機（Top）索引後，點擊「選取 ROI」。<br>3. 前端 POST `/camera-settings/select-roi`（`{camera_index, role: "top"}`），後端啟動 OpenCV selectROI 子視窗。<br>4. 施測者在視窗中框選測驗有效區域，確認後關閉視窗。<br>5. 後端回傳 `{success: true, roi: {x, y, w, h}}`，前端顯示目前 ROI 數值。<br>6. 施測者點擊「儲存設定」，POST `/camera-settings`（`{top, side, px2cm, standard_area}`）。<br>7. 後端更新 MySQL `machine_configs`，並非同步同步至 Mac Mini 遠端設定。<br>8. 前端顯示「設定儲存成功」。 |
| **例外情節** | 見 UC-06-E1（ROI 選取失敗） |

---

### UC-06-E1：例外情節 — ROI 子行程回傳失敗

| 欄位 | 內容 |
|------|------|
| **使用案例名稱** | 系統設定與機器管理（ROI 失敗） |
| **使用案例 ID** | UC-06-E1 |
| **主要執行者** | 施測者 |
| **簡述** | OpenCV selectROI 子行程異常終止（如攝影機中途斷線），後端無法取得 ROI 座標。 |
| **前置條件** | 攝影機在 ROI 選取過程中斷線。 |
| **後置條件** | ROI 設定未更新；舊有 ROI 值繼續生效；系統 log 記錄警告（MSG-009）。 |
| **例外流程** | 1–3. 同正常情節前三步。<br>4. OpenCV ROI 子行程中途因攝影機斷線而異常結束。<br>5. 後端捕捉例外，記錄 `"ROI 子行程回傳失敗: {error}"`（MSG-009），回傳 `{success: false}`（HTTP 500）。<br>6. 前端顯示「ROI 選取失敗，請重新插拔攝影機後重試」，保留舊 ROI 設定不變。<br>7. 施測者重新插拔後回到步驟 2 重試。 |
