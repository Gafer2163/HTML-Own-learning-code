# 現代 CSS 進階秘笈：從 `var()`、`@property` 到大佬私藏黑科技

> **寫給新手的序言**：很多人以為 CSS 只是用來「改顏色、調字體、置中對齊」的簡單樣式表。但到了現代，CSS 已經進化成一門具備變數運算、物理動畫、條件邏輯與色彩系統的強大語言。這份指南將用最白話的比喻、豐富的程式碼範例與視覺化結果圖解，帶你從零開始，一步步掌握連資深工程師（大佬）都在偷偷用的 CSS 必殺技！

---

## 目錄

1. [第一章：CSS 變數（`var()`）— 不只是存顏色那麼簡單](#第一章css-變數var-不只是存顏色那麼簡單)
2. [第二章：`@property` — 打破 CSS 動畫魔咒的終極武器](#第二章property-打破-css-動畫魔咒的終極武器)
3. [第三章：CSS `animation` 深度解析 — 打造電影級動態手感](#第三章css-animation-深度解析-打造電影級動態手感)
4. [第四章：大佬私藏的現代 CSS 黑科技](#第四章大佬私藏的現代-css-黑科技)
5. [第五章：終極綜合實戰 — 打造一張「大佬級」互動卡片](#第五章終極綜合實戰-打造一張大佬級互動卡片)
6. [第六章：效能優化與新手避坑指南](#第六章效能優化與新手避坑指南)

---

# 第一章：CSS 變數（`var()`）— 不只是存顏色那麼簡單

## 1.1 基礎概念：什麼是 CSS 變數？

你可以把 CSS 變數（正式名稱為 **Custom Properties，自訂屬性**）想像成一個**「貼了標籤的儲物箱」**。

* **宣告變數**：必須以兩個連字號 `--` 開頭（例如 `--main-color: #3b82f6;`）。
* **使用變數**：透過 `var(--變數名稱)` 來取出箱子裡的值。

```css
/* 通常把全域變數放在 :root（代表整個 HTML 根元素） */
:root {
  --brand-color: #6366f1;
  --card-radius: 16px;
  --spacing-md: 20px;
}

.button {
  background-color: var(--brand-color);
  border-radius: var(--card-radius);
  padding: var(--spacing-md);
}
```

### 為什麼不用 Sass/SCSS 變數就好？
Sass 變數在編譯成 CSS 後就「寫死」了；而原生 CSS 變數是**活在瀏覽器裡的**！這代表它支援**即時修改**、**響應式切換**、**繼承**，還能直接與 JavaScript 對話。

---

## 1.2 作用域（Scope）與繼承（Inheritance）

CSS 變數遵循 DOM 樹的繼承規則：外層定義的變數，內層都用得到；但如果內層重新定義了同名變數，就只會影響該元素及其子元素。

### 視覺化結果圖解：作用域覆寫

```text
  :root  [ --btn-bg: 藍色 (#3b82f6) ]
    │
    ├── <button> 普通按鈕          ──▶ 背景顯示：【藍色】
    │
    └── <section class="danger-zone">  [ --btn-bg: 紅色 (#ef4444) ]
          │
          ├── <button> 刪除按鈕    ──▶ 背景顯示：【紅色】(被區域覆寫)
          └── <button> 取消按鈕    ──▶ 背景顯示：【紅色】(繼承自 danger-zone)
```

```css
:root {
  --btn-bg: #3b82f6;
}

.danger-zone {
  /* 只需要改這個變數，裡面的所有按鈕都會自動變紅，不用重寫按鈕樣式！ */
  --btn-bg: #ef4444;
}

button {
  background: var(--btn-bg);
  color: white;
  padding: 10px 20px;
}
```

> **實戰應用**：這正是現代網站「一鍵切換深色模式（Dark Mode）」的核心原理！只要在 `html[data-theme="dark"]` 上重新賦值一遍變數，整個網站的顏色就會瞬間切換。

---

## 1.3 防呆機制：備用值（Fallback）

如果你呼叫了一個「還沒定義」的變數，你可以在 `var()` 的第二個參數加上**備用值**，避免樣式壞掉：

```css
.card {
  /* 如果 --card-bg 不存在，就使用 #ffffff */
  background: var(--card-bg, #ffffff);

  /* 甚至可以巢狀備用：先找 --primary，沒有就找 --secondary，再沒有就用黑色 */
  color: var(--primary, var(--secondary, #000000));
}
```

---

## 1.4 大佬才知道的 `var()` 三大黑科技

### 黑科技 1：用單一索引變數實現「階梯式交錯動畫（Staggered Animation）」

以前想讓 5 個列表項目依序淡入，要寫 5 個 `:nth-child()`。大佬只要在 HTML 加上行內變數 `--i`，CSS 一行搞定！

```html
<ul>
  <li style="--i: 0;">第一項</li>
  <li style="--i: 1;">第二項</li>
  <li style="--i: 2;">第三項</li>
  <li style="--i: 3;">第四項</li>
</ul>
```

```css
li {
  opacity: 0;
  animation: fadeIn 0.5s ease forwards;
  /* 每個項目的延遲時間 = 自己的編號 × 0.12秒 */
  animation-delay: calc(var(--i) * 0.12s);
}

@keyframes fadeIn {
  to { opacity: 1; transform: translateY(0); }
}
```

**視覺化時間軸結果：**
```text
時間 (秒)  0.0s    0.12s   0.24s   0.36s   0.5s    0.62s   0.74s   0.86s
項目 0:   [████████████████████]
項目 1:           [████████████████████]
項目 2:                   [████████████████████]
項目 3:                           [████████████████████]
          ▲ 產生極具高級感的「波浪依序入場」視覺效果！
```

---

### 黑科技 2：滑鼠追蹤聚光燈（CSS 變數 + 3 行 JS）

很多高級官網（如 Linear、Stripe）的卡片，滑鼠移過去時邊框和背景會有發光聚光燈跟著跑。原理就是用 JS 把滑鼠座標塞進 CSS 變數裡，剩下的交給 CSS 渲染：

```css
.spotlight-card {
  position: relative;
  background: #111827;
  /* 利用 --mouse-x 和 --mouse-y 控制放射狀漸層的圓心位置 */
  background-image: radial-gradient(
    300px circle at var(--mouse-x, 50%) var(--mouse-y, 50%),
    rgba(99, 102, 241, 0.35),
    transparent 80%
  );
}
```

```javascript
card.addEventListener('mousemove', (e) => {
  const rect = card.getBoundingClientRect();
  card.style.setProperty('--mouse-x', `${e.clientX - rect.left}px`);
  card.style.setProperty('--mouse-y', `${e.clientY - rect.top}px`);
});
```

**視覺效果示意圖：**
```text
┌────────────────────────────────────┐
│                       . ' ' .      │
│                     '  ╭───╮  '    │
│                    │   │ ↗ │   │   │  ◀── 滑鼠游標所在位置
│                     '  ╰───╯  '    │      周圍散發柔和紫藍色光暈
│                       ' . . '      │
│   深色卡片背景                      │
└────────────────────────────────────┘
```

---

### 黑科技 3：空白開關技巧（The Space Toggle Trick）

這是 CSS 界最著名的奇技淫巧之一。在 CSS 中，`--var: initial;` 代表無效（會觸發備用值），而 `--var: ;`（一個空白字元）代表**有效但為空**！

利用這個特性，你可以用**一個變數**同時切換多個屬性（例如「一鍵切換卡片是否啟用圓角與陰影」）：

```css
:root {
  --ON: initial;  /* 觸發 var() 裡面的備用值 */
  --OFF: ;        /* 覆蓋成空值，不生效 */
}

.card {
  --is-fancy: var(--OFF); /* 預設關閉炫砲模式 */

  /* 當 --is-fancy 是 --ON 時，會輸出後面的值；是 --OFF 時則無效 */
  box-shadow: var(--is-fancy, 0 20px 40px rgba(0,0,0,0.3));
  border-radius: var(--is-fancy, 24px);
}

.card.premium {
  --is-fancy: var(--ON); /* 只要切換這一行，上面所有樣式同時開啟！ */
}
```

---

# 第二章：`@property` — 打破 CSS 動畫魔咒的終極武器

## 2.1 新手一定遇過的痛點：為什麼漸層背景不能做動畫？

如果你試過寫這段 CSS，想讓背景漸層平滑過渡顏色，你會發現它**完全沒有動畫**，而是「啪」一聲瞬間跳過去：

```css
/* ❌ 失敗的寫法：瀏覽器不知道怎麼在兩個漸層之間補間 */
.box {
  --color-a: #ff0080;
  background: linear-gradient(90deg, var(--color-a), #7928ca);
  transition: --color-a 1s;
}
.box:hover {
  --color-a: #00dfd8; /* 結果：瞬間變色，沒有過渡動畫！ */
}
```

### 為什麼會這樣？
因為對於普通 CSS 變數，瀏覽器只把它當成**「一串無意義的文字（String）」**。瀏覽器不知道 `#ff0080` 是一個顏色、也不知道 `0deg` 是一個角度，所以它沒辦法計算 $0\%$ 到 $100\%$ 中間的過渡數值！

```text
【普通 CSS 變數的視角】
"--angle: 0deg"  ───────(瀏覽器：這是什麼鬼文字？算不出來！)───────▶  "--angle: 360deg"
結果：在 50% 的時候突然瞬間跳變，毫無動畫。

【使用 @property 註冊後的視角】
"--angle: 0deg"  ──▶ 36deg ──▶ 72deg ──▶ ... ──▶ 180deg ──▶ ... ──▶  "--angle: 360deg"
(瀏覽器：喔！你告訴我它是 <angle> 角度類型，那我會做數學補間計算！)
結果：絲般順滑的 60fps 連續動畫！
```

---

## 2.2 `@property` 語法詳解

`@property` 是 **CSS Houdini** 家族中最受歡迎的標準，現在已經獲得所有現代瀏覽器（Chrome, Edge, Safari, Firefox）全面支援。它就像 TypeScript 一樣，幫 CSS 變數加上**「型別定義」**！

```css
@property --angle {
  syntax: '<angle>';      /* 1. 告訴瀏覽器這是什麼型別（必填） */
  inherits: false;        /* 2. 是否允許子元素繼承（必填） */
  initial-value: 0deg;    /* 3. 預設初始值，必須符合 syntax（必填） */
}
```

### 常用 `syntax` 型別速查表

| Syntax 語法 | 代表含義 | 範例值 |
| :--- | :--- | :--- |
| `'<color>'` | 顏色 | `#ff0000`, `rgb(0,0,0)`, `oklch(...)` |
| `'<length>'` | 長度單位 | `10px`, `2rem`, `50vw` |
| `'<percentage>'` | 百分比 | `50%`, `100%` |
| `'<angle>'` | 角度 | `0deg`, `180deg`, `1turn` |
| `'<number>'` | 浮點數（可小數） | `0`, `1.5`, `100` |
| `'<integer>'` | 整數（常用於計數器） | `0`, `42`, `100` |
| `'<length-percentage>'` | 長度或百分比 | `20px` 或 `50%` |
| `'*'` | 任意值（不可動畫） | 任何字元 |

---

## 2.3 實戰範例 1：超炫酷「流光旋轉霓虹邊框」

很多科技感網站（如 Vercel、AI 產品官網）都有一道霓虹光沿著卡片邊框不斷旋轉。用 `@property` 配合 `conic-gradient`（錐形漸層），不用 Canvas、不用 JS，純 CSS 輕鬆實現！

```css
/* 步驟 1：定義可動畫的角度變數 */
@property --border-angle {
  syntax: '<angle>';
  inherits: false;
  initial-value: 0deg;
}

.neon-card {
  position: relative;
  width: 300px;
  height: 180px;
  border-radius: 16px;
  background: #0f172a;
  color: white;
  display: grid;
  place-items: center;
  z-index: 1;
}

/* 步驟 2：在卡片背後放一層稍大的漸層發光層 */
.neon-card::before {
  content: '';
  position: absolute;
  inset: -3px; /* 決定邊框的粗細 */
  border-radius: 19px;
  z-index: -1;
  background: conic-gradient(
    from var(--border-angle),
    transparent 20%,
    #38bdf8 50%,
    #a855f7 80%,
    transparent 100%
  );
  /* 步驟 3：直接對變數做旋轉動畫！ */
  animation: spin-border 3s linear infinite;
}

@keyframes spin-border {
  to {
    --border-angle: 360deg;
  }
}
```

### 視覺化分鏡結果圖

```text
   [ 0.0 秒：0deg ]            [ 0.75 秒：90deg ]          [ 1.5 秒：180deg ]
   ═════▶ (藍紫光流)           ┌──────────────────┐        ┌──────────────────┐
  ┌──────────────────┐         │                  │║       │                  │
  │                  │         │    AI 科技卡片    │║       │    AI 科技卡片    │
  │    AI 科技卡片    │         │                  │▼       │                  │
  │                  │         └──────────────────┘        └──────────────────┘
  └──────────────────┘                                      ◀═════ (光流轉到底部)
```

---

## 2.4 實戰範例 2：純 CSS 數字滾動計數器（0 跑到 100！）

想知道大佬怎麼「一行 JS 都不寫」，就讓畫面上的數字從 0 動畫跳動到 100 嗎？答案是 `@property`（設定 `<integer>`）搭配 CSS `counter()`！

```css
@property --num {
  syntax: '<integer>';
  initial-value: 0;
  inherits: false;
}

.counter {
  /* 讓 --num 在 2 秒內從 0 跑到 100 */
  animation: count-up 2s ease-out forwards;
  /* 把變數值綁定到 CSS 計數器 */
  counter-reset: my-count var(--num);
  font-size: 4rem;
  font-weight: bold;
}

.counter::after {
  /* 把計數器的數字印在畫面上 */
  content: counter(my-count) "%";
}

@keyframes count-up {
  from { --num: 0; }
  to   { --num: 100; }
}
```

**視覺化結果：**
```text
[0.0s]  0%   ──▶  [0.5s]  48%  ──▶  [1.0s]  79%  ──▶  [1.5s]  94%  ──▶  [2.0s]  100%
```

---

# 第三章：CSS `animation` 深度解析 — 打造電影級動態手感

## 3.1 `animation` 屬性全拆解

一個完整的動畫簡寫長這樣：
```css
animation: bounce 1.5s cubic-bezier(0.34, 1.56, 0.64, 1) 0.2s infinite alternate both;
/*         名稱    時長         時間曲線(緩動)             延遲   次數      方向      填充模式 */
```

### 視覺化時間軸圖解

```text
開始觸發
  │
  ├── 0.2s 延遲 ──┤├──────── 1.5s 播放週期 1 ────────┤├──────── 1.5s 播放週期 2 (反向) ────────┤
  │  (delay)      │  0% ──────────────────────▶ 100% │ 100% ◀────────────────────── 0%         │
```

---

## 3.2 `animation-fill-mode` 四種模式完全圖解

新手最常問：「為什麼我的動畫播完之後，元素會**突然閃回原位**？」
答案就在 `animation-fill-mode`，它決定了**「動畫開始前（延遲期間）」**與**「動畫結束後」**元素該長什麼樣子。

假設原點位置在 `0px`，動畫是從 `50px` 移動到 `200px`：

```text
模式 (fill-mode)  │ 動畫開始前 (delay) │ 動畫播放中        │ 動畫結束後
──────────────────┼───────────────────┼──────────────────┼──────────────────
none (預設)       │ 停在 0px          │ 50px ─────▶ 200px │ 瞬間彈回 0px ❌
forwards          │ 停在 0px          │ 50px ─────▶ 200px │ 停留在 200px ✅
backwards         │ 馬上跳到 50px     │ 50px ─────▶ 200px │ 瞬間彈回 0px
both (最推薦！)   │ 馬上跳到 50px     │ 50px ─────▶ 200px │ 停留在 200px ✅
```

> **大佬建議**：寫入場動畫（例如淡入上滑）時，幾乎總是優先使用 `both`，這樣在 `animation-delay` 期間元素就已經處於隱藏的起始狀態，不會在畫面上閃爍一下才開始動畫。

---

## 3.3 動畫的靈魂：時間曲線（Timing Functions）

同樣是移動 `200px`，為什麼別人的動畫看起來像 iOS 一樣絲滑高級，你的卻像機器人一樣僵硬？秘訣就在時間曲線！

### 1. `cubic-bezier(x1, y1, x2, y2)` — 貝茲曲線
它透過兩個控制點定義時間進度 $t \in [0, 1]$ 與動畫進度的關係。如果你把 `y2` 設得**大於 1**（例如 `1.56`），就能做出「衝過頭再彈回來（Overshoot）」的 Q 彈手感！

```text
進度 (Progress)
1.2 │              ╭───╮        ◀── y > 1：衝過頭再回彈 (彈性手感)
1.0 │─────────────╯     ╰─────  ◀── 終點 (1, 1)
    │           ╱
0.5 │         ╱
    │       ╱
0.0 └──────┴──────────────────▶ 時間 (Time)
    0.0    0.3    0.6    1.0
```

**私藏黃金貝茲曲線清單：**
* **高級絲滑減速（Apple 風）**：`cubic-bezier(0.22, 1, 0.36, 1)`
* **Q 彈回彈感（按鈕、彈窗）**：`cubic-bezier(0.34, 1.56, 0.64, 1)`
* **俐落快入快出**：`cubic-bezier(0.85, 0, 0.15, 1)`

---

### 2. `steps(n)` — 階梯式跳躍（像素遊戲 & 打字機特效）
`steps()` 不做平滑過渡，而是把動畫切成 $n$ 個瞬間跳躍的畫面，就像傳統定格動畫一樣。

```css
/* 經典純 CSS 打字機效果（假設字數為 12 字元） */
.typewriter {
  width: 0;
  overflow: hidden;
  white-space: nowrap;
  border-right: 3px solid #38bdf8;
  font-family: monospace;
  animation:
    typing 2.4s steps(12, end) forwards,
    blink 0.6s step-end infinite;
}

@keyframes typing {
  to { width: 12ch; } /* 1ch 等於等寬字體下 1 個字元的寬度 */
}

@keyframes blink {
  50% { border-color: transparent; }
}
```

**視覺化分鏡結果：**
```text
Step 1:  H|
Step 2:  He|
Step 3:  Hel|
...
Step 12: Hello World!|   (游標一閃一閃)
```

---

### 3. 大佬新寵：`linear()` 函數 — 純 CSS 物理彈簧與重力反彈！

以前 `cubic-bezier` 只能有兩個控制點，所以**不可能**做出「球掉到地上反彈 3 次」的真實物理效果，只能靠寫一堆 `@keyframes` 百分比或引入 JS 物理引擎。

現代 CSS 新增了 `linear()` 函數（注意：有括號！跟關鍵字 `linear` 不同），它允許你填入一連串的座標點，讓瀏覽器自動串連成任意複雜的物理曲線！

```css
.bouncy-ball {
  /* 真實物理重力反彈曲線（可用線上工具 linear-easing-generator 生成） */
  animation: drop 1.2s linear(
    0, 0.004, 0.016, 0.035, 0.063, 0.098, 0.141, 0.191, 0.25, 0.316,
    0.391, 0.473, 0.563, 0.66, 0.766, 0.879, 1,
    0.896, 0.812, 0.748, 0.703, 0.678, 0.672, 0.686, 0.719, 0.772, 0.844, 0.936, 1,
    0.949, 0.918, 0.906, 0.914, 0.941, 0.988, 1
  ) forwards;
}

@keyframes drop {
  from { transform: translateY(-200px); }
  to   { transform: translateY(0); }
}
```

**視覺化彈跳軌跡圖：**
```text
高度
200px │ ●
      │  ╲
100px │   ╲         ╭──╮
      │    ╲       ╱    ╲      ╭╮
  0px │─────●─────●──────●────●──●──▶ 時間
           落地1  反彈1  落地2 反彈2 靜止
```

---

## 3.4 顛覆前端的殺手級特性：滾動驅動動畫（Scroll-Driven Animations）

以前要做「頁面頂部的閱讀進度條」，或是「滾動網頁時圖片慢慢放大浮現」，必須綁定 JS 的 `scroll` 事件並瘋狂計算位置，很容易造成畫面卡頓。

現在，純 CSS 只要加上一行 `animation-timeline`，動畫的進度就會直接跟**捲軸（Scrollbar）**綁定，而且完全跑在 GPU 合成執行緒上，絲滑無比！

### 範例 A：純 CSS 頂部閱讀進度條（`scroll()`）

```css
.reading-progress-bar {
  position: fixed;
  top: 0;
  left: 0;
  width: 100%;
  height: 5px;
  background: linear-gradient(90deg, #38bdf8, #818cf8);
  transform-origin: left;

  animation: grow-bar linear;
  /* 核心：將動畫時間軸綁定到整個頁面的垂直捲動進度！ */
  animation-timeline: scroll(root block);
}

@keyframes grow-bar {
  from { transform: scaleX(0); }
  to   { transform: scaleX(1); }
}
```

### 範例 B：元素進入視野時自動淡入放大（`view()`）

```css
.reveal-image {
  animation: reveal-up linear both;
  /* 核心：當這張圖片進入可視區域（Viewport）時觸發進度 */
  animation-timeline: view();
  /* 控制在「剛進入畫面 0%」到「到達畫面 40% 高度」這段區間內播完動畫 */
  animation-range: entry 0% cover 40%;
}

@keyframes reveal-up {
  from { opacity: 0; transform: scale(0.85) translateY(50px); }
  to   { opacity: 1; transform: scale(1) translateY(0); }
}
```

**視覺化運作原理：**
```text
  ┌──────────────────────────┐ ◀── 瀏覽器視窗頂部 (100%)
  │                          │
  │    [ 圖片已完全清晰 100% ] │ ◀── cover 40%（動畫完成）
  │            ▲             │
  │            │ 隨著滑鼠往下滾，圖片自動變大且變清晰
  │            │             │
  ├────────────┴─────────────┤ ◀── 瀏覽器視窗底部 (entry 0%，動畫開始)
  │    [ 圖片半透明縮小 0% ]   │
  └──────────────────────────┘
```

---

# 第四章：大佬私藏的現代 CSS 黑科技

除了變數與動畫，現代 CSS 還藏了許多能讓你少寫幾百行 JavaScript 的神級特性。

## 4.1 終結十年的痛點：平滑動畫化 `height: auto`

以前 CSS 有一個著名的世紀難題：你沒辦法對 `height: 0` 到 `height: auto` 做過渡動畫（例如手風琴摺疊選單），因為瀏覽器沒辦法計算 `auto` 是幾像素。

現在，現代 CSS 推出了終極解法：`interpolate-size: allow-keywords`！

```css
:root {
  /* 只要在根元素加上這一行，整個網站都解鎖了關鍵字（auto, min-content）的動畫能力！ */
  interpolate-size: allow-keywords;
}

.accordion-content {
  height: 0;
  overflow: hidden;
  transition: height 0.4s ease;
}

.accordion.open .accordion-content {
  /* 現在可以直接動畫到 auto 了！不用再寫醜陋的 max-height: 9999px！ */
  height: auto;
}
```

> **補充（向下相容技巧）**：如果需要支援更舊的瀏覽器，大佬們會使用 **CSS Grid 技巧**：將父層設為 `display: grid; grid-template-rows: 0fr; transition: grid-template-rows 0.4s;`，展開時改為 `1fr`，裡面的內容加上 `overflow: hidden`，同樣可以完美實現 `height: auto` 動畫！

---

## 4.2 `@starting-style` — 讓 `display: none` 也能優雅淡入

過去，當一個彈窗（Modal）從 `display: none` 切換成 `display: block` 時，CSS `transition` 是不會觸發的，因為元素原本「不存在於畫面上」，沒有起點狀態。

現在透過 `@starting-style` 和 `transition-behavior: allow-discrete`，純 CSS 就能讓 `<dialog>` 或隱藏元素擁有完美的進出場動畫！

```css
.modal {
  opacity: 1;
  transform: scale(1);
  transition: opacity 0.3s, transform 0.3s, display 0.3s allow-discrete;
}

/* 定義元素「剛從 display: none 出現的那一瞬間」的初始狀態 */
@starting-style {
  .modal {
    opacity: 0;
    transform: scale(0.9);
  }
}

.modal.hidden {
  display: none;
  opacity: 0;
  transform: scale(0.9);
}
```

---

## 4.3 `:has()` 父選擇器 — 免 JS 的純 CSS 狀態機

CSS 以前只能「由外往內」選（選子元素），不能「由內往外」選。`:has()` 徹底改變了遊戲規則，它被稱為**「父選擇器」**，你可以把它讀作「如果某個元素裡面**包含**了...」。

### 實戰 1：滑鼠移到其中一張卡片，讓「其他卡片」變暗模糊！
```css
/* 如果 .card-grid 裡面「有任何一張卡片正在被 hover」，就把「沒被 hover 的卡片」變暗！ */
.card-grid:has(.card:hover) .card:not(:hover) {
  opacity: 0.4;
  filter: blur(2px);
  transform: scale(0.96);
}
```

**視覺化結果圖：**
```text
┌──────────┐    ┌────────────┐    ┌──────────┐
│  卡片 1   │    │  ★ 卡片 2  │    │  卡片 3   │
│ (模糊變暗) │    │ (高亮放大) │    │ (模糊變暗) │
└──────────┘    └────────────┘    └──────────┘
                      ▲ 滑鼠停在這裡
```

### 實戰 2：根據內容動態調整排版
```css
/* 如果卡片裡面「有圖片」，就用左右兩欄排版；沒圖片就單欄置中 */
.card:has(img) {
  display: grid;
  grid-template-columns: 120px 1fr;
}
```

---

## 4.4 現代色彩魔法：`color-mix()` 與相對色彩語法

設計師給了你一個主色 `--brand: #3b82f6`，但你需要它的「淺 20% 當背景」、「深 30% 當 Hover」、「半透明當陰影」。以前要手動調色或靠 Sass，現在原生 CSS 一行搞定！

```css
:root {
  --brand: #3b82f6;
}

.btn {
  background: var(--brand);
  /* 混合 80% 主色 + 20% 白色，自動生成柔和邊框色 */
  border: 2px solid color-mix(in oklch, var(--brand) 80%, white);
}

.btn:hover {
  /* 混合 85% 主色 + 15% 黑色，自動生成 Hover 深色 */
  background: color-mix(in oklch, var(--brand) 85%, black);
}

.btn-ghost {
  /* 相對色彩語法：直接從現有變數抽離出通道，並把透明度改為 15%！ */
  background: oklch(from var(--brand) l c h / 0.15);
  color: var(--brand);
}
```

> **為什麼大佬都在用 `oklch`？**
> 傳統的 RGB 或 HSL 色彩空間在混合顏色時，中間很容易出現「髒髒灰灰的顏色」，且人類眼睛覺得一樣亮的黃色和藍色在 HSL 中數值卻差很多。`oklch` 是基於**人類視覺感知均勻性**設計的色彩空間，用它來做漸層與混色永遠乾淨漂亮！

---

## 4.5 容器查詢 `@container` — 真正的組件級響應式

以前我們用 `@media (max-width: 768px)`，這是看**「整個瀏覽器視窗的寬度」**。
但如果同一張「商品卡片」，在主畫面裡很寬（適合左右排版），在側邊欄裡很窄（適合上下排版），這時候視窗寬度明明沒變，`@media` 就沒輒了。

`@container` 讓組件可以根據**「自己父容器的大小」**來決定長相！

### 視覺化比較圖

```text
【傳統 @media】：只看整個瀏覽器視窗
┌─────────────────────────────────────────────────────┐
│  主區塊 (寬 800px)             │ 側邊欄 (寬 250px)    │
│  ┌─────────────────────────┐  │ ┌────────────────┐  │
│  │ [圖] 文字被擠爆也沒辦法   │  │ │ [圖] 文字被擠爆 │  │  ❌ 兩邊被迫用同一套排版
│  └─────────────────────────┘  │ └────────────────┘  │
└─────────────────────────────────────────────────────┘

【現代 @container】：卡片各自看自己的容器寬度
┌─────────────────────────────────────────────────────┐
│  主區塊 (容器寬 800px)          │ 側邊欄 (容器寬 250px)│
│  ┌─────────────────────────┐  │ ┌────────────────┐  │
│  │ [大圖]  標題與詳細介紹    │  │ │     [大圖]      │  │  ✅ 寬容器：左右排版
│  └─────────────────────────┘  │ │  標題與介紹     │  │  ✅ 窄容器：自動變上下排版
│                               │ └────────────────┘  │
└─────────────────────────────────────────────────────┘
```

```css
/* 1. 宣告這個外框是一個「可被查詢的容器」 */
.card-wrapper {
  container-type: inline-size;
  container-name: card-box;
}

/* 2. 當容器寬度大於 400px 時，自動切換成左右橫向排版 */
@container card-box (min-width: 400px) {
  .card {
    display: flex;
    gap: 20px;
  }
}
```

---

## 4.6 `@layer`（層疊圖層）— 徹底告別 `!important` 地獄

大型專案中最痛苦的就是樣式權重打架：第三方套件寫了 `.btn.primary#submit`，你為了蓋過它只好寫 `!important`，最後整個專案到處都是 `!important`。

`@layer` 讓你像 Photoshop 圖層一樣，明確規定誰在上面、誰在下面。**後宣告的圖層，無條件覆蓋先宣告的圖層**，不管原本的選擇器有多長！

```css
/* 在檔案最上方，先排好優先級順序（越右邊權力越大！） */
@layer reset, framework, components, utilities;

@layer framework {
  /* 就算這裡寫了超級高權重的 ID 選擇器... */
  #app .sidebar ul li a.btn {
    background: gray;
  }
}

@layer utilities {
  /* 這裡只寫一個簡單的 class，依然無條件獲勝！因為 utilities 圖層在最上層！ */
  .bg-blue {
    background: #3b82f6;
  }
}
```

**權重優先級金字塔：**
```text
         ▲ 權力最高
   ┌─────────────────┐
   │ 未包在 @layer 裡 │  ◀── 散落在外的普通 CSS 永遠贏過任何 @layer
   ├─────────────────┤
   │ @layer utilities│  ◀── 工具類（如 Tailwind 的 text-red-500）
   ├─────────────────┤
   │@layer components│  ◀── 你自己寫的組件樣式
   ├─────────────────┤
   │@layer framework │  ◀── 第三方 UI 套件
   ├─────────────────┤
   │  @layer reset   │  ◀── CSS Reset（權力最低）
   └─────────────────┘
```

---

## 4.7 `clamp()` — 一行代碼搞定流體字體（免寫 Media Query）

想讓標題在手機上是 `24px`，在桌機上是 `56px`，中間尺寸平滑縮放？用 `clamp(最小值, 理想動態值, 最大值)`！

數學概念上，它等同於：
$$\text{result} = \max\Big(\text{min}, \min(\text{preferred}, \text{max})\Big)$$

```css
h1 {
  /* 最小不低於 1.5rem，平常跟著視窗寬度 5vw 縮放，最大不超過 3.5rem */
  font-size: clamp(1.5rem, 4vw + 1rem, 3.5rem);
}
```

---

# 第五章：終極綜合實戰 — 打造一張「大佬級」互動卡片

現在我們把前面學到的 **5 大黑科技**（`var()` + `@property` + `color-mix()` + `:has()` + `cubic-bezier`）全部融合在一起，打造一張既優雅又極具互動感的現代卡片組件！

### 預期視覺效果藍圖

```text
  ╭════════════════════════════╮
  ║  [✨ Pro 方案]  (霓虹流光)  ║  ◀── Hover 時邊框出現流動漸層
  ║                            ║
  ║   $29 / 月                 ║
  ║   解鎖所有進階功能與特效    ║
  ║                            ║
  ║  ┌──────────────────────┐  ║
  ║  │   立即升級  ──▶      │  ║  ◀── Hover 按鈕時，整張卡片跟著微微發亮 (:has)
  ║  └──────────────────────┘  ║
  ╰════════════════════════════╯
```

### 完整可直接運行的 CSS 程式碼

```css
/* 1. 註冊可動畫角度變數 (@property) */
@property --glow-angle {
  syntax: '<angle>';
  inherits: false;
  initial-value: 0deg;
}

/* 2. 定義基礎設計變數 (var) */
:root {
  --accent: #6366f1;
  --surface: #0f172a;
}

.pro-card {
  position: relative;
  width: clamp(280px, 90%, 360px); /* 流體寬度 */
  padding: 2rem;
  border-radius: 20px;
  background: var(--surface);
  color: #f8fafc;
  transition: transform 0.4s cubic-bezier(0.34, 1.56, 0.64, 1);
  z-index: 1;
}

/* 3. 流光邊框偽元素 */
.pro-card::before {
  content: '';
  position: absolute;
  inset: -2px;
  border-radius: 22px;
  z-index: -1;
  background: conic-gradient(
    from var(--glow-angle),
    transparent 30%,
    var(--accent),
    color-mix(in oklch, var(--accent) 60%, #ec4899),
    transparent 70%
  );
  opacity: 0.4;
  transition: opacity 0.3s ease;
  animation: rotate-glow 4s linear infinite;
}

/* 卡片被 Hover 時，微幅浮起且光暈增強 */
.pro-card:hover {
  transform: translateY(-6px);
}
.pro-card:hover::before {
  opacity: 1;
}

/* 4. 按鈕樣式 (使用 color-mix 自動計算配色) */
.pro-btn {
  width: 100%;
  margin-top: 1.5rem;
  padding: 0.85rem 1.5rem;
  border: none;
  border-radius: 12px;
  font-weight: bold;
  color: white;
  cursor: pointer;
  background: var(--accent);
  transition: background 0.2s, transform 0.2s;
}

.pro-btn:hover {
  background: color-mix(in oklch, var(--accent) 85%, white);
  transform: scale(1.02);
}

/* 5. 父選擇器黑科技：當滑鼠指著「按鈕」時，卡片背景透出一層淡淡的品牌色光暈！ */
.pro-card:has(.pro-btn:hover) {
  box-shadow: 0 20px 50px color-mix(in oklch, var(--accent) 40%, transparent);
}

@keyframes rotate-glow {
  to { --glow-angle: 360deg; }
}
```

---

# 第六章：效能優化與新手避坑指南

學會了這麼多炫酷的動畫與特性，最後一定要懂瀏覽器的底層渲染邏輯，否則動畫一多，使用者的電腦風扇就會開始狂轉！

## 6.1 瀏覽器的渲染管線（Rendering Pipeline）

每次你改變一個 CSS 屬性，瀏覽器最多會經過以下步驟：

```text
  [1. Layout 佈局]  ──▶  [2. Paint 繪製]  ──▶  [3. Composite 合成 (GPU)]
  計算元素位置與大小      填滿顏色、陰影、文字     將圖層疊加顯示在螢幕上
  (⚠️ 最耗效能！)         (⚠️ 中等耗能)           (✅ 超快！60~120fps)
```

### 黃金法則：優先只動畫化「合成層屬性」
* **✅ 效能王者（只走 Composite）**：`transform`（位移、縮放、旋轉）、`opacity`（透明度）、`filter`（濾鏡）、`clip-path`。
* **❌ 效能殺手（觸發 Layout 重排）**：盡量不要在動畫裡頻繁改變 `top`、`left`、`width`、`height`、`margin`、`padding`。
  * *正確做法*：想讓元素往右移，用 `transform: translateX(100px)`，不要用 `left: 100px`！

## 6.2 `will-change` 的正確用法與陷阱

你可能會看過有人寫 `will-change: transform;` 來強制開啟 GPU 硬體加速。
* **⚠️ 警告**：千萬不要寫 `* { will-change: transform; }`！每個開啟 `will-change` 的元素都會吃掉一塊獨立的顯示卡記憶體，濫用反而會讓網頁崩潰或更卡。
* **✅ 正確用法**：只在確實出現卡頓的複雜動畫元素上局部使用，或在動畫結束後移除它。

## 6.3 貼心的無障礙設計：`prefers-reduced-motion`

世界上有一部分使用者患有前庭障礙（看太多晃動、縮放動畫會頭暈想吐），他們會在作業系統裡開啟「減少動態效果」。作為專業的前端開發者，別忘了加上這段保護機制：

```css
@media (prefers-reduced-motion: reduce) {
  *, *::before, *::after {
    animation-duration: 0.01ms !important;
    animation-iteration-count: 1 !important;
    transition-duration: 0.01ms !important;
    scroll-behavior: auto !important;
  }
}
```

---

## 附錄：現代 CSS 大佬思維速查表

| 遇到這個需求時... | 新手寫法 ❌ | 現代大佬寫法 ✅ |
| :--- | :--- | :--- |
| 讓背景漸層平滑變色 | 用 JS 改或放棄動畫 | `@property` 註冊 `<color>` 或 `<angle>` |
| 依序淡入 10 個卡片 | 寫 10 個 `:nth-child` | HTML 放 `--i`，CSS 用 `calc(var(--i) * 0.1s)` |
| 滾動網頁觸發進度條 | 監聽 JS `window.onscroll` | `animation-timeline: scroll()` / `view()` |
| 展開未知高度的選單 | 寫死 `max-height: 9999px` | `interpolate-size: allow-keywords` + `height: auto` |
| 根據子元素改變父樣式 | 用 JS 往上找 `parentElement` | 直接使用 `:has()` 選擇器 |
| 生成深淺配色與透明度 | 手動查色票寫死 10 個 Hex | `color-mix(in oklch, ...)` 或相對色彩語法 |
| 壓過第三方套件權重 | 瘋狂加 `!important` | 使用 `@layer` 管理樣式圖層 |
| 響應式字體縮放 | 寫 4 個 `@media` 斷點 | 一行 `font-size: clamp(min, vw, max)` |

---
*恭喜你讀完這份秘笈！現在打開你的編輯器，把第五章的互動卡片貼進去跑跑看，你已經正式踏入現代 CSS 大佬的領域了！*