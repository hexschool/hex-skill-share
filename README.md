# 查理的工具 Skill 庫 · skill-share

> 一座「**照著一步步做、做完就真的會**」的技能庫。
> 每支 skill 都牽著你從零做出一個**能動、能上線**的東西——不是看完就忘的教學文，是闖關。

## 這裡的 skill 跟別人不一樣

- 🎯 **闖關式 HARD-GATE**：一次只解鎖一步，該步「驗證」沒過就不准往下——你不會迷路、不會跳步。
- 🧪 **每步有 Input / Output / 驗證**：清楚知道這步要什麼、產出什麼、怎麼確認過關。
- 🔬 **驗證心法**：不信「成功」兩個字——靠 `curl`／真機／實際結果證明目的真的達成。

## 怎麼用

**自學的人** → 打開想學那支的 `SKILL.md`，從 `STEP 1` 開始，每步先過 ✅ 驗證再往下。

**用 AI 助手（Claude / Codex）** → 把 `skills/<名稱>/` 丟進你的 `.agents/skills/`，或直接把 `SKILL.md` 貼給它，它就會照 HARD-GATE **一步步牽著你做**。

## Skill 索引

| Skill | 你會做出什麼 | 難度 | 連結 |
|---|---|---|---|
| **realtime-vote** | 掃 QR 即時投票系統（Firebase Realtime Database + Hosting，投影幕即時看結果） | 入門 | [skills/realtime-vote](skills/realtime-vote/SKILL.md) ｜ [線上 Demo](https://vote-f4fd6.web.app/host.html) |

## 想自己加一支 skill

複製 [`_TEMPLATE/SKILL.md`](_TEMPLATE/SKILL.md)，照裡面的骨架填——它已經把「闖關引導 + 每步驗證 + 觸發清單」的格式寫好，照填就有一支合格的引導式 skill。

寫 skill 的三條鐵律：
1. **Description 要寫「Do not use when…」**，避免誤觸發。
2. **每步要有 Input / Output / 驗證**，不能只寫祈使句。
3. **驗證要用可觀測證據**，不要只看工具回「成功」。

## License

MIT — 隨便拿去用、改、教。© 2026 廖洧杰（gonsakon）。
