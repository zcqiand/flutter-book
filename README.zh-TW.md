# Flutter 從入門到專案實踐 - 程式碼清單

[English](README.md) | [日本語](README.ja.md) | [简体中文](README.zh-CN.md) | 繁體中文 | [Deutsch](README.de.md) | [Español](README.es.md)

## 關於本書

《Flutter 從入門到專案實踐》是一本錨定當前穩定口徑寫作、面向工程化實戰的 Flutter 跨端開發教程書：基於 Flutter 3.4x stable + Dart 3，覆蓋 Material 3 預設主題、Impeller 預設渲染引擎、records/patterns 等代際特性，正面填補中文 Flutter 內容約 3-4 年的版本真空。全書以「一切皆 Widget + 約束下行佈局 + UI=f(state)」為核心心智模型，從 Dart 前置補課起步，走到狀態管理、導航、網路與測試的工程化主線，最終在兩個凍結 tag 的真實案例倉上完成 Android/Web 雙端專案實踐收官。正文不釘具體補丁號，版本口徑以案例倉凍結 pubspec 實測為準，版本漂移記入附錄說明。

全書 32 章四卷：卷一基礎篇——建立 Flutter 的心智模型（環境搭建、Widget 模型、Material 3、列表渲染），卷二進階篇——生命週期、佈局原理與元件設計（約束下行、非同步併發、動畫與效能控制），卷三綜合能力篇——路由、資料、狀態與質量保障（go_router、dio、Riverpod 與四方案選型決策、三層測試與 CI 門禁），卷四專案實戰篇——從跨端工程到兩個真實可跑專案（平臺通道、構建釋出、後端聯調、舊版遷移，交付實驗室管理系統與 SaaS 多租戶多應用身份平臺兩個 Flutter 客戶端）。你有任意一門程式語言的基礎語法、會用指令列即可開讀；Android/iOS 原生工程師可從第 20 章跨端方案對比切入，前端/後端工程師可從第 13、15 章切入。

## 本書特點

**第一，版本基線鎖定，程式碼可執行。** 全書示例基於 Flutter 3.4x stable + Dart 3 編寫並實測，版本口徑以配套倉庫的鎖定記錄為準；Material 3、Impeller、records/patterns 等代際特性全部納入正文——學到的程式碼在當前 SDK 上跑得起來，不是歷史教材。

**第二，雙真實案例倉貫穿，終點不是示範小工具。** 卷四 8 章案例實戰落在兩個凍結 tag、測試全綠的企業級倉上：實驗室管理系統客戶端（原生登入、401 會話守衛、接樣單 CRUD、流程引擎七階段）與 SaaS 多租戶多應用身份平臺客戶端（多租戶、RBAC 授權鏈、OAuth 應用整合、CI 迴歸與生產釋出），按 README 啟動即可在 Android/Web 雙端跑通，無需第三方 API Key。

**第三，決策導向：每處選型都有依據。** 狀態管理 setState/InheritedWidget/Riverpod/Bloc 四方案同題共答，產出一張含 AI 友好度新維度的選型決策表；Flutter/React Native/KMP 跨端方案對比同樣實測產出——「在什麼場景選什麼方案」是全書反覆訓練的判斷力。

**第四，一碼多端全鏈路。** Android/iOS/Web 多平臺差異、平臺通道、flavors 多環境、l10n 國際化、簽名釋出與 CI 部署一站式覆蓋；案例倉的「CI 迴歸 → Web release → Docker 靜態容器 → VPS 部署」生產鏈路在書中完整呈現。

**第五，每章交付物導向，教學故意失敗。** 學完一章的檢驗標準，是該章的可執行成果你是否獨立做出來了；高頻事故（無 key 狀態錯位、忘記 dispose 的記憶體洩漏、元件銷燬後的非同步競態）設專門「故意失敗」環節——先親手復現，再親手修復，坑踩在書裡就不踩在你的專案裡。

**第六，契約驅動的企業級前後端鏈路。** TypeSpec 契約 → dart-dio 生成客戶端 → token 注入攔截器 → 401 會話守衛——這條真實聯調鏈路完整呈現在第 22 章與兩個案例倉中，與後端倉同源對齊，是市面 Flutter 教程極少覆蓋的工程化深水區。

## 案例倉庫

| 倉庫名 | 說明 |
| :--- | :--- |
| lab-management-system-flutter @ v0.2.1-20261011 | 建築工程實驗室管理系統的 Flutter 客戶端（Web 開發埠 5208），第 24-27 章貫穿專案：原生登入與 401 會話守衛、接樣單業務 CRUD、流程引擎七階段、測試與交付 |
| saas-identity-platform-flutter @ v0.2.2-20261010 | SaaS 多租戶多應用身份平臺的 Flutter 客戶端（Web 開發埠 5108），第 28-31 章貫穿專案：SaaS 架構與多租戶、角色與選單授權、成員管理與應用整合、聯調驗收與生產釋出 |

> 配套案例倉庫為獨立可跑的真實工程，均以凍結 tag 釋出、與書稿章節錨定，clone 後切到對應 tag 即可按章跟跑；倉庫地址隨本書配書資源公佈。

## 程式碼清單說明

本書所有程式碼清單均收錄於本目錄，對應書稿中「程式碼清單 N-M」標題塊。

### 執行環境

```bash
# Flutter SDK 安装与自检（全书实测锚定 Flutter 3.47.6 stable + Dart 3.13.5，第 2 章含环境搭建专节）
flutter doctor    # 目标：全绿
flutter --version
git --version
# 目标平台：Android + Web（编辑器 Android Studio / VS Code 任一，Web 端需 Chrome）
# 中国大陆网络可设置镜像 PUB_HOSTED_URL / FLUTTER_STORAGE_BASE_URL（设置方法见案例仓 README）
# 案例卷（第 24-31 章）：克隆双案例仓库后切到冻结 tag（仓库地址随本书配书资源公布）
git checkout v0.2.1-20261011   # lab-management-system-flutter（第 24-27 章）
git checkout v0.2.2-20261010   # saas-identity-platform-flutter（第 28-31 章）
flutter create --platforms=android,web .   # 生成平台目录（每仓一次）
flutter pub get
flutter run -d chrome --web-port 5208      # saas-identity-platform-flutter 为 --web-port 5108
# 与后端联调的 API 地址经 --dart-define=API_BASE_URL=... 传入，逐章说明见卷四
```

### 目錄結構

```
src/
├── 代码清单1-* … 代码清单31-*   # 第 1-31 章，共 161 个清单文件（命名「代码清单N-M_ 描述.扩展名」）
└── extracted_code_manifest.json   # 全部清单索引（title/lang/chapter_file/line/extracted_file/source）
```
