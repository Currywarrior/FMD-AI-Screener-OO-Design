# 第五章：使用案例圖

本系統共定義 **6 個主要功能域**，每個功能域對應一張使用案例圖。  
系統執行者（Actor）包含：施測者、兒童、管理者、超級管理者、家長、AI 分析引擎（Mac Mini 遠端）、PDMS2Advisor（RAG 系統）。  
圖表使用 Mermaid 語法繪製，可在 GitHub 直接渲染或於 VS Code 安裝 Markdown Preview Enhanced 後匯出 PDF。

---

## 使用案例圖一：進行精細動作測驗（UC-01）

**相關執行者：** 施測者、兒童

施測者操作施測端（run.py, port 8000），引導兒童在妙妙屋中完成 17 個子關卡。

```mermaid
graph LR
    施測者["施測者"]
    兒童["兒童"]

    UC1("登入系統 / 輸入兒童 UID")
    UC2("選擇測驗章節與關卡")
    UC3("調整攝影機設定 / 校正 ROI")
    UC4("觀看故事情境引導")
    UC5("完成積木建構任務 Ch1-t1~t4")
    UC6("完成圖形描繪任務 Ch2-t1~t6")
    UC7("完成剪紙任務 Ch3-t1~t4")
    UC8("完成折紙任務 Ch4-t1~t2")
    UC9("完成豆豆裝罐任務 Ch5-t1")
    UC10("拍照並送出影像進行分析")

    施測者 --> UC1
    施測者 --> UC2
    施測者 --> UC3
    施測者 --> UC10
    兒童 --> UC4
    兒童 --> UC5
    兒童 --> UC6
    兒童 --> UC7
    兒童 --> UC8
    兒童 --> UC9

    UC4 -.包含.-> UC2
    UC5 -.包含.-> UC4
    UC6 -.包含.-> UC4
    UC7 -.包含.-> UC4
    UC8 -.包含.-> UC4
    UC9 -.包含.-> UC4
    UC10 -.包含.-> UC5
    UC10 -.包含.-> UC6
    UC10 -.包含.-> UC7
    UC10 -.包含.-> UC8
```

---

## 使用案例圖二：AI 影像分析與評分（UC-02）

**相關執行者：** AI 分析引擎（Mac Mini，port 3000）

施測端透過 `POST /run-python` 啟動非同步任務，Mac Mini 執行 YOLO/SAM/TF 分析後回傳評分。

```mermaid
graph LR
    AI["AI 分析引擎\nMac Mini"]

    UC1("接收施測端影像與 UID")
    UC2("偵測目標物件位置（YOLO）")
    UC3("分割物件像素遮罩（SAM）")
    UC4("圖形形狀分類（TensorFlow）")
    UC5("幾何規則量測（骨架化 / 輪廓 / ArUco 校正）")
    UC6("依 PDMS-2 規則計算 0–2 分")
    UC7("產生標註結果影像")
    UC8("寫入 MySQL 任務子表")
    UC9("即時計數 Arduino 豆子訊號（Ch5 本機）")

    AI --> UC1
    UC1 -.包含.-> UC2
    UC2 -.包含.-> UC3
    UC3 -.延伸.-> UC4
    UC3 -.延伸.-> UC5
    UC4 -.包含.-> UC6
    UC5 -.包含.-> UC6
    UC6 -.包含.-> UC7
    UC6 -.包含.-> UC8
    UC9 -.包含.-> UC6
```

---

## 使用案例圖三：查看成績報告（UC-03）

**相關執行者：** 家長、施測者、管理者

```mermaid
graph LR
    家長["家長"]
    施測者["施測者"]
    管理者["管理者"]

    UC1("以 UID 進入家長成績報告頁")
    UC2("查看各關卡得分概覽")
    UC3("查看任務標註結果影像")
    UC4("查看 AI 居家建議")
    UC5("列印 / 儲存報告")
    UC6("登入管理後台")
    UC7("查詢兒童歷次成績清單")
    UC8("比較前後次成績趨勢")

    家長 --> UC1
    家長 --> UC2
    家長 --> UC3
    家長 --> UC4
    家長 --> UC5
    施測者 --> UC1
    施測者 --> UC6
    管理者 --> UC6
    管理者 --> UC7
    管理者 --> UC8

    UC1 -.包含.-> UC2
    UC2 -.延伸.-> UC3
    UC2 -.延伸.-> UC4
    UC4 -.延伸.-> UC5
    UC6 -.包含.-> UC7
    UC7 -.延伸.-> UC8
```

---

## 使用案例圖四：生成 AI 居家建議（UC-04）

**相關執行者：** PDMS2Advisor（RAG 系統，部署於 Mac Mini）

```mermaid
graph LR
    RAG["PDMS2Advisor\nRAG 系統"]

    UC1("查詢兒童所有關卡最新成績")
    UC2("計算 score_signature 成績指紋")
    UC3("比對快取（ai_advice_history）")
    UC4("篩選弱項關卡（score < 2）")
    UC5("對 ChromaDB 進行向量語義搜尋")
    UC6("取回相關 PDMS-2 文獻片段（Top-K=2）")
    UC7("組裝 Prompt 呼叫機構 LLM API")
    UC8("後處理移除不當句子")
    UC9("寫入 ai_advice_history 快取")

    RAG --> UC1
    UC1 -.包含.-> UC2
    UC2 -.包含.-> UC3
    UC3 -- 快取命中 --> UC9
    UC3 -- 快取未命中 --> UC4
    UC4 -.包含.-> UC5
    UC5 -.包含.-> UC6
    UC6 -.包含.-> UC7
    UC7 -.包含.-> UC8
    UC8 -.包含.-> UC9
```

---

## 使用案例圖五：兒童帳號與成績管理（UC-05）

**相關執行者：** 管理者

管理者操作管理端（admin.py, port 8001）進行兒童帳號 CRUD 與成績維護。

```mermaid
graph LR
    管理者["管理者"]

    UC1("登入管理後台")
    UC2("新增兒童帳號（uid / 姓名 / 生日）")
    UC3("查詢兒童帳號列表")
    UC4("查詢成績紀錄（依 uid / task_id）")
    UC5("手動新增或修改成績（upsert）")
    UC6("刪除指定成績紀錄")
    UC7("查看施測事件記錄（events）")

    管理者 --> UC1
    管理者 --> UC2
    管理者 --> UC3
    管理者 --> UC4
    管理者 --> UC5
    管理者 --> UC6
    管理者 --> UC7

    UC1 -.包含.-> UC3
    UC5 -.延伸.-> UC4
    UC6 -.延伸.-> UC4
```

---

## 使用案例圖六：系統設定與機器管理（UC-06）

**相關執行者：** 超級管理者、施測者

```mermaid
graph LR
    超級管理者["超級管理者"]
    施測者["施測者"]

    UC1("登入超級管理者介面")
    UC2("新增 / 修改 / 刪除管理者帳號")
    UC3("設定管理者權限等級（level 1-3）")
    UC4("查看機器設定清單（machine_configs）")
    UC5("攝影機索引設定（top / side）")
    UC6("ROI 校正（selectROI 視窗）")
    UC7("px2cm 比例尺校正（ArUco 量測）")
    UC8("設定 DEMO_MODE")

    超級管理者 --> UC1
    超級管理者 --> UC2
    超級管理者 --> UC3
    超級管理者 --> UC4
    施測者 --> UC5
    施測者 --> UC6
    施測者 --> UC7
    施測者 --> UC8

    UC2 -.包含.-> UC3
    UC4 -.包含.-> UC1
    UC6 -.包含.-> UC5
    UC7 -.延伸.-> UC6
```
