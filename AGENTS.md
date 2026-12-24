# Wayne's Playground 工作入口

本檔適用整個 repo。專案共用 Laravel 12 後端與 Vue 3／Vite 前端。治理任務限獲准文件，額外的業務、架構、CI 或部署變更需另獲授權。

## 開始工作

1. 確認工作目錄與 `git status --short --branch`。核對全域與專案實際載入的指示，用 `rg --files --hidden` 檢查目標路徑的 `AGENTS.override.md` 和 `AGENTS.md`。預設排除 `.git`、`backend/vendor`、`backend/storage`、`frontend/node_modules`、`frontend/dist`、二進位資產、備份及歷史報告。
2. 寫清楚目標、範圍、禁止事項與可觀察的驗收條件。只讀調查或審查只回報發現。治理長報告須獲授權，寫到 `docs/codex/evidence/` 指定任務子目錄。保留既有變更，刪除、覆蓋、重建資料、`migrate-fresh`、`docker compose down -v` 等操作要確認精確目標、回復方式與明確授權。
3. 對需求、權限、工具結果、Git 或審核有疑問時，先做一次可逆的針對性查證。仍不確定就停止改動，直接問使用者，說明已知、未知與影響。沉默不算批准。

## 按任務選讀

| 觸發時機 | 先讀的文件或章節 |
| --- | --- |
| 選驗證、判斷完成、失敗、詢問或升級 | [判斷與最低驗證](docs/codex/decision-rubric.md)。產品改動另查 [專案說明](README.md) 與受影響的 [後端](backend/README.md) 或 [前端](frontend/README.md) |
| 功能寫入前，或準備分支、commit、推送、合併、發佈 | [Git 協議](docs/codex/git-review-release-protocol.md) 的對應段落。功能另讀驗證表 |
| 拆解、選模型、等待或取得第二意見 | [調度守則](docs/codex/dispatch-playbook.md)。實際派工或送審才取 [對應模板](docs/codex/dispatch-templates.md) |
| 修改指示、制度或教訓 | 先讀 [維護協議](docs/codex/maintenance-protocol.md)。核心決策修改須派不繼承原對話的 agent 或交由獨立新對話按 [獨立審查](docs/codex/adversarial-review-prompt.md) 執行，最多兩輪修正 |

只有查歷史或交接時才讀 [診斷](docs/codex/harness-diagnosis.md)、[教訓](docs/codex/lessons.md)、[交接信](docs/codex/future-session-letter.md) 的相關段落。`docs/codex/archive/`、`docs/codex/evidence/` 與備份不用作現行指示。

## Git 權限

- 每功能從使用者確認的 `develop` 基底開獨立分支，如 `feat/tarot-reading`、`fix/lottery-prize-amount`。禁止在 `main`、`master`、`develop` 或共用分支實作功能。純治理不算功能，也不混入功能分支。
- 新分支採 `<type>/<english-kebab-case-summary>`。一般 commit 採 `<type>(<scope>):<中文摘要>`，如 `feat(ui):頁面更改`。舊歷史不回溯改寫。分類或命名先查歷史，仍有疑問就問。
- 每次 `git push` 前列本地分支、remote、目標 ref、完整 SHA、差異摘要、驗證與風險。使用者明確批准該次推送後才可執行一次。SHA、目標或參數改變就重新送審。
- 使用者明確確認確切功能 SHA 審核完成後，只能自主合併到本地 `develop`。策略不明或有衝突就問。合併後重驗，推送 `develop` 要以新 SHA 另行送審。
- `develop` 到正式 `main` 只由使用者親自合併。Codex 不合併或推送到 `main`。tag、release、共享／正式部署及套件發布另需使用者明確批准。

## 驗證與收尾

- 修改治理檔前保存 Git 基線。原有未提交變更或未追蹤檔先依維護協議備份。逐檔修改後立即回讀並核對引用。有 Git 基線跑 `git diff --check`，另核對暫存區與新檔。
- 記錄失敗命令、exit code、錯誤與原因。暫時或權限問題調整條件後只重試一次，同策略失敗兩次必須換路。推理誤判立即升級或取第二意見。等待逾時不算執行失敗。
- 必要驗證全通過才能宣稱完成。回報實際變更、命令或人工步驟、結果與未驗證項。相關跳過、未執行或不等價替代都保留限制。只依本次可查證的工具、模型、權限與結果作判斷。
