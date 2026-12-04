# Stage 3 A4 直式 PNG 圖卡規範

## 版面與輸出

- 輸出為單頁資訊圖表（Infographic），畫布嚴格固定為 `1240px × 1754px`，A4 直式比例 `1 : 1.414`。
- 內容須在單頁內完整呈現，不可有捲軸、元素溢出或文字截斷。
- 檔案命名依專案規範：`png/01-<topic-slug>.png`。

## 視覺風格

- 採用「現代科技藍圖 × Bento Grid 資訊圖表」風格。
- 背景須與 `html/01-kv-cache-explained.html` 完全一致：深曜石黑 `#090D16`、雙層工程網格、頂部與側邊徑向光暈，以及低對比 HUD 十字準星、菱形與電路折線圖案。
- 亮青 `#38BDF8` 與琥珀橘 `#FB923C` 保留作為 Bento 卡片、流程圖與數據的對比強調色；它們不取代固定底色。
- 資訊以易掃讀的卡片分區呈現，確保文字對比清晰、留白充足。
- 所有 Bento 卡片使用與 Stage 2 相同的半透明深色毛玻璃表面：`rgba(17, 24, 39, 0.85)`、`1px solid #1E293B` 與 `backdrop-filter: blur(10px)`；可保留各卡片原有的青／橘強調邊線。

### 固定背景 CSS 模板

PNG 轉檔 HTML 的 `:root` 須定義 `--page: #090D16`、`--text`、`--sans`。下列 `body` 區塊須逐字沿用 HTML01 的背景設定，不另改網格尺寸、光暈位置、底紋或透明度：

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

### 固定 Bento 卡片玻璃表面

內容卡片沿用 HTML01 的深色玻璃表面；Bento 版面可自行設定寬高與圓角，但不得改變底色、邊框色或模糊量：

```css
    .panel {
      border: 1px solid #1E293B;
      background: rgba(17, 24, 39, 0.85);
      -webkit-backdrop-filter: blur(10px);
      backdrop-filter: blur(10px);
    }
```

## 必要圖卡元素

- 頂部主題徽章 `GENAI CARD #01`、主標題與精簡副標。
- 核心注意力公式，置於高亮公式卡片中。
- 中央高精細內嵌 SVG 概念插圖，清晰比較「無 Cache 時每步重算全部歷史方塊」與「有 KV Cache 時鎖定舊方塊、只計算新 Token」的流程。
- 關鍵數據對比表，說明重複計算、KV 投影與注意力查詢的差異；複雜度標示須避免誤導整體注意力成本。
- 底部一句話總結框；不放入過長的補充區域內容。

## 公式及圖像來源

- 數學公式使用 LaTeX，由 KaTeX 渲染後再輸出 PNG。
- 中央概念插圖須以 HTML 內嵌 SVG 製作；不得引用外部圖片素材。
- 用無頭瀏覽器以 `1240 × 1754` viewport 擷取 PNG，輸出前確認畫布尺寸、公式可見與內容未溢出。
