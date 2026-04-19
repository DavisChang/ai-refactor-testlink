# TestLink 重構研究 Wiki

這個 wiki 編譯 `raw/testlink-code` 的程式碼與文件，目標是完整理解 TestLink 既有功能，並規劃以 React / Next.js / PostgreSQL 重構。

## 主要頁面

- [[source-testlink-code|Source TestLink Code]]：原始碼來源摘要與目錄責任。
- [[architecture|Architecture]]：現有 PHP/Smarty/ADODB 架構與請求流程。
- [[domain-model|Domain Model]]：PostgreSQL schema、核心實體與關聯。
- [[database-schema|Database Schema]]：PostgreSQL 資料表分群與遷移注意事項。
- [[feature-inventory|Feature Inventory]]：功能盤點與使用者工作流。
- [[workflow-map|Workflow Map]]：legacy PHP 模組到產品工作流的對照。
- [[api-and-integrations|API and Integrations]]：REST、XML-RPC、Issue Tracker、Code Tracker、OAuth/LDAP 等整合面。
- [[migration-plan|Migration Plan]]：Next.js / React / PostgreSQL 重構策略與切分順序。
- [[open-questions|Open Questions]]：尚需深入驗證的問題。
- [[log]]：操作日誌。

## 快速結論

TestLink 是一套 web-based test management and execution system。核心能力包括測試專案、測試套件、測試案例與版本、測試計畫、build、platform、執行結果、需求管理、需求覆蓋、報表、權限、外部 issue tracker、API 與外掛。

重構時應先保留 PostgreSQL 領域模型的核心語意，尤其是 `nodes_hierarchy` + `node_types` 的樹狀節點設計，再逐步把 legacy PHP page controller 拆成 typed domain services、API routes/server actions 與 React 工作台。

## Raw Source

- `raw/testlink-code/`

## Wiki 操作

本 wiki 遵循根目錄 `AGENTS.md`：

- `wiki-init`：初始化 wiki。
- `wiki-ingest`：攝入新來源。
- `wiki-query`：依 wiki 回答問題。
- `wiki-lint`：健康檢查。
- `wiki-update`：更新既有頁面。
