# 運用 AI 技術判別精細動作之早期遲緩篩檢系統 — 物件導向設計文件

**系統全名：** AI-based Early Screening System for Fine Motor Developmental Delay Identification  
**系統代號：** FMD_AI_Screener  
**團隊成員：** 洪偉城、林政維、呂昊宸、林宛瑩  
**指導教授：** 趙一平教授  
**文件版本：** v1.0（2026-05-27）  
**原始專案：** [WeiChengTW/FMD_AI_Screener](https://github.com/WeiChengTW/FMD_AI_Screener)

---

## 系統簡介

本系統針對偏鄉地區兒童精細動作發展遲緩篩檢資源不足的問題，設計一套可攜式、遊戲化的評量工具。以 PDMS-2（皮巴迪動作發展量表第二版）為評分基準，整合 YOLO 物件偵測、SAM 影像分割、TensorFlow 分類與 RAG 智慧建議等 AI 技術，讓衛生所人員無需職能治療師在場即可完成篩檢，並自動生成個人化居家練習建議。

**系統架構：** 三層式架構（施測端 PC / Mac Mini 分析伺服器 / MySQL 資料庫），透過 Tailscale VPN 安全通訊。

**評測任務：** 17 個 PDMS-2 子關卡，涵蓋積木建構（Ch1）、圖形描繪（Ch2）、剪紙（Ch3）、折紙（Ch4）、儀器量測（Ch5）。

---

## 物件導向設計文件（OO Course Deliverables）

本節為物件導向程式設計課程期末專題的 OO 設計文件，依課程第四章至第八章規範撰寫。  
所有 UML 圖表使用 **Mermaid 語法**，可在 GitHub 直接渲染，或於 VS Code 安裝 [Markdown Preview Enhanced](https://marketplace.visualstudio.com/items?itemName=shd101wyy.markdown-preview-enhanced) 後匯出 PDF。

### 文件清單

| 文件 | 章節 | 說明 |
|------|------|------|
| [docs/ch04-vocabulary.md](docs/ch04-vocabulary.md) | 第四章 | **詞彙表** — 25 個系統核心術語，含中英文名稱、定義與備註 |
| [docs/ch05-use-case-diagrams.md](docs/ch05-use-case-diagrams.md) | 第五章 | **使用案例圖** — 6 個主要功能域，對應 6 張 Mermaid 使用案例圖 |
| [docs/ch06-use-case-descriptions.md](docs/ch06-use-case-descriptions.md) | 第六章 | **使用案例描述** — 6 組使用案例，每組含 1 張正常情節與 1–2 張例外情節，共 14 張描述表 |
| [docs/ch07-activity-diagrams.md](docs/ch07-activity-diagrams.md) | 第七章 | **活動圖** — 對應 6 張使用案例的完整活動流程（Mermaid flowchart） |
| [docs/ch08-class-diagram.md](docs/ch08-class-diagram.md) | 第八章 | **類別圖** — 系統完整 OO 類別架構，含資料實體層、AI 分析服務層、後端應用層、前端控制層 |

---

## 使用案例功能域總覽

| UC | 功能域 | 主要執行者 | 簡述 |
|----|--------|-----------|------|
| UC-01 | 進行精細動作測驗 | 施測者、兒童 | 妙妙屋情境化測驗，完成 17 個 PDMS-2 子關卡 |
| UC-02 | AI 影像分析與評分 | AI 分析引擎（Mac Mini） | YOLO → SAM → TF / 幾何規則，輸出 0–2 分 |
| UC-03 | 查看成績報告 | 家長、施測者、管理者 | 分項得分、標註影像、家長版報告 |
| UC-04 | 生成 AI 居家建議 | PDMS2Advisor（RAG） | ChromaDB + LLM 生成個人化練習建議 |
| UC-05 | 兒童帳號與成績管理 | 管理者 | 兒童帳號 CRUD、成績手動修改 |
| UC-06 | 系統設定與機器管理 | 超級管理者、施測者 | 攝影機 ROI 校正、管理者帳號設定 |

---

## 類別架構層次

```
資料實體層   UserList / ScoreRecord / TaskResult / AdminUser / MachineConfig / AIAdviceHistory
AI 服務層    PyramidChecker / StairChecker / Analyze_graphics / PaperDetector_YOLO / Ch5Game / PDMS2Advisor
後端應用層   FlaskApp_RunPy (port 8000) / FlaskApp_AdminPy (port 8001) / FlaskApp_MacWeb (port 3000)
前端控制層   CameraController / TaskController / AdminController / MainController
```
