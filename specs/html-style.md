# Stage 2 單頁 HTML 樣式規範

## 核心風格

- 採用高階極簡科技駭客風（Cyber-Minimalist），以清楚的文字層級、留白、細線與色彩建立視覺。
- 不加入插圖或外部圖片檔案；允許使用純 CSS 漸層及內嵌 Data-URI SVG 製作幾何背景底紋。
- HTML 必須是可獨立開啟的單頁文件；所有自訂 CSS 內嵌於該 HTML 檔案。

## 背景與視覺紋理

- 以深曜石黑 `#090D16` 為底，疊加雙層低透明度賽博青工程網格：`32px` 細格與 `160px` 主格。
- 頁面頂部與左右側邊使用低透明度賽博青 `#00F0FF`、電光藍紫 `#6366F1` 徑向光暈（Radial Gradient）。
- 網格交點可使用不透明度 `0.06`～`0.1` 的 HUD 十字準星（`+`）、電路節點及幾何微圖示重複底紋；可用 CSS 或內嵌 Data-URI SVG 製作。
- 背景紋理須豐富但克制，不得妨礙文字與公式辨識；不得載入外部圖片檔案。
- 主內容卡片使用半透明深色底 `rgba(17, 24, 39, 0.85)` 與 `backdrop-filter: blur(10px)` 呈現毛玻璃效果。
- 以下 `body` 背景區塊為固定標準模板；新 HTML 應逐字沿用。此區塊依賴 `:root` 中定義的 `--page`、`--text`、`--sans` 變數。

```css
    body {
      margin: 0;
      background-color: var(--page);
      background-image:
        radial-gradient(ellipse 78% 38% at 50% -8%, rgba(0, 240, 255, .11), transparent 72%),
        radial-gradient(ellipse 44% 64% at 0% 48%, rgba(99, 102, 241, .075), transparent 74%),
        radial-gradient(ellipse 44% 64% at 100% 58%, rgba(0, 240, 255, .055), transparent 74%),
        url("data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' width='160' height='160' viewBox='0 0 160 160'%3E%3Cg fill='none' stroke='%2300F0FF' stroke-width='1' opacity='.08'%3E%3Cpath d='M32 25v14m-7-7h14M96 89v14m-7-7h14M128 25v14m-7-7h14'/%3E%3Cpath d='M32 64h18v16h18v16h28M128 96h-12V64h-20M32 128l8-8 8 8-8 8z'/%3E%3Crect x='57' y='57' width='14' height='14' rx='2'/%3E%3Crect x='121' y='25' width='14' height='14' rx='2'/%3E%3C/g%3E%3Cg fill='%2300F0FF' opacity='.08'%3E%3Ccircle cx='68' cy='96' r='2'/%3E%3Ccircle cx='96' cy='96' r='2'/%3E%3Ccircle cx='116' cy='64' r='2'/%3E%3C/g%3E%3C/svg%3E"),
        linear-gradient(rgba(0, 240, 255, .065) 1px, transparent 1px),
        linear-gradient(90deg, rgba(0, 240, 255, .065) 1px, transparent 1px),
        linear-gradient(rgba(0, 240, 255, .03) 1px, transparent 1px),
        linear-gradient(90deg, rgba(0, 240, 255, .03) 1px, transparent 1px);
      background-position: center top, left center, right center, 0 0, 0 0, 0 0, 0 0, 0 0;
      background-repeat: no-repeat, no-repeat, no-repeat, repeat, repeat, repeat, repeat, repeat;
      background-size: 100% 720px, 520px 100%, 520px 100%, 160px 160px, 160px 160px, 160px 160px, 32px 32px, 32px 32px;
      color: var(--text);
      font-family: var(--sans);
      font-size: 15px;
      line-height: 1.8;
    }
```

## 色彩規範

- 頁面背景：`#090D16`
- 卡片底色：`#111827`
- 卡片邊框：`1px solid #1E293B`
- 主文字：`#F1F5F9`
- 次要文字：`#94A3B8`
- 主強調色：賽博青 `#00F0FF`、電光綠 `#10B981`，用於優化指標與重點。
- 對比警示色：`#F43F5E`，用於瓶頸與高複雜度指標。

## 字型與公式

- 引入 Google Fonts：`Inter`、`JetBrains Mono`、`Noto Sans TC`。
- 使用 KaTeX CDN 渲染 LaTeX 公式。
- 所有時間複雜度（例如 `$O(N)$`、`$O(N^2)$`）與技術關鍵字，皆以 `JetBrains Mono` 字型搭配高對比、圓角膠囊 Badge 呈現。
- 區塊公式 `$$...$$` 必須置於深色終端機框線區塊中，並附有 `FORMULA` 標頭。

## 版面結構

- 單欄居中，內容最大寬度 `860px`。
- 頂部科技感狀態列呈現 Category、Tags、Date。
- 主內容放置於主版面卡片區。
- 補充內容放入預設收合的 `<details>` Appendix 區域。
- CSS 全部內嵌於單一 HTML 檔案，不建立外部樣式表。
