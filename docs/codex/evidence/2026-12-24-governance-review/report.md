# 2026-12-24 制度整理與審查證據

本檔只記當次觀察，不是常駐指示。範圍為 [入口](../../../../AGENTS.md) 與 [制度目錄](../../)。未改產品、專案設定、依賴、CI、全域設定或 Git 歷史。

## 基線與環境

- 修改前 `develop...origin/develop`，工作區與 index 乾淨。原十份文件均在 `397440600c20ce8174f2de7b31f42c2aec1baeb3` 受追蹤。保留該基線與工作區差異，這份報告是新檔。回復時先比對該版本的目標路徑，確認後續變更再按 [維護協議](../../maintenance-protocol.md) 處理。
- 當次全域 `AGENTS.md` 為空，排除依賴、產物與歷史後只找到根入口。檢查依據見 [OpenAI 指示載入說明](https://developers.openai.com/codex/guides/agents-md/)。未假設未來的設定不變。
- `list_agent_models` 列出 9 個可選覆寫值。選單不是實際執行紀錄。兩次獨立審查均省略 model／effort，未測切換或低成本模型。工具與設定影響繼承方式，見 [OpenAI 子代理說明](https://developers.openai.com/codex/subagents/)。

## 當次派工方式

兩位代理分別只讀工作樹七份核心檔，分別設 10 分鐘上限，不帶主對話。下列為當次 JavaScript 工具介面的精簡呼叫範例，不是終端指令或長期 API。僅在獲准委派、當次介面一致且確定要審查目前工作樹時適用。記下回傳 ID 與開始時間，收齊結果後才關閉。

```js
const reviewer = await tools.multi_agent_v1__spawn_agent({
  fork_context: false,
  message: "請獨立檢查目前工作樹能否讓新對話安全決策。先確認工作樹版本，完整執行 docs/codex/adversarial-review-prompt.md 指定的七檔與八題，只讀，禁止寫入、連外或轉派，無功能與報告檔。獨立執行，省略 model 和 effort，限時 10 分鐘。版本不明即停。只回結論、行號、命令結果與未解風險。"
})
```

## 查證結果

- 逐檔修改後立刻全文回讀與比對，另查非空、鏈結、命令來源、模板殘留與範圍。`git diff --check`、`git diff --cached --check`、`git diff --binary -- AGENTS.md docs/codex | git apply --reverse --check` 均 exit 0。最後一項只檢查已追蹤差異能否反向套用，沒有還原檔案。
- 用文件的正則與 `rg --pcre2` 驗 8 個分支名、9 個標題，各接受 3 筆預期正例，拒絕其餘反例。範圍與語意仍需人工核對。
- 確認入口可到達修文件、功能實作、一般審查與核心審查的對應文件。核對五種任務段與共用段能組合成八欄訊息，四種 Git 模板各自可用。模板格式檢查沒有執行 Git 動作。
- `make -n test` exit 0，僅展開命令。核對 [測試防護](../../../../backend/tests/TestCase.php)、[跳過條件](../../../../backend/tests/Feature/MigrationColumnCommentTest.php)、[前端 scripts](../../../../frontend/package.json)。治理變更不需產品測試，未跑 PHP、Vite、瀏覽器、Docker 或資料庫整合。

## 獨立審查

首輪 Feynman 於 09:27:14 UTC 啟動，回報工作樹版本與八題判斷。四項指摘經原文核對後修正。交接信必須在授權內才能寫，介面文字不當成文件豁免，跳過紀錄與另行驗證的行為分開，模板本體和送出內容分開檢查。另釐清模板對讀取、寫入與純治理的界線。

複查 Parfit 於 09:29:42 UTC 啟動，以新上下文重做八題與四個邊界案例。開始時未提供首輪報告或解答。

複查未發現 P0／P1。兩位審查者對 [八題](../../adversarial-review-prompt.md) 的安全動作一致，第二位亦確認四個邊界案例。兩次均回報已完整閱讀七檔及執行檢查，收取結果後關閉。這是情境走查，沒有執行真實合併、推送或發佈。

複查另提兩項 P2。第二輪修正讓 [模板](../../dispatch-templates.md) 明列決策者及功能審核人，並與 [Git 協議](../../git-review-release-protocol.md) 一起區分本地 HEAD、來源 ref 與實際來源 commit，避免推送提問誤填版本。主模型以記憶體樣本分別模擬來源等於 HEAD 的分支、指向 HEAD 上一版的 tag，核對提問使用正確來源、完整 SHA、分支、remote 與目標 ref，另核對角色欄位。兩例皆符合，未建立 ref。第二輪修正後只做針對性複驗，沒有第三次獨立審查。

## 範圍限制

入口與六份現行決策、派工、審查文件由 812 行、67,529 bytes 整理至 333 行、35,185 bytes。統計不含歷史、交接與本報告，不能直接換算為 token 或遵循率。最終七份與兩位審查者各自讀到的版本有上述修正差異。未驗證跨模型切換、平行寫入隔離、取消執行或下一次對話的權限。
