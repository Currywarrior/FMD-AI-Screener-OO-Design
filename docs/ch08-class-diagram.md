# 第八章：類別圖

本類別圖依設計文件書 FMD-DD-001 v1.0 附錄 B（檔案與程式對照表）整理，涵蓋系統所有主要類別。  
分為四層：**資料實體層**（DB 對應）、**AI 分析服務層**（模型推論）、**後端應用層**（Flask 三主程式）、**前端控制層**（JS Controllers）。  
使用 Mermaid `classDiagram` 語法繪製。

---

```mermaid
classDiagram

    %% =========================================
    %% 資料實體層（對應 MySQL 資料表）
    %% =========================================

    class UserList {
        +String uid
        +String name
        +Date birthday
    }

    class ScoreRecord {
        +String uid
        +String task_id
        +Date test_date
        +Time time
    }

    class TaskDefinition {
        +String task_id
        +String task_name
    }

    class TaskResult {
        +String uid
        +Date test_date
        +Time time
        +int score
        +String result_img_path
        +String data1
    }

    class AdminUser {
        +String account
        +String passwordHash
        +String email
        +int level
    }

    class MachineConfig {
        +String machine_id
        +String machine_name
        +String hostname
        +int top_camera_index
        +int side_camera_index
        +int roi_x
        +int roi_y
        +int roi_w
        +int roi_h
        +double px2cm
        +double standard_area
        +Timestamp updated_at
    }

    class MachineIdentity {
        +String machine_id
        +String hostname
        +String mac_address
        +String location_code
        +Timestamp last_seen_at
    }

    class AIAdviceHistory {
        +int id
        +String uid
        +String advice
        +String score_signature
        +Timestamp updated_at
    }

    %% =========================================
    %% AI 分析服務層（Mac Mini 分析模組）
    %% =========================================

    class PyramidChecker {
        +run(image ndarray) int
        -detectBlocks() List
        -segmentMasks() List
    }

    class LayerGrouping {
        +groupByY(masks List) Dict
        +validateStructure(groups Dict) bool
    }

    class MaskAnalyzer {
        +analyzeContour(mask ndarray) Dict
        +skeletonize(mask ndarray) ndarray
    }

    class StairChecker {
        +run(image ndarray) int
        +checkStairPattern(groups Dict) bool
    }

    class Analyze_graphics {
        +run(image ndarray) int
        -cropTarget() ndarray
        -evaluateScore() int
    }

    class CircleOrOval {
        +classify(image ndarray) String
    }

    class CircleDetect {
        +detect(image ndarray) Dict
    }

    class Px2cmCalc {
        +calibrateWithArUco(image ndarray) float
        +pixelsToCm(pixels int) float
    }

    class SquareDetect {
        +detect(image ndarray) Dict
        +evaluate(result Dict) int
    }

    class CrossDetect {
        +detect(image ndarray) Dict
        +evaluate(result Dict) int
    }

    class PaperDetector_YOLO {
        +detect(image ndarray) BoundingBox
    }

    class BoxDistanceAnalyzer {
        +analyzeContourRatio(mask ndarray, scale float) float
        +evaluate(ratio float) int
    }

    class PaperDetector_Edge {
        +detectFoldLine(image ndarray) LineSegment
        +evaluate(line LineSegment) int
    }

    class Ch5Game {
        +run(camera_index int, uid String) int
        -initArduino(port String) Serial
        -readSerial() String
        -writeStateJson(state Dict) void
        -finalScore() int
    }

    class PDMS2Advisor {
        +generate_advice(uid String) String
        -buildQuery(scores Dict) String
        -retrieveDocs(query String) List
        -callLLM(prompt String) String
        -computeSignature(scores Dict) String
        -loadVectorStore() ChromaDB
        -vectorDB ChromaDB
        -llmClient ChatOpenAI
        -embedModel SentenceTransformer
    }

    %% =========================================
    %% 後端應用層（Flask 三主程式）
    %% =========================================

    class FlaskApp_RunPy {
        +set_uid(uid String) Response
        +get_uid() Response
        +start_camera(index int, task_id String) Response
        +capture(task_id String, uid String) Response
        +run_python(id String, uid String) Response
        +check_task(task_id String) Response
        +get_ai_advice(uid String) Response
        +get_camera_settings() Response
        +update_camera_settings(data Dict) Response
        +select_roi(camera_index int, role String) Response
    }

    class FlaskApp_AdminPy {
        +login(account String, password String) Response
        +logout() Response
        +add_user(uid String, name String, birthday Date) Response
        +list_users() Response
        +search_scores(uid String, task_id String) Response
        +upsert_score(data Dict) Response
        +delete_score(uid String, task_id String, date Date) Response
        +list_admins() Response
        +add_admin(data Dict) Response
        +update_admin(account String, data Dict) Response
        +delete_admin(account String) Response
        +get_ai_advice(uid String) Response
    }

    class FlaskApp_MacWeb {
        +login(account String, password String) Response
        +get_uids() Response
        +submit_analysis(images File, uid String, img_id String) Response
        +get_ai_advice(uid String) Response
        +serve_image(uid String, filename String) Response
    }

    %% =========================================
    %% 前端控制層（JavaScript Controllers）
    %% =========================================

    class CameraController {
        +startCamera() void
        +capturePhoto() void
        +stopCamera() void
        +streamFrame() void
    }

    class TaskController {
        +loadTask(taskId String) void
        +submitImage(uid String, taskId String) void
        +pollResult(taskId String) void
        +showScore(score int) void
    }

    class AdminController {
        +searchScores(uid String) void
        +upsertScore(data Object) void
        +deleteScore(uid String, taskId String) void
        +manageUsers() void
    }

    class MainController {
        +selectChapter(ch int) void
        +navigateToTask(taskId String) void
    }

    %% =========================================
    %% 關聯關係
    %% =========================================

    UserList "1" --> "0..*" ScoreRecord : 擁有
    UserList "1" --> "0..*" TaskResult : 擁有
    UserList "1" --> "0..1" AIAdviceHistory : 快取建議
    TaskDefinition "1" --> "0..*" ScoreRecord : 對應
    MachineConfig "1" --> "1" MachineIdentity : 識別

    FlaskApp_RunPy --> FlaskApp_MacWeb : 呼叫遠端分析 API
    FlaskApp_MacWeb --> PyramidChecker : 派發 Ch1-t2
    FlaskApp_MacWeb --> StairChecker : 派發 Ch1-t3
    FlaskApp_MacWeb --> Analyze_graphics : 派發 Ch2
    FlaskApp_MacWeb --> PaperDetector_YOLO : 派發 Ch3
    FlaskApp_MacWeb --> PaperDetector_Edge : 派發 Ch4
    FlaskApp_RunPy --> Ch5Game : 本機執行 Ch5

    PyramidChecker --> LayerGrouping : 使用
    PyramidChecker --> MaskAnalyzer : 使用
    StairChecker --> LayerGrouping : 使用
    Analyze_graphics --> CircleOrOval : 使用
    Analyze_graphics --> CircleDetect : 使用
    Analyze_graphics --> Px2cmCalc : 使用
    Analyze_graphics --> SquareDetect : 使用
    Analyze_graphics --> CrossDetect : 使用
    PaperDetector_YOLO --> BoxDistanceAnalyzer : 使用

    FlaskApp_RunPy --> PDMS2Advisor : 呼叫 RAG 建議
    FlaskApp_MacWeb --> PDMS2Advisor : 呼叫 RAG 建議
    PDMS2Advisor --> AIAdviceHistory : 讀寫快取

    FlaskApp_RunPy --> UserList : 查詢
    FlaskApp_RunPy --> MachineConfig : 讀寫
    FlaskApp_AdminPy --> UserList : CRUD
    FlaskApp_AdminPy --> TaskResult : 讀寫
    FlaskApp_AdminPy --> AdminUser : CRUD
    FlaskApp_MacWeb --> TaskResult : 寫入評分

    TaskController --> CameraController : 使用
    TaskController --> MainController : 使用
    AdminController --> MainController : 使用
```

---

## 類別說明

### 資料實體層（DB Entity）

| 類別名稱 | MySQL 資料表 | 說明 |
|---------|------------|------|
| `UserList` | `user_list` | 兒童基本資料，UID 為主鍵，唯一識別每位受測兒童。 |
| `ScoreRecord` | `score_list` | 施測紀錄索引表，記錄哪位兒童在何時完成哪個關卡，實際分數在任務子表。 |
| `TaskDefinition` | `task_list` | 17 個子關卡的 task_id 與資料表名稱對照（TASK_MAP）。 |
| `TaskResult` | 17 個任務子表（如 `pyramid`、`draw_circle`） | 各關卡評分結果，含分數（0–2 分制）、結果影像路徑與額外資料。 |
| `AdminUser` | `admin_users` | 管理者帳號，`level` 1–3 分別對應一般管理者、進階、超級管理者。 |
| `MachineConfig` | `machine_configs` | 各施測機器的攝影機設定與 ROI 校正值，以 UUID 識別每台機器。 |
| `MachineIdentity` | `machine_identities` | 施測機器的網路識別資訊（hostname、MAC），與 `MachineConfig` 一對一關聯。 |
| `AIAdviceHistory` | `ai_advice_history` | RAG 建議快取，以 `score_signature` 避免相同成績重複呼叫 LLM。 |

### AI 分析服務層（Analysis Service）

| 類別名稱 | 對應檔案 | 說明 |
|---------|---------|------|
| `PyramidChecker` | `ch1-t2/PyramidChecker.py` | 堆金字塔合規判斷，協調 YOLO → SAM → LayerGrouping 流程。 |
| `LayerGrouping` | `ch1-t2/LayerGrouping.py` | 依 y 座標將積木遮罩分組為各堆疊層。 |
| `MaskAnalyzer` | `ch1-t2/MaskAnalyzer.py` | 積木遮罩輪廓分析與骨架化。 |
| `StairChecker` | `ch1-t3/StairChecker.py` | 階梯結構合規判斷。 |
| `Analyze_graphics` | `ch2-t1/Analyze_graphics.py` | Ch2 圖形描繪總分析流程，協調形狀分類與幾何評分。 |
| `CircleOrOval` | `ch2-t1/circle_or_oval.py` | 圓形與橢圓分類。 |
| `CircleDetect` | `ch2-t1/circle_detect.py` | 圓形偵測。 |
| `Px2cmCalc` | `ch2-t1/px2cm.py` | ArUco 標記尺度校正，建立像素/公分換算比例。 |
| `SquareDetect` | `ch2-t2/square_detect.py` | 正方形偵測與評分。 |
| `CrossDetect` | `ch2-t3/cross_detect.py` | 十字偵測與評分。 |
| `PaperDetector_YOLO` | `ch3-t1/PaperDetector_yolo.py` | YOLO 紙張偵測（Ch3 剪紙）。 |
| `BoxDistanceAnalyzer` | `ch3-t1/BoxDistanceAnalyzer.py` | 輪廓到中心點距離比計算，評估剪裁精確度。 |
| `PaperDetector_Edge` | `ch4-t2/PaperDetector_edge.py` | 彩色邊緣偵測與最大面積四邊形，評估折紙折線品質。 |
| `Ch5Game` | `ch5-t1/main.py` | 豆豆裝罐遊戲，本機執行，透過 Arduino 序列通訊計數並寫入狀態 JSON。 |
| `PDMS2Advisor` | `utils/rag_advisor.py` | RAG 智慧建議核心，管理向量庫、LLM 呼叫與快取邏輯。 |

### 後端應用層（Flask Application）

| 類別名稱 | 部署位置 | Port | 說明 |
|---------|---------|------|------|
| `FlaskApp_RunPy` | 施測端 PC | 8000 | 施測主程式，管理 session、相機、非同步分析任務派發。 |
| `FlaskApp_AdminPy` | 施測端 PC | 8001 | 管理端，提供兒童帳號與成績 CRUD、管理者帳號管理。 |
| `FlaskApp_MacWeb` | Mac Mini M2 Pro | 3000 | 分析伺服器，接收影像後派發至對應 AI 分析模組並回傳結果。 |

### 前端控制層（Frontend Controller）

| 類別名稱 | 對應 JS 檔案 | 說明 |
|---------|------------|------|
| `CameraController` | `camera.js` | 攝影機開啟、拍照、串流控制。 |
| `TaskController` | `task.js` | 任務流程控制，包含送出影像、輪詢分析結果、顯示分數。 |
| `AdminController` | `admin.js` | 管理後台的成績查詢、修改、帳號管理 UI 邏輯。 |
| `MainController` | `script.js` | 關卡選擇頁主邏輯，章節切換與頁面導航。 |
