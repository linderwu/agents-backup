每6小時自動追蹤 ultraworkers/claw-code、openclaw/openclaw、NVIDIA/NemoClaw upstream 進度，並同步更新 llm-wiki。

請執行以下流程：
1. 先pull本地的code儲備（路徑一律為 /home/node/.openclaw/workspace/llm-wiki/raw/code/）：
   - research-claw-code（claw-code）
   - research-openclaw（openclaw）
   - nemoclaw（NemoClaw）
   先各自 git fetch upstream 確認 up-to-date，若有落後明顯註記。
2. 取得 claw-code 的 upstream/main、upstream/dev/rust 最新 commit（各3-5則），並標記 commit 日期與主題
3. 取得 OpenClaw 的主要分支最新 commit（至少 main），並標記 commit 日期與主題
4. 取得 NemoClaw 的 upstream/main 最新 commit，並標記 commit 日期與主題
5. 產出精簡對照摘要：
   - claw-code 各 branch 最新 commit 重點
   - OpenClaw 最新 commit / release / 文件重點
   - NemoClaw 最新 commit / release / 文件重點
   - 三邊是否出現相似方向
6. 將摘要送回 Discord 頻道（1482374570278129724），方便持續追蹤。