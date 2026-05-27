# 第四章：詞彙表

本詞彙表依課程第四章格式整理，涵蓋本系統「運用 AI 技術判別精細動作之早期遲緩篩檢系統（FMD_AI_Screener）」中所使用的專業術語。
詞彙來源依據系統設計文件書 FMD-DD-001 v1.0（2026-05-23）。

---

| 詞彙 | 定義（解釋） | 備註 |
|------|-------------|------|
| PDMS-2 | Peabody Developmental Motor Scales 2nd Edition（皮巴迪動作發展量表第二版）。適用於 0–7 歲兒童的標準化粗動作與精細動作評估工具，具有良好的內部一致性（α = 0.85）與重測信度（ICC = 0.98–0.99）。 | 本系統的評估基準量表 |
| 精細動作（Fine Motor Skill） | 涉及手部與手指精確協調控制的動作，如抓握、繪圖、剪紙、折紙及操作小物件等，是兒童發展評估的核心指標之一。 | PDMS-2 評估子量表之一 |
| 發展遲緩（Developmental Delay） | 兒童在認知、動作、語言或社交等發展領域，較同齡正常兒童有明顯落後的情形，通常在 6 歲前為早期介入黃金期。 | 系統篩檢目標 |
| 早期療育（Early Intervention） | 針對 0–6 歲有發展遲緩或障礙風險的嬰幼兒及其家庭所提供的服務，包含語言、物理及職能治療等，越早介入效果越佳。 | 系統服務宗旨 |
| UID（兒童唯一識別碼） | 系統為每位兒童指定的唯一字串識別碼（VARCHAR(50)），由管理者預先在管理後台建立。所有施測紀錄、AI 評分與圖片資料均以 UID 作為關聯鍵。 | 資料庫主鍵設計 |
| 子關卡（Task） | 系統依 PDMS-2 劃分的 17 個測驗項目，對應 task_id（如 Ch1-t2、Ch2-t5），每個子關卡有獨立的 AI 分析模組與資料庫子表。 | TASK_MAP 對照表中定義 |
| 妙妙屋（Magic House） | 本系統設計的可攜式遊戲化測驗環境，包含帳篷結構、14 吋觸控螢幕及 PW313D 雙鏡頭攝影機（上方 + 側面），提供故事化測驗情境。 | 硬體裝置名稱 |
| YOLO（You Only Look Once） | 一種單次前向傳遞即完成物件偵測的深度學習模型（Ultralytics 8.3.217），用於在測驗影像中定位積木、紙張、剪紙輪廓等目標物件的邊界框（Bounding Box）。 | AI 評分第一層：偵測 |
| SAM（Segment Anything Model） | Meta 提出的通用影像分割模型，在 YOLO 偵測結果基礎上，精確切割目標物件的像素遮罩（Mask），供後續幾何量測使用。 | AI 評分第二層：分割 |
| TensorFlow 分類模型 | 本系統訓練的影像分類深度學習模型（TensorFlow 2.20.0），用於 Ch2 圖形描繪題，辨識兒童描繪結果屬於圓形、橢圓、四邊形、十字等何種形狀類別。 | AI 評分第三層：分類 |
| 標準化評分（0–2 分制） | 依照 PDMS-2 評分準則，以 0（完全無法完成）、1（部分完成）、2（完整完成）三級評估每項動作任務的完成程度。 | 系統評分制度 |
| ArUco 標記 | 一種由黑白方格組成的視覺基準標記，貼附於測驗紙張上，用於 Ch2/Ch3 的尺度校正，建立影像像素與實際公分（px2cm）之間的換算關係。 | 幾何量測校正工具 |
| 骨架化（Skeletonization） | 影像處理技術（scikit-image 0.24.0），將物件遮罩細化為單像素寬的骨架線，用於分析描線的端點位置、線段方向及積木層級分組。 | Ch1 / Ch2 影像分析步驟 |
| 非同步分析任務（Async Analysis） | 施測端透過 POST `/run-python` 啟動後台分析任務，取得 `task_id`，再輪詢 GET `/check-task/<task_id>` 取得結果。避免影像分析（秒級）阻塞前端。 | 系統架構設計模式 |
| RAG（Retrieval-Augmented Generation） | 結合 ChromaDB 向量資料庫知識庫檢索（Retrieval）與大型語言模型文本生成（Generation）的 AI 技術。本系統以 `PDMS2Advisor` 類別實作，查詢 PDMS-2 相關文獻後產生個人化練習建議。 | 報告建議模組核心技術 |
| PDMS2Advisor | 本系統 RAG 模組的核心類別（`utils/rag_advisor.py`），負責初始化 Embedding 模型（all-MiniLM-L6-v2）、建立 ChromaDB 向量索引，並依兒童弱項（score < 2）生成職能治療師建議。 | 系統服務層主要類別 |
| score_signature（成績指紋） | PDMS2Advisor 為避免重複呼叫 LLM 所設計的快取機制，將兒童所有關卡最新成績序列化為字串，若相同則直接從 `ai_advice_history` 資料表回傳快取建議。 | RAG 效能優化機制 |
| 施測端（Client-side Flask） | 以 `run.py`（port 8000）運行的 Flask 應用，部署於施測現場的 Windows 11 PC，負責相機控制、UID 管理及呼叫遠端分析 API。 | 三層式架構：前端層 |
| 分析伺服器（Mac Mini） | 以 `MacWeb/web.py`（port 3000）運行的 Flask 應用，部署於實驗室 Mac mini M2 Pro，負責執行 YOLO/SAM/TensorFlow 重量級 AI 推論及 RAG 建議生成。 | 三層式架構：分析層 |
| 管理端（Admin Flask） | 以 `admin.py`（port 8001）運行的 Flask 應用，提供管理者進行兒童帳號管理、成績查詢與管理者帳號 CRUD 等功能。 | 三層式架構：管理層 |
| Tailscale | 基於 WireGuard 的點對點 VPN 工具，用於將 Mac mini（分析伺服器）安全對外提供服務，使施測端 PC 可透過固定網址存取遠端 AI 分析 API。 | 網路基礎設施 |
| DEMO_MODE | 系統支援的展示模式（`.env` 設定 `DEMO_MODE=true`），在無實體攝影機環境下：攝影機啟動模擬成功，拍照改讀取預存圖片，分析流程照常執行。 | 測試 / 展示設計 |
| machine_configs（機器設定表） | MySQL 資料表，儲存每台施測機器的 UUID、攝影機索引（top/side）、ROI 座標、px2cm 換算比例等設定。支援多機部署的集中管理。 | 多機同步設計 |
| admin_users（管理者帳號表） | MySQL 資料表，欄位含帳號、密碼雜湊、email 與權限等級（level）。level 1 = 一般管理者，level 2 = 進階，level 3 = 超級管理者。 | 使用者權限架構 |
| Flask | Python 輕量級 Web 框架（Flask 3.1.2），本系統三個後端主程式（run.py / admin.py / web.py）均以 Flask 建構，處理 REST API 請求。 | 後端框架 |
| MySQL | 關聯式資料庫管理系統（MySQL 8.0+），儲存兒童帳號（user_list）、施測紀錄（score_list）、任務對照（task_list）、各任務子表評分與 AI 建議快取。 | 資料持久層 |
