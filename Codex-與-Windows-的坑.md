# Codex 與 Windows 的坑

都是這個專案實際遇到的，環境是 Codex CLI 0.172.0 與原生 Windows 11。Codex 改版後可能不同。D 開頭的編號見[決策紀錄](https://github.com/ijustwanthighergrade/oh-my-codex/blob/main/docs/decisions.md)。

## Codex

| 現象 | 原因 | 我們的做法 |
| --- | --- | --- |
| 外掛升級後 hook（Codex 在固定時間點自動執行的小程式）默默不執行 | 外掛的檔案一改，就要重新信任 | 每次 hook 執行都留下版本，狀態列與 doctor 會提醒（D-011） |
| `PreCompact` 不能叫 AI 做事 | Codex 的限制 | 用 `PostModelRequest` 記用量，再由 `Stop` 要求交接（D-009） |
| `.mcp.json` 裡的 `${PLUGIN_ROOT}` 沒有被換掉 | Codex 不處理 | 用 `"cwd": "."` 與相對路徑（D-032） |
| 狀態列的程式讀不到 `CODEX_HOME` | Codex 只傳指定的環境變數 | 在 `env_vars` 列出來（D-032） |
| 狀態列內容被拒收，之後不再更新 | 0.172 接受的寫法比規格少 | 只用確定可用的寫法，送出前檢查（D-024、D-033） |
| 連續的空白被壓成一格 | Codex 的顯示方式 | 用不換行空白（U+00A0） |
| 狀態列偶爾停住 | 每次讀取只有 1 秒，啟動程式會卡住 | 先回答，再啟動 git 與帳號查詢（D-039） |
| Stop hook 輸出空白被當成錯誤 | Codex 要求 JSON | 沒事也輸出 `{}`（D-023） |

## Windows

| 現象 | 原因 | 我們的做法 |
| --- | --- | --- |
| hook 全部沒反應 | PowerShell 裡的 `bash` 可能是 WSL | 從 `git.exe` 的位置找 Git Bash（D-016） |
| Git Bash 在 `mxc` 沙箱（限制程式能動哪些檔案的保護區）裡啟動失敗 | 最可能是沙箱不准它建立系統物件，沒有追到確切的那一行 | 第一次就請求在沙箱外執行，直接呼叫腳本（D-034） |
| 指令裡的雙引號不見了 | PowerShell 5.1 呼叫外部程式時會吃掉 | 多行指令改成腳本，只用單引號（D-041） |
| 讀檔時中文變亂碼 | PowerShell 5.1 預設不用 UTF-8 | 讀檔加 `-Encoding UTF8`（D-041） |
| `codex` 被擋下 | PowerShell 的執行原則擋 `.ps1` | 改打 `codex.cmd` |

## 測試與驗證

| 教訓 | 例子 |
| --- | --- |
| 測試全過不等於真機可用 | 狀態列 23 個測試全過，真的 Codex 卻無法啟動 |
| 測試要走使用者真正的路 | 單元測試直接用 bash，沒發現 PowerShell 會吃引號 |
| 重現使用者真正的 PATH | 從 Git Bash 啟動 PowerShell，重現不了 WSL 的問題 |
| 偶爾失敗先當成真問題 | 計時測試偶爾失敗，加壓後發現狀態列真的會卡住 |
| 測試的句子也會讓結果失真 | 叫 AI「回答知道了」，就跟交接的要求衝突 |
| 擋下來不等於沒留下 | commit 被擋下，金鑰卻已存成 git 物件（D-040） |
| 要有對照組 | 兩句只差一個觸發詞，才分得出 AI 是不是因為提醒才去查 |
