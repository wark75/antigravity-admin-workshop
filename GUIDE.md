# Google Antigravity App 行政人員新手實戰研習（50 分鐘教案與講義）

> [!TIP]
> **給講師的課前準備建議（極重要！）**
> 本研習目標是在 **50 分鐘內** 帶校內行政同仁完成「下載 → 安裝 → 登入 → 環境設定 → 模型切換 → 指令/Skill 實作」。為避免現場網路塞車或帳號受限卡關，建議在研習前 2 天發送行前通知：
> 1. 請同仁先點選 [antigravity.google/download](https://antigravity.google/download) 預先下載安裝檔（若現場 Wi-Fi 慢，講師可準備隨身碟存放 Windows `.exe` 與 Mac `.dmg` 安裝檔）。
> 2. 請同仁確認筆電系統版本：**Windows 10 (64位元) 以上** 或 **macOS 13 (Ventura) 以上**。
> 3. 請同仁除學校 Google Workspace 帳號外，**務必記住一組個人 `@gmail.com` 帳號密碼**（以防學校網管尚未開通 Workspace 的 Antigravity 權限）。

---

## ⏱️ 50 分鐘研習時間軸總覽

| 時間 | 時長 | 單元主題 | 教學方式 | 關鍵目標 |
| :--- | :--- | :--- | :--- | :--- |
| **00–05 分** | 5 分 | **開場：認識你的 AI 行政助理** | 講解 | 理解 Antigravity 與一般網頁版 AI 的差異（能直接讀檔案、連雲端、排定任務） |
| **05–22 分** | 17 分 | **Part 1：下載、安裝、登入與環境設定** | 同步實作 | 全員完成安裝登入、選好 `Knowledge Work` 介面、建立工作區並連接 Google Drive |
| **22–32 分** | 10 分 | **Part 2：AI 模型圖文介紹與切換** | 圖解＋操作 | 聽懂 `Hydrogen` / `Neon` / `Orchestrator` 差別，學會切換模型與看額度 |
| **32–47 分** | 15 分 | **Part 3：常用指令與行政必備 Skills** | 實戰演練 | 現場操作 `/grill-me` + `/plan`、認識 `/schedule` 與 Google Workspace 外掛 |
| **47–50 分** | 3 分 | **Q&A 與課後資源** | 問答 | 解答常見疑難雜症，發放課後練習提示詞清單 |

---

## 開場（00–05 分）：為什麼行政人員需要 Antigravity？

一般的 AI 網頁聊天機器人，需要你「複製文字 → 貼上 → 再把結果複製回 Word/Excel」；而 **Google Antigravity App** 是安裝在電腦上的 **AI 桌面工作台**：
- ✅ **直接處理本機檔案**：把會議錄音逐字稿、公文草稿放進資料夾，AI 直接幫你整理成報告。
- ✅ **直接串接校內常用雲端工具**：連接 Google Drive、Docs、Sheets、Calendar，不用一直切換視窗複製貼上。
- ✅ **會反問、會規劃、還會定時提醒**：不只是回答問題，還能幫你檢查企劃盲點、排定每週自動提醒。

---

## Part 1：從零開始——下載、安裝、登入與環境設定（05–22 分）

### Step 1：下載與安裝（雙平台對照）

1. 開啟瀏覽器，前往官方下載頁：**[antigravity.google/download](https://antigravity.google/download)**
2. 依照您的電腦系統選擇對應版本下載：

| 電腦系統 | 最低系統需求 | 如何選擇下載版本 | 安裝步驟 |
| :--- | :--- | :--- | :--- |
| **Windows** | Windows 10 (64位元) 或 Windows 11 | 一般筆電/桌機請選 **x64**<br>（若為 Snapdragon 等 ARM 筆電選 ARM64） | 雙擊下載好的安裝檔，一路點選「下一步 / 安裝」即可完成。 |
| **macOS** | macOS 13 (Ventura) 或更新版本 | M1/M2/M3/M4 晶片選 **Apple Silicon**<br>舊款 Intel 晶片選 **Intel** | 雙擊 `.dmg` 檔，將 Antigravity 圖示拖曳進「應用程式 (Applications)」資料夾。 |

> [!NOTE]
> **不知道自己的 Mac 是哪種晶片，或 Windows 是不是 64 位元？**
> - **Mac**：點螢幕左上角「蘋果圖示  → 關於這台 Mac」，看「晶片」或「處理器」名稱。
> - **Windows**：按 `Win + I` 開啟「設定 → 系統 → 關於」，即可看到「系統類型（x64 / ARM64）」。
>
> *[建議實機截圖位置 1：antigravity.google/download 網頁中 Windows 與 macOS 下載按鈕標示圖]*

---

### Step 2：註冊與登入（學校 Workspace vs. 個人 Gmail 注意事項）

打開安裝好的 **Antigravity App**，畫面會出現 **Continue with Google** 按鈕，點選後會跳轉到瀏覽器進行 Google 帳號登入。

```mermaid
flowchart TD
    A["開啟 Antigravity App 點擊 Continue with Google"] --> B{"使用哪種帳號登入？"}
    B -->|"學校 Google Workspace 帳號"| C{"能否順利進入主畫面？"}
    C -->|"可以"| D["確認是否為 Starter Quota<br>（部分進階模型可能受限）"]
    C -->|"顯示無權限 / Access Disabled"| E["表示學校網管尚未在<br>Gemini Admin Console 開通"]
    E --> F["研習備案：改用個人 @gmail.com 登入"]
    B -->|"個人 @gmail.com 帳號"| G["自動取得 Free 基礎額度<br>（或使用個人 AI Pro/Ultra 訂閱）"]
    D --> H["進入首次啟動設定"]
    F --> H
    G --> H
```

> [!IMPORTANT]
> **講師提醒（學校帳號 vs. 個人帳號關鍵差異）**
> - **學校 Google Workspace 帳號**：預設可能只有基礎的 `Antigravity Starter Quota`，或被學校網管關閉權限；且學校帳號**無法**自行在 Google One 購買個人加值額度（需由網管於 `gemini.admin.google.com` 管理）。
> - **研習現場建議**：若學校帳號登入卡住，請直接改用**個人 `@gmail.com`** 登入，即可無痛完成今天所有操作！

*[建議實機截圖位置 2：Antigravity 登入畫面「Continue with Google」與授權確認視窗]*

---

### Step 3：首次啟動設定與介面導覽

登入成功後，Antigravity 會引導您進行基礎環境設定，請跟著以下 3 個動作完成：

1. **選擇介面模式（Interface Layout）**：
   - 系統會詢問您的使用角色，請行政同仁選擇 **Knowledge Work（知識工作／文書行政模式）**。
   - *（若不小心選錯，隨時可從左下角 `Settings > General > Interface Layout` 切換回來。）*
2. **認識 Antigravity App 四大核心區域**：

![Antigravity App 介面導覽圖](assets/app_layout_guide_1797926780082.jpg)

   - **① Projects（專案工作區）**：為不同業務建立專屬資料夾（例如在桌面建一個 `校務行政AI工作區` 資料夾並選取它），AI 就能讀取裡面的文件，且不會跟其他處室的資料混在一起。
   - **② Plugins（外掛與擴充功能）**：連接 Google Drive、Docs、Sheets、Calendar 等外部工具的開關。
   - **③ `/` 指令與 `@` 呼叫區**：在對話框輸入 `/` 啟動工作模式，輸入 `@` 可以直接點名資料夾裡的某份檔案或某個外掛。
   - **④ Model Selector（模型切換鈕）**：隨時切換要派哪一位 AI 助手上場。

3. **安全與權限設定小叮嚀（`Settings`）**：
   - 預設情況下，當 AI 要修改檔案或執行重要動作時，會跳出視窗請您「確認核准（Approve）」，這是最安全的保護機制，新手建議**保持預設的詢問模式（Request Review / Ask）**即可。
4. **連接 Google Drive / Workspace 外掛（加分準備）**：
   - 點選左側欄 **Plugins** → 在清單中找到 **Google Drive / Docs / Sheets / Calendar** → 點擊啟用並完成 Google 授權，待會第三部分就能直接叫 AI 讀雲端檔案！

*[建議實機截圖位置 3：在桌面建立「校務行政AI工作區」並於 Projects 選取資料夾的畫面]*
*[建議實機截圖位置 4：Plugins 頁面啟用 Google Workspace 相關外掛的畫面]*

---

## Part 2：AI 模型淺顯圖文介紹與切換指南（22–32 分）

很多新手看到下拉選單裡有好幾個模型會不知所措。其實可以把它們想像成辦公室裡**不同專長的同事**：

![AI 模型分級與行政分工圖卡](assets/models_comparison_card_1797926783646.jpg)

### 1. 三大模型定位對照表

| 模型名稱 | 辦公室角色比喻 | 特色 | 最適合的校內行政情境 | 帳號資格需求 |
| :--- | :--- | :--- | :--- | :--- |
| **Gemini 4 Hydrogen**<br>（或 **Gemini Helium**） | ⚡ **速效行政快手** | 反應最快、最省額度 | 撰寫家長通知信、會議記錄摘要、文字潤飾、表格格式整理 | **所有帳號皆可用**（含免費版與 Starter Quota） |
| **Gemini 4 Neon**<br>（或 **Gemini 4 Carbon**） | 🧠 **資深策略軍師** | 邏輯最強、思考最深 | 撰寫大型活動企劃書、跨處室法規/辦法研擬、複雜預算與數據分析 | 需付費方案（AI Pro/Ultra、Team 方案或 PAYG） |
| **Orchestrator** | 👑 **智慧總管（推薦預設）** | 先請「軍師」擬定計畫，再派「快手」執行細節 | 不確定該選哪個、或任務步驟多（例如：先分析調查結果再產出網頁看板） | 需 AI Pro/Ultra、Team 方案或 PAYG（若無則預設用 Hydrogen） |

### 2. 什麼是「思考深度（Thinking Levels）」？
在模型名稱旁，您可能會看到 **Low / Medium / High / Extra** 選項：
- **Low / Medium（預設）**：日常文書、寫信、整理大綱，選預設 `Medium` 就又快又準。
- **High / Extra**：遇到需要反覆推敲的複雜任務（例如：排定全校大型活動人力動線、檢查繁瑣的法規條文衝突），再調高思考深度，讓 AI 多想幾秒鐘。

### 3. 實務決策樹：現在該選哪個模型？

```mermaid
flowchart TD
    Q1{"手上的行政任務複雜嗎？"} -->|"簡單日常（寫信、摘要、改錯字）"| M1["選 Gemini 4 Hydrogen / Helium<br>速度快、最省額度"]
    Q1 -->|"複雜多步驟（大型企劃、分析+產出報表）"| Q2{"帳號有支援 Orchestrator 或 Neon/Carbon 嗎？"}
    Q2 -->|"有（付費 Pro / Team 帳號）"| M2["首選 Orchestrator<br>（或直接選 Gemini 4 Neon）"]
    Q2 -->|"沒有（免費 / 基礎額度帳號）"| M3["使用 Gemini 4 Hydrogen<br>並將思考深度調為 High"]
```

### 4. 如何切換模型與查看剩餘額度？（現場跟著做）
1. **切換模型**：點擊對話輸入框旁的 **模型名稱按鈕（Model Selector）** → 從下拉選單點選想使用的模型與思考深度即可，**同一個對話中途也能隨時切換**。
2. **查看剩餘額度**：點選模型選單底部的 **View Usage**，或從左側欄進入 **Settings > Models & Usage**，即可看到目前 5 小時／每週的使用進度條與重置時間。

*[建議實機截圖位置 5：對話框下方模型下拉選單（含 Thinking Levels）與 View Usage 額度進度條畫面]*

---

## Part 3：常用指令（Slash Commands）與行政必備 Skills（32–47 分）

### 觀念先釐清：`/` 指令 vs. Skills（技能）差在哪？

![行政人員常用指令與 Skills 應用地圖](assets/admin_skills_map_1797926778405.jpg)

- **Slash Commands（`/` 斜線指令）** ＝ **「工作模式開關」**：在對話框打 `/` 就會跳出選單，告訴 AI「現在要用哪種方式跟您合作」。
- **Skills & Plugins（技能與外掛）** ＝ **「專業工具箱」**：當您連結了 Google Drive、試算表或網頁開發技能，AI 就會自動知道怎麼幫您操作這些工具（也可以用 `@` 主動點名它們）。

---

### 一、五大行政神級 Slash Commands 介紹

| 指令 | 白話意思 | 行政應用場景 | 現場實作建議 |
| :--- | :--- | :--- | :--- |
| **`/grill-me`** | **「快問快答釐清需求」** | 老闆/主任交代一個模糊的任務（例如「辦一場AI研習」），但你不知道從何寫起。AI 會用選擇題一輪輪反問你，把時間、對象、預算、需求全部問清楚！ | ⭐ **必學實作** |
| **`/plan`** | **「先寫計畫書再動手」** | 在 AI 正式產出長篇企劃、網頁或整理大量檔案前，先請它列出完整執行計畫並讓你審核，避免做出來不是你要的。 | ⭐ **必學實作** |
| **`/schedule`** | **「定時任務與自動提醒」** | 設定「每週五下午 3 點整理本週待辦清單」或「活動前三天提醒檢查場地器材」，時間到自動執行！ | 講師示範設定 |
| **`/learn`** | **「把修正經驗存成永久技能」** | 只要在對話中教過 AI 一次學校格式規定（例如民國年、學校全銜落款），輸入 `/learn` 就會轉成永久 Rule 或 Skill，以後不用再重複講！ | ⭐ **必學神技** |
| **`/browser`** | **「AI 幫你上網查資料」** | 需要查詢公開網頁資訊（例如教育局最新公告、活動場地規格）或測試剛做好的活動網頁是否正常運作。 | 概念介紹 |

---

### 二、實作細節：檔案點名（`@`）、`/schedule` 排程與 `/learn` 經驗固化

![@ 點名與 /schedule 排程示意圖](assets/at_mention_schedule_ui_1797938676331.jpg)

#### 1. 公文與會議紀錄 3 步驟（`@` 精準點名）
1. **放入資料夾或拖曳上傳**：將會議逐字稿 `.txt` 或舊公文範本放進工作區。
2. **輸入 `@` 點名檔案或外掛**：例如輸入 `@會議紀錄.txt` 或 `@Google Drive`，確保 AI 讀對資料來源。
3. **下指令產出**：請 AI「*條列決議事項、負責處室與期限，並草擬給各處室的知會信*」。

#### 2. `/learn` 讓 AI 永遠記住學校規矩

![/learn 技能提案示意圖](assets/learn_command_ui_1797938673232.jpg)

- **Step 1 正常糾正 AI**：例如在對話中提醒「*不對，日期請統一用民國 115 年，結尾加上『○○國中教務處敬啟』與分機 210。*」
- **Step 2 輸入 `/learn`**：AI 會自動分析剛剛修正的關鍵，判斷要存成 **Rule（固定格式規範）** 還是 **Skill（多步驟流程）**。
- **Step 3 審核並儲存**：畫面會跳出提案卡片（Proposal），確認無誤後點選 **Approve & Save**，未來所有新對話都會自動遵守！

---

### 三、現場實作演練：用 `/grill-me` + `/plan` 搞定活動企劃與六大處室提示詞

> **💬 共同演練提示詞（請直接複製送出）：**
> `/grill-me /plan 我需要籌備下個月的「校內親職教育講座」，還要發一份給家長的邀請通知單與校內工作分配表。請先透過問答幫我釐清所有必要細節，再幫我產出完整執行計畫。`

#### 各處室專屬延伸提示詞庫
- **📚 教務處**：定期評量試務排班與檢查清單（`/grill-me /plan`）、課程計畫審查意見摘要與通知信（`gdrive` / `gdocs`）、學習扶助篩選測驗統計看板（`gsheets` + `generative_ui`）。
- **🏃 學務處**：校慶運動會晴／雨天備案（`/grill-me /plan`）、社團報名統計與未選社追蹤（`gsheets` + `/schedule`）、友善校園週活動單頁式網頁（`web-app-development`）。
- **🏢 總務處**：設備採購規格盤點（`/grill-me /plan`）、教室設備報修月報看板（`gsheets` + `generative_ui`）、每月水電消防安檢定時提醒（`/schedule` + `gcalendar`）。
- **💚 輔導室**：生涯發展／升學宣導講座企劃（`/grill-me /plan`）、親師輔導專欄文宣潤稿（`gdocs`）、匿名輔導需求問卷統計圖表（`gsheets` + `generative_ui`）。
- **👔 人事室**：新進教職員報到懶人包（`/grill-me /plan`）、法定研習時數全校催辦公告（`/learn` + `gdocs`）、每月法定研習達標率定時檢查（`/schedule`）。
- **💰 會計／出納室**：經費核銷防呆檢查表（`/grill-me /plan`）、各處室經常門預算執行率看板（`gsheets` + `generative_ui`）、每月 22 日月底關帳提醒公告（`/schedule`）。

---

### 四、校內行政人員還需要哪些好用的 Skills / Plugins？

```mermaid
flowchart LR
    A["校內行政四大場景"] --> B["公文與會議紀錄"]
    A --> C["Google 雲端資料整理"]
    A --> D["活動網頁與視覺看板"]
    A --> E["例行行政提醒與規範"]
    B --> B1["/grill-me + /plan + @檔案點名"]
    C --> C1["gdrive / gdocs / gsheets / gcalendar"]
    D --> D1["web-app-development / generative_ui"]
    E --> E1["/schedule 排程任務 + /learn 校內規範"]
```

---

## 課中排錯、資安去識別化對照與課後資源（45–50 分）

### 1. 個資去識別化前後對照（必守資安底線）
- **❌ 危險做法**：直接把教務系統匯出的完整 Excel（含 `姓名、身分證字號、家長手機`）上傳給 AI。
- **✅ 安全做法**：在 Excel 先刪除姓名、身分證與電話欄位，僅保留「`班級、學生編號（如 S01）、分數`」後再請 AI 統計或畫圖表，完全不外洩任何個資。

### 2. 常見問題快速排錯（FAQ）

1. **Q：免費帳號的額度用完了怎麼辦？**
   - A：免費版與 `Antigravity Starter Quota` 都有基礎額度，用完後畫面會顯示重置時間（Reset time）。建議日常簡單文書多使用 **Gemini 4 Hydrogen**，把高階模型額度留給複雜企劃。
2. **Q：學校 Workspace 帳號登入顯示無權限怎麼辦？**
   - A：表示學校資訊組尚未於 `gemini.admin.google.com` 開通，研習現場請直接登出並改用**個人 `@gmail.com`** 帳號登入即可完成操作。
3. **Q：點了 Plugins 卻連不上 Google Drive？**
   - A：請確認您當時登入 Antigravity 的 Google 帳號與您要讀取的 Google Drive 屬於同一個帳號，並檢查授權視窗是否有彈出被瀏覽器封鎖。

### 官方學習資源
- 官方下載頁：[antigravity.google/download](https://antigravity.google/download)
- 官方說明文件（支援繁體中文切換）：[antigravity.google/docs/getting-started/?hl=zh-tw](https://antigravity.google/docs/getting-started/?hl=zh-tw)
- 模型介紹文件：[antigravity.google/docs/models](https://antigravity.google/docs/models)
