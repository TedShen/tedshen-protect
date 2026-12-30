# MAINTAIN.md — 專案維護手冊暨作業紀錄

> **給未來處理本專案的任何人（含 AI 助理）：**
> 任何對本專案的作業（改碼、改文案、改揭露資料、改部署、新增文章、切換審閱模式等），
> 做完後都必須更新本檔案：
> 1. 在下方「作業紀錄」表格新增一列（日期、內容、影響範圍、狀態）。
> 2. 若改變了專案結構、流程、規範，同步更新對應章節，不要只寫紀錄。
> 3. 若有待辦新增或完成，同步更新「待辦」章節。
>
> 這個檔案是本專案唯一的交接窗口。改了東西沒寫下來 = 沒做完。

---

## 1. 專案定位

- **站名**：protect.tedshen.link — 「Ted｜保險服務」
- **身分**：沈裕德 Ted 以「登錄保險業務員」身分的正式管道，和 grow 的個人學習筆記分開。
- **網址**：`https://protect.tedshen.link`（`public/CNAME` 管自訂網域，GitHub Pages 部署）
- **Repo**：`https://github.com/TedShen/tedshen-protect.git`，分支 `main`，push 即部署。
- **狀態**：**正式上線**（2026-09-15）。公司確認：不放公司 logo 就不需送審。
- **Slogan**：先看缺口、再談保障，不多買、不亂買。

### 三站關係（不可破壞）

| 站 | 身分 | 保險內容 |
|---|---|---|
| tedshen.link | 身分頁 | 只列入口 |
| grow.tedshen.link | 財務教練 | Notes 有「保險學習」筆記，純觀念、無 CTA、不連到這裡 |
| protect.tedshen.link（本站） | 登錄業務員 | 可談險種與規劃，每頁帶法定揭露，可單向連到 grow Notes 當延伸閱讀 |

**連結方向只有一個：protect → grow Notes。grow Notes 永遠不連回 protect**，否則 Notes 的「非招攬」立場就破了。
新增 grow 筆記時，手動在 `src/consts.ts` 的 `NOTES_LINKS` 加一筆。

---

## 2. 技術棧與部署

- **框架**：Astro `^7.2.10`，Node `>=22.12.0`，`@astrojs/sitemap`。
- **設定**：`astro.config.mjs` — `site: https://protect.tedshen.link`，`trailingSlash: 'always'`（canonical、sitemap、站內連結統一尾斜線）。
- **部署**：`.github/workflows/deploy.yml` — push 到 `main` 即 build + 部署到 GitHub Pages（`withastro/action@v3`）。
- **靜態資源**：`public/img/` — 首頁照片（Unsplash License，頁面與頁尾已標註攝影師；保險站只用不露臉的照片）。`public/` — `CNAME`、`avatar.jpg`（原圖，schema 用）、`avatar-192.jpg`（首頁 Hero 用，6KB）、`og.jpg`（1200×630 分享預覽圖）、`favicon.ico/.svg`、`llms.txt`（給 AI 引用本站時的說明）。
- **RSS**：`src/pages/rss.xml.ts`（`@astrojs/rss`，只收非 draft 文章），各頁 `<head>` 有 `alternate` 連結。

### 本機預覽

```sh
npm install
npm run dev        # 開發
npm run build      # 正式 build（揭露資料有「待補」會直接失敗，見 §4）
npm run preview    # 預覽 build 成果
```

揭露資料還沒填、只想先看畫面：`PROTECT_ALLOW_PLACEHOLDER=1 npm run build`
（PowerShell：`$env:PROTECT_ALLOW_PLACEHOLDER='1'; npm run build`）

### 審閱模式（給公司的人看、暫時下架用）

在 `.github/workflows/deploy.yml` 的 build 步驟加回 `env: PROTECT_PREVIEW: '1'`，效果：

- 全站 `noindex`、robots 全擋、不產 sitemap、頂端有橘色橫幅。
- 佔位符防呆自動放行（不用填揭露資料也能 build）。

正式上線時把那行拿掉即可。相關程式碼：`astro.config.mjs`（`PREVIEW` 常數）、`src/layouts/Base.astro`（meta + 橫幅）、`src/pages/robots.txt.ts`。

---

## 3. 目錄與關鍵檔案

```
public/                  CNAME、avatar.jpg、og.jpg、favicon
src/
  consts.ts              ★ 全站唯一事實來源：站名、連結、PERSON、DISCLOSURE、NOTES_LINKS
  content.config.ts      posts collection 的 frontmatter schema（含 relatedNote、image(選填，1200×630)）
  layouts/Base.astro     全站 layout：SEO/OG/JSON-LD、RSS alternate、深淺色、審閱橫幅、footer 導覽（內文連結用 --brand-dark，過 WCAG AA）
  components/Disclosure.astro        ★ 法定揭露區塊，每頁必放，文字全來自 DISCLOSURE
  components/OfficialChannels.astro  官方管道 + 防冒用「我不會做的事」
  pages/index.astro      首頁：Hero → 三步 → 文章(5篇) → 延伸閱讀 → CTA → 揭露 → 官方管道（帶 Person schema）
  pages/404.astro        404：回首頁 / 看文章列表（非服務頁，不掛 Disclosure）
  pages/posts/index.astro  文章列表
  pages/posts/[slug].astro 文章頁：自動帶延伸閱讀(relatedNote)、CTA、揭露（帶 BlogPosting + BreadcrumbList schema）
  pages/robots.txt.ts    審閱模式全擋 / 正式模式 Allow + sitemap
  pages/rss.xml.ts       RSS feed（只收已發布文章）
  content/posts/*.md     客戶版文章（draft=true 不會 build）
```

### `src/consts.ts` 現況（改任何聯絡方式只改這裡）

- 官方管道（保險線專用，和財務教練 `@tedshen.grow` 那組不要混用）：LINE `https://lin.ee/SIX75CN`、Threads/IG `@tedshen.protect`、`ted@tedshen.link`。
- `DISCLOSURE`：`companyName: 正遠保險經紀人股份有限公司`；`registrationNo`：**公開**（2026-11-05 起依正遠配合律師建議公開，Ted 2026-11-23 確認以公開為準；留空時 `Disclosure.astro` 會自動隱藏該行）；`qualifications`：人身、財產、投資型、外幣收付非投資型；`reviewNo` 留空（有審核編號再填）。
- `NOTES_LINKS`：目前 1 筆（保單健檢觀念筆記）。

---

## 4. 法規與防呆（動之前先看）

1. **上線防呆**：`astro.config.mjs` 會檢查 `DISCLOSURE` 是否含「待補」字樣，有就 build 失敗。這是故意的，不要繞過（本機預覽才用 `PROTECT_ALLOW_PLACEHOLDER=1`）。
2. **每頁必有法定揭露**：`Disclosure.astro` 已掛在首頁、文章列表、文章頁。新增頁面時必須引用它。
3. **不放 logo 不送審**（2026-09-15 公司確認）。若未來要放公司 logo，必須先走送審並把 `reviewNo` 填上。
4. **單向連結**：本站可連 grow Notes；grow Notes 不可連回本站。
5. **客戶版 vs 筆記版**：本站文章（登錄業務員身分）可談險種與規劃；grow Notes 只能談純觀念、無 CTA。

---

## 5. 寫文章流程

1. 在 `src/content/posts/*.md` 新增檔案，frontmatter（見 `src/content.config.ts`）：
   `title`、`description`、`pubDate`、`updatedDate`(選填)、`tags`(選填)、`relatedNote`(選填，grow Notes 網址，會自動出「延伸閱讀」)、`draft`（預設 false）。
2. 內文不用手動加 CTA 和揭露，模板會自動帶。
3. 草稿先設 `draft: true`，發布時改 `false`（或刪掉該行）。

---

## 6. 待辦

- [x] 範例草稿已刪除，首篇正式文章「什麼是對的保險？」已發布（2026-09-18）。
- [x] 〈食品業者一定要保產品責任險嗎？〉已審稿發布（2026-10-06）。
- [ ] （以下由作業者增刪，完成就打勾並移到作業紀錄）

---

## 7. 作業紀錄

| 日期 | 作業內容 | 影響範圍 | 狀態 / 備註 |
|---|---|---|---|
| 2026-12-30 | SEO 每日改善：〈食品業者一定要保產品責任險嗎？〉（本站曝光最多；12/22–12/28 55 曝光 25 名 0 點擊，查詢含「產品責任險」「產品責任險是什麼」）在「法律怎麼寫」後新增一節「產品責任險保的是哪一種責任」：引消費者保護法第 7 條（2026-12-30 核對全國法規資料庫原文），說明對象不限食品業、無過失是「得減輕」不是免除；資料來源加消保法、updatedDate 2026-12-30。title、description 不變，沒有保費數字 | `src/content/posts/food-product-liability-insurance.md` | 已完成（作業人：AI 助手，SEO 排程）。預期補段落 1～3 週見效，2027-01-20 驗收 |
| 2026-12-25 | SEO 每日改善：〈雇主意外責任險和職災保險差在哪？〉（已索引）「延伸閱讀」加第三條，連到〈食品業者一定要保產品責任險嗎？〉（本站曝光最多的一篇；28 天查詢「產品責任險」4 曝光 52 名、「產品責任險一定要保嗎」31 名）。內文、title、description 不變 | `src/content/posts/employer-liability-vs-occupational-accident-insurance.md` | 已完成（作業人：AI 助手，SEO 排程）。預期內部連結 1～3 週見效，2027-01-15 驗收 |
| 2026-11-23 | 接上 Cloudflare Web Analytics：`consts.ts` 加 `CLOUDFLARE_BEACON_TOKEN`（Cloudflare 後台新增網站 protect.tedshen.link 取得），`Base.astro` 在 head 載入 beacon（審閱模式不載入；做法同 grow）。不用 cookie、不做跨站追蹤，用來看每頁來訪數與來源 | `src/consts.ts`、`src/layouts/Base.astro` | 已完成（作業人：AI 助手，Ted 11/23 要求）。`npm run build` 通過，部署後首頁 HTML 有 beacon |
| 2026-11-23 | 安全性更新：astro 7.3.2 → 7.4.7＋`npm audit fix`（devalue、sharp、vite、zod 等間接相依），npm audit 由 high 6／moderate 2／low 1 變 0。都只在建置時用到，線上仍是純靜態 HTML。另把 §3 的登錄字號說明改成「公開」，和 `consts.ts` 現況一致 | `package.json`、`package-lock.json`、`MAINTAIN.md` | 已完成（作業人：AI 助手，Ted 11/23 同意升級並確認登錄字號以公開為準）。`npm run build` 通過，部署後線上文章頁正常 |
| 2026-11-22 | 學 houseguide.ai 的技術做法：首頁 Person 加 knowsAbout（取自首頁資格列與服務說明）；sitemap 每頁加 lastmod（文章取 updatedDate／pubDate，首頁與列表取最新一篇，不用建置時間）；新增 `/version.json`（commit 編號與建置時間）。`public/llms.txt` 原本就有，未改 | `index.astro`、`astro.config.mjs`、`src/pages/version.json.ts` | 已完成（作業人：AI 助手，Ted 11/22 要求）。`npm run build` 通過，sitemap 7 頁都有 lastmod |
| 2026-11-19 | 新增 `public/ig/`：IG 自動發文用的文字圖卡（1080×1350，由 TedShen/threads-autopilot 的 `scripts/render-ig-cards.mjs` 產生，檔名含內容雜湊）。IG API 要求圖片放在公開網址，所以放在本站；不進 sitemap、站內沒有連結。robots 刻意不擋 /ig/（怕 Meta 抓圖時被擋）。圖卡不放公司 logo、不寫保費，貼文揭露「我是保險業務員」，只有 Ted 在 GitHub Issue 核准的稿才會發 | `public/ig/`（新增） | 已完成（作業人：AI 助手，Ted 11/19 要求串 protect 的 Threads 與 IG） |
| 2026-11-03 | 首頁改版為淺色專業風：Noto 字體、明體標題、首屏簽文件照片＋保單整理表疊放、三步旁配父子背影照、CTA 以餐桌照為底；全站色票改淺色固定（拿掉從 grow 複製來、顏色錯用的深色模式）。文案、揭露、官方管道內容皆未更動 | `Base.astro`、`index.astro`、`public/img/` | 已完成。照片來自 Unsplash（Gabrielle Henderson、Szilvia Basso、Minha Baek），只選不露臉的畫面；三站從此各自不同風格 |
| 2026-09-15 | 初版上線：保險服務站（未公開審閱版） | 全站 | 已完成（commit `35a6547` 起）|
| 2026-09-15 | 加入審閱模式：noindex、橫幅、無 sitemap、robots 全擋 | `astro.config.mjs`、`Base.astro`、`robots.txt.ts`、`deploy.yml` | 已完成（`ab365a0`）|
| 2026-09-15 | 官方管道換成保險線專用帳號 | `src/consts.ts`、`OfficialChannels.astro` | 已完成（`4d7c051`）|
| 2026-09-15 | 正式上線：填揭露資料、移除審閱模式 | `src/consts.ts`、`deploy.yml` | 已完成（`97ccdad`）|
| 2026-09-15 | 揭露：列出已取得的登錄資格（人身、財產、投資型、外幣） | `src/consts.ts`、首頁 Hero | 已完成（`60d0ca7`）|
| 2026-09-18 | 新增本維護手冊，規定未來任何作業都要更新紀錄 | `MAINTAIN.md` | 已完成 |
| 2026-09-18 | SEO 稽核 warnings 全修：描述擴寫（65/40/60/61 字）、新增 404、修 Base 失效註解＋補 Person/BlogPosting schema、內文連結改 brand-dark（過 AA）；build＋線上驗證 robots/sitemap 正常 | `src/consts.ts`、`src/pages/index.astro`、`src/pages/posts/index.astro`、`src/pages/404.astro`（新增）、`src/pages/posts/[slug].astro`、`src/layouts/Base.astro`、`src/components/OfficialChannels.astro`、草稿 md | 已 push（`d7d3451`）|
| 2026-09-18 | SEO 稽核 opportunities 全修：文章 image frontmatter 管線（自訂 1200×630 首圖）、avatar-192 縮圖（100KB→6KB）、RSS feed＋head alternate、public/llms.txt；BlogPosting/Person 上次已補 | `src/content.config.ts`、`src/pages/posts/[slug].astro`、`src/pages/index.astro`、`public/avatar-192.jpg`（新增）、`src/pages/rss.xml.ts`（新增）、`src/layouts/Base.astro`、`public/llms.txt`（新增）、`package.json`（＋@astrojs/rss） | 已 push（`d7d3451`）|
| 2026-09-18 | 「什麼是對的保險？」定稿發布（draft:false），刪除範例草稿，待辦結案 | `src/content/posts/what-is-right-insurance.md`（新增）、範例草稿（刪除） | 已 push（`4015768`）|
| 2026-10-06 | 新增〈食品業者一定要保產品責任險嗎？〉草稿（draft: true），內容依食安法第 13、47 條及衛福部 110-09-28 公告（衛授食字第 1101302156 號）全文核對；本機 build 驗證通過 | `src/content/posts/food-product-liability-insurance.md`（新增） | 草稿，待 Ted 審稿後改 `draft: false` 發布 |
| 2026-10-06 | 〈食品業者一定要保產品責任險嗎？〉Ted 審稿通過，改 draft: false 發布 | `src/content/posts/food-product-liability-insurance.md` | 已發布 |
| 2026-11-02 | 〈食品業者一定要保產品責任險嗎？〉新增一節「來問我的業者，最常不清楚的兩件事」（身體傷害與財物損失分開計額、保費需核保報價），素材來自 Ted 的回答；加 updatedDate | `src/content/posts/food-product-liability-insurance.md` | 已發布 |
| 2026-11-12 | 新增〈員工個資外洩，公司要負什麼責任？〉：Ted 提供媒體報導當素材（只改寫為一段背景、不點名公司）；個資法現行第 12、27、28、29、48、50 條依全國法規資料庫與個資會籌備處對照表「現行條文」欄核對，114-11-11 修正條文施行日期未定、通知時限未定案不寫數字；資安保險三類依金管會 2026-04-02、保險局 2025-09-18 新聞稿；無保費數字。預期 1～3 個月被索引並有曝光，2026-12-10 驗收 | `src/content/posts/employee-data-breach-liability.md`（新增） | 已發布 |
| 2026-11-12 | 準備搬到 Cloudflare Pages：新增 `.node-version`（22）；部署流程尚未切換，GitHub Pages 照常 | `.node-version`（新增） | 已 push；下一步建 Cloudflare Pages 專案、驗證後切網域 |
| 2026-11-13 | 新增〈公共意外責任險哪些行業依法要保？〉（SEO 排程）：發展觀光條例第 31、57 條、旅館業管理規則第 9 條、民宿管理辦法第 24 條、觀光遊樂業管理規則第 20 條、短期補習班設立及管理準則第 29、35 條、電子遊戲場業管理條例第 13、26 條、幼照法第 34 條、臺北市實施辦法第 6 條與消保自治條例第 3、38 條、新北消保自治條例第 3、31 條與 112-09-20 公告，依全國法規資料庫與兩市法規查詢系統 2026-11-13 核對；電子遊戲場現行金額未核對到故不寫數字；台北附表只列例子並請讀者看最新附表；無保費數字、無 Ted 個人經驗。食品產品責任險文末加一句連到本文。預期 1～3 個月被索引並有曝光，2026-12-11 驗收 | `src/content/posts/public-liability-insurance-required-industries.md`（新增）、`food-product-liability-insurance.md` | 已發布 |
| 2026-11-17 | 新增〈雇主意外責任險和職災保險差在哪？〉（Ted 要求，SEO 成長計畫候選）：職保法第 6、12、17、36、42、43、49、51、91、96 條與勞基法第 59、60 條，依全國法規資料庫 2026-11-17 核對（職保法最近修正 113-07-31）；職保施行日期、投保薪資分級表上限金額未寫；雇主意外責任險只寫一般性的投保前確認事項、以條款為準；無保費數字、無 Ted 個人經驗。公共意外責任險文末加一句連到本文。預期 1～3 個月被索引並有曝光，2026-12-15 驗收 | `src/content/posts/employer-liability-vs-occupational-accident-insurance.md`（新增）、`public-liability-insurance-required-industries.md` | 已發布 |
| 2026-11-27 | 〈員工個資外洩，公司要負什麼責任？〉（已索引）在「保險不能取代的事」後加「延伸閱讀」兩條，連到〈雇主意外責任險和職災保險差在哪？〉與〈公共意外責任險哪些行業依法要保？〉（後者 11/21 檢索仍「已檢索-未索引」）。內文、法規、數字未改（SEO 排程）。預期內部連結 1～3 週見效，2026-12-18 驗收 | `src/content/posts/employee-data-breach-liability.md` | 已發布 |
| 2026-12-02 | 〈雇主意外責任險和職災保險差在哪？〉（已索引）新增一節「常聽到的『雇主補償責任險』（雇補險）又是什麼」：對準 GSC 實際查詢「雇主補償責任險」「雇補險」（11/02–11/29 共 14 曝光、排名約 58～71）；只說明名稱相近、保哪一層看條款，並引勞動部「勞動基準法雇主補償責任相關函釋」頁所列 87 台勞動三字第 017676 號函原文（2026-12-02 逐字核對），不寫保費、不推薦商品；description 句尾補一句、加 updatedDate、資料來源加勞動部頁（SEO 排程）。預期 1～3 週看此頁排名與曝光，2026-12-23 驗收 | `src/content/posts/employer-liability-vs-occupational-accident-insurance.md` | 已發布 |
| 2026-12-08 | 〈食品業者一定要保產品責任險嗎？〉（已索引，12/02 檢索）「員工受傷不歸產品責任險」一段句尾加一句內部連結到〈雇主意外責任險和職災保險差在哪？〉；原本這篇只連到公共意外責任險文。內文、法規、數字未改（SEO 排程）。預期內部連結 1～3 週見效，看雇主文曝光與排名（改前 11/29–12/05：31 曝光、38.9 名、0 點擊），2026-12-29 驗收 | `src/content/posts/food-product-liability-insurance.md` | 已發布 |
| 2026-12-11 | 〈員工個資外洩，公司要負什麼責任？〉（已索引，11/22 檢索）「延伸閱讀」加第三條，連到 dev.tedshen.link 筆記〈員工人事資料怎麼保管才安全？〉（同一則新聞素材；dev 全站 Google 不常來檢索，此筆記「Google 不認識」）。內文、法規、數字未改；不含保險內容到 dev（SEO 排程）。預期內部連結 1～3 週見效，看 dev 筆記是否被檢索／索引，2027-01-01 驗收 | `src/content/posts/employee-data-breach-liability.md` | 已發布 |
| 2026-12-17 | 〈雇主意外責任險和職災保險差在哪？〉（已索引）新增一節「勞保和職災保險是同一個嗎？」：對準 GSC 可見查詢「勞保 職災保險差異」（11/17–12/14：3 曝光、12 名）；職保法第 107 條依全國法規資料庫核對，施行日、投保薪資上下限對照（115 年）、申報歸級例子、4 人以下單位應申報就保及職保，依勞保局（0105825、0105866）與勞動部頁面 2026-12-17 核對；不寫保費、不推薦商品、無 Ted 個人經驗；title、description 未改（12/02 改過，3 週內不動）；加 updatedDate、資料來源 4 筆（SEO 排程）。預期補段落 1～3 週，看此頁曝光與「勞保 職災保險差異」類查詢排名，2027-01-07 驗收 | `src/content/posts/employer-liability-vs-occupational-accident-insurance.md` | 已發布 |
| 2026-12-23 | 〈食品業者一定要保產品責任險嗎？〉（已索引）在「怎麼確認自己的狀況」前新增一節「不見面，能不能投保？」：只寫 Ted 2026-11-19 提供、素材庫標明可對外的去識別化事實（經手產品責任險 3 件、其中 2 件全程遠端通訊溝通完成投保），資料以保險公司核保要求為準；不寫業別、保額、保費、客戶身分，不寫要準備的資料清單（11/25 問 Ted 的題目還沒回）；對準 GSC 可見查詢「食品責任險線上投保」（11/24–12/21：1 曝光、8 名）；title、description 未改，updatedDate 改 2026-12-23（SEO 排程）。預期補段落 1～3 週，看此頁曝光與排名（改前 11/24–12/21：此頁 6 曝光、30.2 名、0 點擊），2027-01-13 驗收 | `src/content/posts/food-product-liability-insurance.md` | 已發布 |
| <!-- 之後新增列請插在這一行之上 --> | | | |

**紀錄格式**：`| YYYY-MM-DD | 做了什麼（一句話） | 改了哪些檔案 | 狀態 |`。commit hash 有的話附上。
