# leverage-balance-sheet-tw


> **使用前請注意**：本 skill 配合阿良的「正二資產負債表」試算表使用，該試算表為阿良 YouTube 頻道會員專屬內容。請先至阿良的 YouTube 頻道加入會員取得試算表，再使用本 skill 協助填寫。本 repo 不包含、也不散布該試算表檔案。

阿良正二人生使用試算表 Skills｜協助填寫、更新、檢查正二資產負債表

給 AI 助理用的 skill：把你的持股、現金、借款正確填進「正二資產負債表」試算表，並解讀總曝險、加碼級距等結果。支援 00631L、00685L、美股、現金、信貸、房貸、股票質押。

## 安裝

### 方法一：Claude Code plugin（推薦）

在 Claude Code 裡執行：

```
/plugin marketplace add JuntinWu/leverage-balance-sheet-tw
/plugin install leverage-balance-sheet-tw
```

安裝後直接跟 AI 說「幫我填正二資產負債表」，它就會照指南詢問你的持股與借款並填入。

### 方法二：手動複製 skill

1. 下載本 repo 的 `skills/leverage-balance-sheet-tw/SKILL.md`
2. 放進你的 skills 目錄（Claude Code 預設 `~/.claude/skills/leverage-balance-sheet-tw/SKILL.md`）
3. 重新啟動 AI 助理即可使用

### 方法三：直接給 AI 讀

把 `SKILL.md` 的內容貼給任何 AI 助理（ChatGPT、Claude、Gemini 皆可），再提供你的試算表連結與持股資料，它就能照指南協助填寫。

## 使用前準備

1. 一份你自己的「正二資產負債表」試算表副本（不要改別人的原始檔）
2. 各檔持股張數（00631L、00685L、美股等）
3. 現金：加碼金、緊急預備金
4. 借款目前餘額：信貸、房屋增貸、股票質押、理財型房貸

## 它會幫你做什麼

- 單位換算不填錯（千元 / 萬元 / 張）
- 先讀現況再寫入，用欄列標題核對位置
- 檢查公式與殘留數字
- 解讀總曝險倍數、加碼級距與資產負債狀況

## 內容

- `skills/leverage-balance-sheet-tw/SKILL.md` — 填寫指南本體
- `.claude-plugin/plugin.json` — plugin 設定

## 注意

本 skill 僅協助填寫與解讀試算表，不構成投資建議。借款與槓桿有風險，請依自身財務狀況評估。

## 相關工具

- [passbook-chart（存摺買賣點）](https://github.com/JuntinWu/passbook-chart)：匯入集保 e存摺 PDF，在 K 線圖上標出自己的買進、賣出點位，含分價買賣量、均價線與加碼計畫。填表用本 skill，看買點與加碼位置用它。

更多槓桿投資工具見[工具組入口](https://juntinwu.github.io/leverage-toolkit-tw/)。
