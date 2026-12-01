# oh-my-codex 工程 wiki

這裡給想**改這個專案**的人看。只想使用的話，看 [README](https://github.com/ijustwanthighergrade/oh-my-codex/blob/main/README.zh-TW.md) 就好。

## 這個專案是什麼

Codex CLI（OpenAI 的命令列 AI 助手）的兩個外掛（plugin，加在主程式上的功能）：

| 外掛 | 做什麼 |
| --- | --- |
| oh-my-knowledge | 把學到的事存成本機的知識頁，下次提問前先查 |
| oh-my-status | 畫面下方的狀態列：模型、資料夾、分支、用量 |

oh-my-knowledge 移植自 [oh-my-claude](https://github.com/sw-willie-wu/oh-my-claude)，2 支腳本來自 [oh-my-agy](https://github.com/ChangChunCheng/oh-my-agy)。來源與授權見 [UPSTREAM.md](https://github.com/ijustwanthighergrade/oh-my-codex/blob/main/UPSTREAM.md) 與 [NOTICE](https://github.com/ijustwanthighergrade/oh-my-codex/blob/main/NOTICE)。

## 從哪裡看起

| 我想 | 看這裡 |
| --- | --- |
| 開始改程式、跑測試、發佈 | [開發指南](開發指南) |
| 知道 Codex 與 Windows 有哪些坑 | [Codex 與 Windows 的坑](Codex-與-Windows-的坑) |
| 看懂整個系統怎麼運作 | [系統流程圖](https://github.com/ijustwanthighergrade/oh-my-codex/blob/main/docs/architecture.md)（8 張圖） |
| 知道某個做法的理由 | [決策紀錄](https://github.com/ijustwanthighergrade/oh-my-codex/blob/main/docs/decisions.md)（D-001～D-041） |
| 看測試證據 | [測試紀錄](https://github.com/ijustwanthighergrade/oh-my-codex/blob/main/docs/testing.md) |

細節以 repo 裡的 `docs/` 為準，它會跟程式一起更新；wiki 只放入口和整理過的經驗。
