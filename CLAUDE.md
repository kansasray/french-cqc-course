# french-cqc-course

curate-course 框架(fork 自 kansasray/gym-course)承載的第 22 門 YouTube 策展課:**法軍近身戰鬥與城鎮作戰課**(TIOR / C4 / 小部隊戰術 / MOUT / CQB,繁中,9 章 27 單元 64 支影片)。已上線 https://french-cqc-course.pages.dev,repo public。課程資料全在 `courses/french-cqc/`,框架(`src/`)不要動;`courses/gym/` 是隨框架的對照課,也不要動。

指令一律帶 `COURSE=courses/french-cqc`(repo 有兩門課,不帶會直接報錯)。閘門:`make build` → `make audit` → `make verify`(線上 oEmbed);本機預覽 port 8899(多課環境會撞港,先 curl title 確認)。

## 本課專屬陷阱(框架通用陷阱見 skill 與 ~/.claude/rules/)

- **drill 的 `why` 欄位前端不渲染**(render.js 只渲染 `dose`)。所有讀者必須看到的揭露(非法軍體系、業配、頻道性質)都放 `dose` 或 unit 層 `summary`;2026-08 對抗審查曾抓到 18 支揭露全被藏在 `why` 裡
- **grades + 非空 stance 的對帳約束**:宣告 `grades[]` 後,`unit-evidence.json` 條數 + `evidenceAlias` 數必須恰等於實際單元數(本課 23+4=27),否則 seo.py 的 og 一致性檢查會炸。動單元數時記得同步這三處
- **verify_refs 只認 PMID/DOI**:stance/資料檔不要放 `citations` 陣列(本課無學術來源),官方文件 URL 寫進 prose 欄位(`url`、`caveats`、`why`)
- **TIOR→C4 敘事紅線**:官方來源只說「補強」(92e RI:complété par le C4);「2026 全面取代」僅 fr.wikipedia 記載且該句被標 réf. nécessaire。任何改寫不得升格為官方宣稱,分級維持 general
- **C4 全名用訓令拼寫**「combat corps à corps adapté aux combats de haute intensité」(Légifrance 37519);「combat au corps à corps」變體只准出現在影片標題原文;「CIACC」查無來源禁用。Légifrance 37519 是 **C4 訓練訓令**,不是使用武力通則,別再拿它當 TIOR 法源
- **內容界線**(策展換片時同樣適用):不收真實暴力/戰場傷亡片段、電玩內容;非官方頻道先 `yt-dlp -j` 查 description 業配;美軍/台灣影片必須在渲染欄位標明非法軍體系
- **講義頁掛載機制**:`assets/` 下任意檔案 build 時原樣複製到 dist 同相對路徑;config 文案欄位一律逸出、URL 不可點,站內唯一可點連結是資料欄位(`unit-evidence.json` 的 `url`、stance 的 `url`、citations)。`ui.evidenceSourceLink` 是 unit-evidence 與 stance 來源連結**共用**的全域標籤(本課設「延伸閱讀」),改它兩處一起變
- **Cloudflare Pages clean URL**:`/handbook.html` 會 308 重導到 `/handbook`;curl 驗證要 `-L`,fragment 瀏覽器會保留,站內 `handbook.html#chN` 連結正常
- **列印 `<details>` 陷阱**:`@media print` 的 CSS 強開摺疊內容無效(Chromium shadow-DOM 機制),handbook.html 用 beforeprint/afterprint JS toggle 解;測驗選擇題答案字母要檢查分布(初版 54 題有 44 題答案是 B)
- giscus:config 已填 repo,`repoId/categoryId` 待 Kansas 到 github.com/apps/giscus 裝 App 後補(audit 會一直 warning,屬已知待辦)
- audit 既知接受的 warning:CH1/CH3 主課中位偏短(官方定義短片本質如此)、無 evidence 區塊(本課分級是來源類型不是實證強度)

## 狀態與最近變更

- 2026-08-27 上線:9 章 64 支全綠(verify 100%),對抗審查 2C+9M 全修後部署;LICENSE 著作權人沿用框架未改(Kansas 未指示,不猜)
- 2026-08-27 加自學講義頁 `/handbook`(九章導讀+54 題測驗+實作出口;知識自學、實作導向合格教練——**不得改寫成自行對練教材**,這是立場 concept-2 的紅線);23 個單元實證面板掛「延伸閱讀」連結;fresh 審查一輪後上線
