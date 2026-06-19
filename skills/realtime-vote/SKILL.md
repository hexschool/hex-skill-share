---
name: realtime-vote-builder
description: 引導式技能 — 帶一個人（學生或 AI agent）從零做出「掃 QR 即時投票、投影幕即時看結果」的系統。純前端 + Firebase Realtime Database，無自建後端。讀完這份文照步驟走，就能做出可上線的成品。Do not use when：要做有帳號/權限的正式產品級投票（需登入+後端驗票，超出本範圍）、不是即時需求的表單問卷（用 Google Forms 即可）、或要做選舉等級防刷票（本技能只到課堂等級防護）。
---

# realtime-vote-builder · 引導式即時投票建置

## 這份文怎麼用

**你（讀者）照下面 8 步順序做，每步做完先過「✅ 驗證」再進下一步。** 卡關時回頭看該步的驗證點，不要硬往下衝。所有 code 都可直接複製。

成品：投票頁（學生手機）＋主持端（投影幕，即時長條圖＋QR），50 人同投即時同步。

## 一步步引導執行協定（HARD-GATE）

本技能是**闖關式**：一次只帶一關，過了該關的「✅ 驗證」才解鎖下一關。AI agent 帶人時務必遵守：

- **一次只給一步** — 不要把 8 步一次倒給學生。講當前這步、讓他做、收結果。
- **HARD-GATE** — 該步「✅ 驗證」沒過 = **不准進下一步**。卡住就停在原地排查，回看驗證點，不要硬往下衝。
- **要學生回報才放行** — 每步做完，請他貼出驗證結果（curl 回傳 / DB 內容 / 截圖），確認過了再說「✅ STEP N 過關，下一步是…」。
- **缺 `databaseURL` 直接停** — STEP 1 沒拿到 databaseURL 就停住索取，不往下、不自編網址。
- **報進度** — 每過一關回報走到第幾關，讓學生知道在哪、還剩幾步。

> 人類自己讀也一樣：**照順序、每步先過驗證再往下**，不要跳關。

## 主動執行政策（給協助的 AI agent）

- **直接做**：建檔、貼 code、跑本機伺服器、curl 驗證資料庫、部署。
- **先問人**：要不要加固安全（L1+）、要不要綁自訂網域、要不要做 p5 動畫版。
- **停下來等**：拿不到 Firebase config 的 `databaseURL`（缺它無法即時，不要瞎猜網址）。

---

## STEP 1 · 開 Firebase 專案與資料庫
- **Input**：一個 Google 帳號。
- **動作**：
  1. Firebase Console → 建立專案
  2. 左側 Build → **Realtime Database** → 建立資料庫（地區選離你近的，如新加坡）→ 先選「測試模式」
  3. 專案設定 → 你的應用程式 → 點 `</>` 註冊「網頁應用程式」→ 複製 `firebaseConfig`
- **Output**：一段 `firebaseConfig`。
- **✅ 驗證**：config 裡**必須有 `databaseURL`** 那行（長得像 `https://xxx-default-rtdb.firebaseio.com`）。**沒有 = Realtime Database 沒開成，回去開**，不要往下走。

## STEP 2 · 建立檔案結構
- **動作**：建一個資料夾，裡面 `public/` 放三個檔：
  ```
  專案/
    public/
      index.html          投票頁（學生）
      host.html           主持端（投影幕）
      firebase-config.js  連線設定
  ```
- **✅ 驗證**：三個檔都在 `public/` 底下。

## STEP 3 · 接上資料庫 `firebase-config.js`
- **Input**：STEP 1 的 config。
- **code**：
  ```js
  import { initializeApp } from "https://www.gstatic.com/firebasejs/12.15.0/firebase-app.js";
  import { getDatabase } from "https://www.gstatic.com/firebasejs/12.15.0/firebase-database.js";
  const firebaseConfig = { /* 貼上你的，確認有 databaseURL */ };
  export const db = getDatabase(initializeApp(firebaseConfig));
  ```
- **✅ 驗證**（用命令列直接測讀寫，不用開瀏覽器）：
  ```bash
  URL="<你的 databaseURL>"
  curl -s -X PUT "$URL/poll/_t.json" -d '"ok"'    # 應回 "ok" = 可寫
  curl -s "$URL/poll/_t.json"                       # 應回 "ok" = 可讀
  curl -s -X DELETE "$URL/poll/_t.json"             # 清掉
  ```
  回 `"ok"` = 連線與規則 OK；回 `Permission denied` = 規則沒開，回 STEP 1 確認測試模式。

## STEP 4 · 投票頁 `index.html`（訂閱 + 寫票）
- **核心概念**：兩段 code 就夠 — **訂閱**即時更新、**原子累加**寫票。
  ```js
  import { db } from './firebase-config.js';
  import { ref, onValue, update, increment } from "https://www.gstatic.com/firebasejs/12.15.0/firebase-database.js";

  // 訂閱：任何人改 /poll，這裡就被叫一次
  onValue(ref(db,'poll'), snap => render(snap.val()));

  // 投票：原子累加，50 人同點不會算錯
  async function vote(optionKey){
    await update(ref(db), { [`poll/options/${optionKey}/votes`]: increment(1) });
  }
  ```
  - `render(poll)` 自己畫：題目 + 每個 `poll.options[k].label` 一顆按鈕，按下叫 `vote(k)`。
  - （選配）用 `localStorage` 記「投過哪個」防重複；主持人歸零時比對 `poll.resetAt` 作廢舊票。
- **✅ 驗證**：本機跑起來（見 STEP 7 的本機指令）→ 點一個選項 → 用 STEP 3 的 curl 讀 `$URL/poll.json`，看到該選項 `votes` +1。

## STEP 5 · 主持端 `host.html`（即時結果 + QR）
- **動作**：同樣 `onValue(ref(db,'poll'), …)`，把每個選項畫成長條（寬度 = 票數 / 總票數）。
  - 第一次載入若 `/poll` 是空的 → 用 `runTransaction` 種一筆預設題目（含 2 個 options，各 `votes:0`）。
  - QR：用 `https://esm.sh/qrcode` 產生指向投票頁網址的 QR，給學生掃。
  - 控制鈕（選配）：改題目 `update`、加選項 `push`、歸零（把各 votes 設 0 + 更新 `resetAt`）。
- **資料結構**（唯一真相）：
  ```jsonc
  poll: { question, active, resetAt,
          options: { <key>: { label, votes, order } } }
  ```
- **✅ 驗證**：開兩個視窗（host + index），在 index 投票 → host 的長條**不重整就跳動**。

## STEP 6 · 安全規則（先上線、想穩再加固）
- **概念**：把關的是 **Database Rules**，不是 apiKey（apiKey 公開正常）。
- **最快上線（課堂堪用）** `database.rules.json`：
  ```json
  { "rules": { "poll": { ".read": true, ".write": true } } }
  ```
  ⚠️ 代價：知道網址的人能刷票/改題/清空。課堂可接受（被搞就歸零）。
- **想穩再升級**（先問人要不要做）：L1 匿名登入+驗證規則（只准改 votes、禁刪結構）→ L2 App Check → L3 Cloud Functions 限流。真「一人一票」要登入才擋得死。
- **✅ 驗證**：規則發布後，STEP 3 的 curl 仍能讀寫 `/poll`（代表沒把自己鎖死）。

## STEP 7 · 部署上線（拿公開網址給學生掃）
- **本機先測**：
  ```bash
  cd public && python3 -m http.server 5050   # 開 http://localhost:5050/host.html
  ```
- **上線（Firebase Hosting）**：
  ```bash
  npm install -g firebase-tools
  firebase login
  firebase deploy          # 在專案根目錄
  ```
- **Output**：`https://<專案>.web.app/`（投票頁）、`/host.html`（主持端）。
- **✅ 驗證**（部署 ≠ 能用，要驗目的達成）：
  ```bash
  curl -s -o /dev/null -w "%{http_code}" https://<專案>.web.app/      # 期望 200
  ```
  再用**真手機**掃 QR 投一票，確認主持端跳動。

## STEP 8 · （加分）p5 粒子動畫舞台
- 想做「每票一顆原子、分兩邊」：用 **p5.js**（畫圖庫，不內建粒子，要自己寫）。
- 借「Particle Life」的**外觀**，**別用它的引擎**（它是混沌湧現，沒辦法叫某一票去某一邊）。做法：每票生一顆粒子 → **有方向的吸引子**拉去自己選項的聚落 + 噪聲漂移 + 同陣營輕微排斥成團。讀同一個 `onValue(ref(db,'poll'))`。
- 介紹架構的生圖題詞另見 `即時投票教學參考.md` 第 7 節。

---

## Output Contract（這份技能該產出什麼）
1. `public/firebase-config.js`、`public/index.html`、`public/host.html`
2. `database.rules.json`（L0 版）
3. 一個可運作的線上網址 + 經 curl 200 與真機投票驗證
4. 缺 `databaseURL` 時：**停在 STEP 1**，索取正確 config，不得自編網址往下做。

## 驗證心法（最重要的一條）
- **腳本/部署回「成功」≠ 目的達成。** 一律用 **curl 讀資料庫** 或 **真機投票看結果跳動** 來證明，不要只信工具回傳。

## should-trigger（這些情境用本技能）
- 「我要做即時投票」「掃 QR 投票」「上課即時表決」「投影幕即時看結果」
- 「教學生做即時系統」「用 Firebase 做即時同步的範例」
- 朋友/學生想複製這個即時投票專案

## should-not-trigger（這些不要用本技能）
- 不需即時的問卷調查 → Google Forms
- 要帳號登入、報名、收費的正式投票產品 → 需後端，超出範圍
- 選舉/抽獎等需嚴格防刷票 → 本技能只到課堂級防護
- 純前端動畫教學、與投票無關的 p5 練習
