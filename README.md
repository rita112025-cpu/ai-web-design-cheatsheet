# AI 網頁設計 · 快速參考手冊

> 不是自己鑽 UI 理論，而是「找到高水準參考 → 精確告訴 AI 要借鑑什麼層面 → 讓 AI 按規則改現有程式」。
> 適用於 Codex / Claude / Cursor / v0 / Lovable

🔗 **線上互動版**：開啟 `docs/index.html` 或直接部署到 GitHub Pages

---

## 📋 遇到需求 → 直接對照資源

| 開發時遇到的需求 | 用哪個資源 | 怎麼交給 AI |
|---|---|---|
| 不知道整站要長什麼樣 | [**motionsites.ai**](https://motionsites.ai) | 找整站風格、3D、動畫範例，直接貼網址當視覺參考 |
| Header / 導航很普通 | [**navbar.gallery**](https://navbar.gallery) | 找 Navbar 範例，要求 AI「仿照結構、重做外觀」 |
| Footer 很陽春、像事後補 | [**footer.design**](https://footer.design) | 參考成熟 Footer 的資訊層級與排版 |
| CTA 不夠明顯、點擊率低 | [**cta.gallery**](https://cta.gallery) | 參考高轉化號召區、按鈕配置、視覺權重 |
| 404 頁只是空白 | [**404s.design**](https://404s.design) | 直接拿完整 404 頁設計風格與布局 |
| 缺 Hero / Features / Pricing 等區塊 | [**unsection.com**](https://unsection.com) | 按區塊類型找版型，交給 AI 實作 |
| 想做 Bento 格線配置 | [**bentogrids.com**](https://bentogrids.com) | 參考卡片比例、資訊分組、版面結構 |
| 頁面有了但質感廉價、不精緻 | [**60fps.design**](https://60fps.design) | 補 hover、transition、微動畫細節，提升高級感 |

---

## 🔁 標準工作流（直接照順序走）

```
我要做網站
  ↓
先定整體視覺風格 → motionsites.ai
  ↓
拆頁面區塊與架構 → unsection.com
  ↓
補特定元件細節 → navbar.gallery / footer.design / cta.gallery / 404s.design
  ↓
調整資訊與版面比例 → bentogrids.com
  ↓
最後加動態質感 → 60fps.design
  ↓
把「參考網址 + 這份 Prompt」一起交給 Codex / Claude
```

---

## 📝 可直接貼給 AI 的通用 Prompt

```text
請依照以下設計參考優化目前網站。


網址：[貼上參考網址]


- 視覺層級、Layout、間距、字體比例
- 卡片結構、導航方式、動畫節奏、RWD 響應式行為


- 不要複製品牌名稱、文字內容、商標與圖片素材
- 不要為了模仿外觀破壞既有功能
- 不要新增不必要的外部依賴與套件


1. 先掃描目前專案架構與既有元件
2. 優先沿用現有技術、CSS 系統、變數與規範
3. 完整保留所有功能、路由、資料與邏輯
4. Desktop / Tablet / Mobile 三者皆驗證可用
5. 維持文字可讀性、鍵盤導航、focus 狀態與無障礙性
6. 動畫輕量、不阻塞主執行緒、尊重 prefers-reduced-motion
7. 修改完執行既有 lint / build / 測試
8. 最後回報：
   - 修改了哪些檔案
   - 核心變更內容
   - 採用了哪些設計概念
   - 哪些設計未採用 + 原因
   - 測試與建置結果

直接修改實際可執行程式碼，不要只產生 mockup 或圖片。
```

---

## 🧠 不用記網址 · 只要記分類

```
整站      → motionsites.ai
區塊      → unsection.com
Navbar    → navbar.gallery
Footer    → footer.design
CTA       → cta.gallery
404       → 404s.design
Bento     → bentogrids.com
Animation → 60fps.design
```

---

## ⚠ 補充備註
文中「5 位數提示詞、600+ 3D 範本、500+ 動態區塊、高轉化率」等為網站/貼文自身標稱數據；若需公開引用建議先逐項查證。

---

## 🚀 部署到 GitHub Pages

1. 建 repo：`ai-web-design-cheatsheet`
2. 推上此專案全部檔案
3. 到 Settings → Pages → Source 選 `main` / `docs` 資料夾
4. 網址就會是 `https://你的帳號.github.io/ai-web-design-cheatsheet/`

MIT License - 歡迎 fork