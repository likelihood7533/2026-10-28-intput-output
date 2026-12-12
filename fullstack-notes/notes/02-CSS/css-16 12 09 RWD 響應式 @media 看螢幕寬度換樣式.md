# 12/09 RWD 響應式：@media 看螢幕寬度換樣式

> CSS｜進度：半懂｜上課日期：2026-12-09

## 一句話
`@media` 讓 CSS **看螢幕寬度換樣式**：電腦一種樣子、平板一種、手機一種。這就是 **RWD（響應式網頁**），同一個網頁在不同裝置上都好看。

上課檔案：`s20261217_03_media.html`、`s20261217_04_media.html`（檔名寫 1217，內容是 12/09 早上的課）

## 基本寫法
```css
@media screen and (max-width: 768px) {
    /* 螢幕寬度 768px 以下時，才套用這裡面的 CSS */
    body {
        background-color: lightyellow;
    }
}
```
| 部分 | 意思 |
|---|---|
| `@media` | 「當……的時候」 |
| `screen` | 螢幕（另一種是 `print` 列印） |
| `and` | 而且 |
| `(max-width: 768px)` | 寬度**最多** 768px，也就是 **768 以下** |
| `(min-width: 768px)` | 寬度**最少** 768px，也就是 **768 以上** |
| `{ ... }` | 條件成立時才套用的 CSS，裡面照常寫選擇器 |

**記法**：`max` 是「最多到這裡」→ 以下；`min` 是「至少要這麼寬」→ 以上。

## 範例一：min-width（03_media）
```css
body {
    background-color: pink;          /* 平常（小螢幕）是粉紅色 */
}

@media screen and (min-width: 768px) {
    body {
        background-color: lightgreen;   /* 768px 以上變淺綠色 */
    }
}
```
| 視窗寬度 | 背景 |
|---|---|
| 767px 以下（手機） | 粉紅色 |
| 768px 以上（平板、電腦） | 淺綠色 |

> **注意**：這個檔案的說明文字寫「480px or more」，是從 W3Schools 複製來的，程式實際寫的是 768px，以程式為準。

## 範例二：max-width 兩段（04_media）
```css
/* 平常（大螢幕） */
body { background-color: lightblue; }
.box {
    width: 300px;
    height: 300px;
    background-color: darkblue;
}

/* 768px 以下（平板） */
@media screen and (max-width: 768px) {
    body { background-color: lightyellow; }
    .box {
        width: 250px;
        height: 250px;
        background-color: darkorange;
    }
}

/* 576px 以下（手機） */
@media screen and (max-width: 576px) {
    body { background-color: lightpink; }
    .box {
        width: 150px;
        height: 150px;
        background-color: darkred;
    }
}
```
| 視窗寬度 | 背景 | 方塊 |
|---|---|---|
| 769px 以上 | 淺藍 | 300px 深藍 |
| 577～768px | 淺黃 | 250px 橘色 |
| 576px 以下 | 淺粉紅 | 150px 深紅 |

> **注意**：老師第二段的註解也寫「768px」，是複製時沒改，實際是 576px。

## 為什麼 576 那段一定要寫在後面？
視窗 500px 時，「768 以下」和「576 以下」**兩個條件都成立**。兩段裡的選擇器都是 `.box`，權重一樣（0-1-0），所以是**寫在後面的贏**，這就是今天早上學的[權重規則](../../notes/02-CSS/css-15%2012%2009%20CSS%20%E6%AC%8A%E9%87%8D%E6%80%8E%E9%BA%BC%E7%AE%97%20Specificity%20%21important.md)。

| 寫的順序 | 500px 時方塊是 |
|---|---|
| 768 在前、576 在後（老師的寫法） | 150px 深紅 ✓ |
| 576 在前、768 在後 | 250px 橘色 ✗（後面的 768 蓋掉了） |

**規則**：
- 用 `max-width`（大到小）：數字**由大寫到小**，768 → 576
- 用 `min-width`（小到大）：數字**由小寫到大**，576 → 768

## 兩種寫法：手機優先 vs 電腦優先
| | 手機優先 | 電腦優先 |
|---|---|---|
| 平常的 CSS 寫給誰 | 手機 | 電腦 |
| @media 用 | `min-width`（越來越寬時加東西） | `max-width`（越來越窄時改東西） |
| 老師的範例 | 03_media | 04_media |
| 現在比較推薦 | ✓（Bootstrap 也是這樣） | |

兩種都看得懂就好，同一個檔案裡**只選一種**，不要混用，比較不會亂。

## 常用的斷點（寬度分界）
Bootstrap 用的數字，也是老師範例裡的 576、768：

| 名稱 | 寬度 | 大概是 |
|---|---|---|
| 手機 | 576px 以下 | 直拿的手機 |
| sm | 576px 以上 | 橫拿的手機 |
| md | 768px 以上 | 平板 |
| lg | 992px 以上 | 小筆電 |
| xl | 1200px 以上 | 桌機螢幕 |

## 一定要有的 viewport
```html
<meta name="viewport" content="width=device-width, initial-scale=1.0">
```
這行告訴手機「用手機真正的寬度顯示」。**少了它，手機會假裝自己是 980px 寬的電腦**，@media 就不會照你想的生效。VS Code 的 `!` + `Tab` 骨架裡已經有了，不要刪掉。

（03_media 這個範例沒有這行，在電腦上拉視窗看沒問題，用手機看就會不準。）

## 怎麼測試
**方法一**：直接把瀏覽器視窗拉窄、拉寬，看顏色變化。

**方法二（推薦）**：按 `F12` 打開開發者工具 → 按 `Ctrl + Shift + M`（或左上角手機圖示）→ 上方可以選 iPhone、iPad，或直接打寬度。

## 自己試試
1. 在 04_media 加一段 `@media screen and (max-width: 400px)`，讓方塊變 100px 綠色。要寫在哪裡？
2. 把 04_media 改成手機優先：平常寫手機的樣式，再用 `min-width` 加上平板、電腦的樣式

<details>
<summary>看答案</summary>

1. 寫在 576 那段的**後面**，因為 400 比 576 小，`max-width` 要由大寫到小
2. 
```css
body { background-color: lightpink; }
.box { width: 150px; height: 150px; background-color: darkred; }

@media screen and (min-width: 577px) {
    body { background-color: lightyellow; }
    .box { width: 250px; height: 250px; background-color: darkorange; }
}
@media screen and (min-width: 769px) {
    body { background-color: lightblue; }
    .box { width: 300px; height: 300px; background-color: darkblue; }
}
```
</details>

相關：[12/09 CSS 權重](../../notes/02-CSS/css-15%2012%2009%20CSS%20%E6%AC%8A%E9%87%8D%E6%80%8E%E9%BA%BC%E7%AE%97%20Specificity%20%21important.md)・[11/25 Flex 排版](../../notes/02-CSS/css-11%2011%2025%20Flex%20%E6%8E%92%E7%89%88%E5%AF%A6%E4%BD%9C.md)・[AI 做的示範頁](../../notes/03-JavaScript/js-4%20AI%20%E5%81%9A%E7%9A%84%E7%A4%BA%E7%AF%84%E9%A0%81%20%E8%A4%87%E5%88%A9%E8%A8%88%E7%AE%97%20%E5%96%AE%E5%AD%97%E6%9F%A5%E8%A9%A2.md)（單字查詢那頁也用了 `@media`）

參考：[W3Schools CSS Media Queries](https://www.w3schools.com/css/css3_mediaqueries.asp)
