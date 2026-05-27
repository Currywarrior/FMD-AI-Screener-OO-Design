# 第七章：活動圖

每張使用案例圖對應一張完整活動圖，使用 Mermaid `flowchart TD` 語法繪製。  
菱形節點（`{}`）代表判斷點，圓角節點（`([])`）代表起始 / 結束狀態。

---

## 活動圖一：進行精細動作測驗（對應 UC-01）

```mermaid
flowchart TD
    S([開始]) --> A[施測者在 start.html 輸入兒童 UID]
    A --> B[POST /session/set-uid]
    B --> C{UID 存在於 user_list?}
    C -- 否 --> D[回傳 USER_NOT_FOUND 404]
    D --> E[顯示錯誤：請管理者建立帳號]
    E --> END1([流程結束])
    C -- 是 --> F[跳轉至 index.html 關卡選擇頁]
    F --> G[施測者選擇目標子關卡]
    G --> H[跳轉至 task.html，播放故事動畫與示範影片]
    H --> I{兒童願意繼續?}
    I -- 否 --> J[施測者中止，記錄未完成]
    J --> END2([部分完成結束])
    I -- 是 --> K[POST /opencv-camera/start 啟動攝影機]
    K --> L{攝影機開啟成功?}
    L -- 否 --> M[回傳 無法開啟任何相機 錯誤]
    M --> N{使用 DEMO_MODE?}
    N -- 是 --> O[讀取預存圖片 kid/uid/task_id.jpg]
    N -- 否 --> P[顯示錯誤，等待重插 USB 後重試]
    P --> K
    L -- 是 --> Q[兒童完成動作操作]
    O --> R
    Q --> R[POST /opencv-camera/capture 拍照]
    R --> S2[POST /run-python 啟動後台分析，取得 task_id]
    S2 --> T[輪詢 GET /check-task/task_id]
    T --> U{status = done?}
    U -- 否，持續等待 --> T
    U -- 是 --> V[取得分數與標註影像 URL]
    V --> W[前端顯示評分結果動畫]
    W --> X{還有下一個子關卡?}
    X -- 是 --> G
    X -- 否 --> END3([全部關卡完成])
```

---

## 活動圖二：AI 影像分析與評分（對應 UC-02）

```mermaid
flowchart TD
    S([開始]) --> A[Mac Mini web.py 接收影像 POST /api/analysis/submit]
    A --> B[判斷任務類型 task_id]
    B --> C{任務類型?}

    C -- Ch1 積木 --> D1[YOLO 偵測積木邊界框]
    D1 --> D2[SAM 切割各積木遮罩]
    D2 --> D3[MaskAnalyzer 分析輪廓]
    D3 --> D4[LayerGrouping 依 y 座標分層]
    D4 --> D5{符合金字塔 / 階梯 / 牆面結構?}
    D5 -- 完整符合 --> SCORE2[score = 2]
    D5 -- 部分符合 --> SCORE1[score = 1 或 2]
    D5 -- 不符合 --> SCORE0[score = 0]

    C -- Ch2 圖形 --> E1[A4 校正與 px2cm 換算]
    E1 --> E2[YOLO 裁切目標圖形區域]
    E2 --> E3[TensorFlow 分類形狀類別]
    E3 --> E4{形狀類別正確?}
    E4 -- 是 --> E5[幾何量測線寬 / 封閉度]
    E5 --> SCORE2
    E4 -- 否 --> SCORE0

    C -- Ch3 剪紙 --> F1[YOLO 偵測紙張位置]
    F1 --> F2[ArUco 標記尺度校正]
    F2 --> F3[BoxDistanceAnalyzer 輪廓距離比計算]
    F3 --> F4{距離比達標?}
    F4 -- 完整 --> SCORE2
    F4 -- 部分 --> SCORE1
    F4 -- 未達 --> SCORE0

    C -- Ch4 折紙 --> G1[彩色邊緣偵測 + 最大面積四邊形]
    G1 --> G2[PaperDetector_Edge 幾何量測折線]
    G2 --> G3{折線符合標準?}
    G3 -- 是 --> SCORE2
    G3 -- 否 --> SCORE0

    C -- Ch5 儀器 --> H1[本機執行 ch5-t1/main.py]
    H1 --> H2[初始化 Arduino 序列連線 COM3 9600baud]
    H2 --> H3[Arduino 發送 等待Python，Flask 回傳 R 啟動計時]
    H3 --> H4[遊戲中每秒更新 Ch5-t1_state.json]
    H4 --> H5{game_over = true?}
    H5 -- 否 --> H4
    H5 -- 是 --> H6[main.py 以 sys.exit score 回傳分數]
    H6 --> SCORE2

    SCORE2 --> RESULT[產生標註結果影像]
    SCORE1 --> RESULT
    SCORE0 --> RESULT
    RESULT --> DB[寫入 MySQL 任務子表 score + result_img_path]
    DB --> RESP[回傳 ok:true score result_img_path]
    RESP --> END([分析完成])
```

---

## 活動圖三：查看成績報告（對應 UC-03）

```mermaid
flowchart TD
    S([開始]) --> A[開啟 parent_dashboard.html?uid=xxx]
    A --> B[GET /api/ai_advice/uid]
    B --> C{AI_API_KEY 已設定?}
    C -- 否 --> D[回傳 AI 顧問不可用]
    D --> E[AI 建議區塊顯示降級提示]
    C -- 是 --> F[PDMS2Advisor.generate_advice uid]
    F --> G{score_signature 快取命中?}
    G -- 是 --> H[直接回傳快取建議]
    G -- 否 --> I[篩選弱項 score < 2]
    I --> J[ChromaDB 語義搜尋 Top-K=2]
    J --> K[組裝 Prompt 呼叫 LLM API]
    K --> L{LLM 回應成功?}
    L -- 否 --> M[改回傳 ChromaDB 原文片段]
    L -- 是 --> N[後處理建議文字]
    N --> O[寫入 ai_advice_history 快取]
    O --> H
    M --> H
    E --> P
    H --> P[頁面顯示各關卡得分圖表]
    P --> Q[顯示 AI 建議文字（Markdown 渲染）]
    Q --> R{使用者點擊特定關卡?}
    R -- 是 --> S2[顯示標註結果影像]
    S2 --> R
    R -- 否 --> T{使用者選擇列印?}
    T -- 是 --> U[瀏覽器列印 HTML 報告]
    T -- 否 --> END([查看完成])
    U --> END
```

---

## 活動圖四：生成 AI 居家建議（對應 UC-04）

```mermaid
flowchart TD
    S([開始]) --> A[PDMS2Advisor 初始化]
    A --> B[清除 0-byte 損壞模型快取]
    B --> C[載入 all-MiniLM-L6-v2 Embedding 模型]
    C --> D{ChromaDB 向量庫已存在?}
    D -- 是 --> E[直接載入現有向量庫]
    D -- 否 --> F[解析 PDMS2.md + Clinical_Context.md]
    F --> G[切分文本建立向量索引]
    G --> H[Indexed N chunks 記錄 log MSG-013]
    E --> I
    H --> I[確認 ai_advice_history 資料表 schema]
    I --> J[接收 generate_advice uid 請求]
    J --> K[查詢各關卡最新成績]
    K --> L[計算 score_signature]
    L --> M{ai_advice_history 快取命中?}
    M -- 是 --> Z[回傳快取建議]
    Z --> END([完成])
    M -- 否 --> N[篩選 score < 2 弱項關卡]
    N --> O{有弱項?}
    O -- 否，全部滿分 --> P[回傳 所有項目表現良好 的訊息]
    P --> END
    O -- 是 --> Q[逐一對每個弱項查詢 ChromaDB Top-K=2]
    Q --> R[組裝 Prompt]
    R --> S2[呼叫機構 LLM API ChatOpenAI]
    S2 --> T{API 呼叫成功?}
    T -- 否 --> U[捕捉例外，改以 ChromaDB 原文片段回傳]
    T -- 是 --> V[後處理：移除不當句子]
    V --> W[更新 ai_advice_history score_signature + advice]
    W --> Z
    U --> END2([降級模式完成])
```

---

## 活動圖五：兒童帳號與成績管理（對應 UC-05）

```mermaid
flowchart TD
    S([開始]) --> A[管理者進入 admin_login.html]
    A --> B[POST /api/auth/login account password]
    B --> C{帳號密碼驗證成功?}
    C -- 否 --> D[顯示登入失敗提示]
    D --> A
    C -- 是 --> E[進入 admin.html 管理後台]
    E --> F{操作選擇?}

    F -- 新增兒童 --> G[填寫 uid / 姓名 / 生日表單]
    G --> H[POST /api/user/add]
    H --> I{UID 已存在 UNIQUE 衝突?}
    I -- 是 --> J[顯示 UID 已被使用]
    J --> G
    I -- 否 --> K[插入 user_list，回傳 success:true]
    K --> END1([新增完成])

    F -- 查詢成績 --> L[POST /api/search-scores uid task_id]
    L --> M[顯示成績紀錄列表]
    M --> N{要手動修改成績?}
    N -- 是 --> O[POST /scores/upsert uid task_id score test_date time]
    O --> P[MySQL upsert 寫入對應任務子表]
    P --> END2([修改完成])
    N -- 否 --> END2

    F -- 刪除成績 --> Q[選擇目標紀錄]
    Q --> R[DELETE /scores?uid=&task_id=&test_date=]
    R --> S2[從任務子表刪除對應列]
    S2 --> END3([刪除完成])

    F -- 查看事件紀錄 --> T[GET /events]
    T --> U[顯示施測事件記錄列表]
    U --> END4([查看完成])
```

---

## 活動圖六：系統設定與機器管理（對應 UC-06）

```mermaid
flowchart TD
    S([開始]) --> A{操作角色?}

    A -- 施測者 --> B[進入 setting.html]
    B --> C[GET /camera-devices 掃描可用攝影機]
    C --> D[選擇攝影機索引 top / side]
    D --> E[POST /camera-settings/select-roi camera_index role]
    E --> F[後端啟動 OpenCV selectROI 子行程]
    F --> G{ROI 選取成功?}
    G -- 否 --> H[捕捉例外，記錄 MSG-009]
    H --> I[回傳 success:false，提示重試]
    I --> E
    G -- 是 --> J[回傳 roi: x y w h]
    J --> K[施測者確認後 POST /camera-settings top side px2cm standard_area]
    K --> L[更新 MySQL machine_configs]
    L --> M[非同步同步至 Mac Mini 遠端設定]
    M --> N{遠端同步成功?}
    N -- 否 --> O[記錄 MSG-010 遠端同步失敗，本機設定仍生效]
    N -- 是 --> P[顯示設定儲存成功]
    O --> P
    P --> END1([設定完成])

    A -- 超級管理者 --> Q[進入 superadmin.html]
    Q --> R{管理操作?}

    R -- 新增管理者帳號 --> S2[POST /api/admin/add account password email level]
    S2 --> T{帳號已存在?}
    T -- 是 --> U[回傳帳號重複錯誤]
    U --> S2
    T -- 否 --> V[密碼雜湊，插入 admin_users]
    V --> END2([帳號新增完成])

    R -- 修改帳號 --> W[PUT /api/admin/update/account email level]
    W --> X[更新 admin_users，記錄操作 log]
    X --> END3([修改完成])

    R -- 刪除帳號 --> Y[DELETE /api/admin/delete/account]
    Y --> Z[從 admin_users 刪除，記錄操作 log]
    Z --> END4([刪除完成])

    R -- 查看機器設定 --> AA[GET /machine-configs]
    AA --> AB[顯示所有 machine_configs 設定清單]
    AB --> END5([查看完成])
```
