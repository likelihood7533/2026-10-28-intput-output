# 11/04 CSS 三種寫法、選擇器、權重

> CSS｜進度：半懂｜上課日期：2026-11-04

## 一句話
CSS 有三種寫法，最常用的是外部檔；選擇器用 `.` 找 class、`#` 找 id；**權重 id > class > 標籤**；`>` 是最常用的組合選擇器。

上課檔案：`s20261104/` 的 05_css、06_css、07_combinator、`css/style.css`

## CSS 的三種寫法
```html
<head>
    <!-- 1. 外部（external）：另外一個 .css 檔 -->
    <link rel="stylesheet" href="./css/style.css">

    <!-- 2. 內部（internal）：寫在 <style> 裡 -->
    <style>
        h3 { color: red; }
    </style>
</head>
<body>
    <!-- 3. 行內（inline）：直接寫在標籤上 -->
    <h3 style="color: lightblue;">Hello css</h3>
</body>
```
| 寫法 | 什麼時候用 |
|---|---|
| 外部 | 正式網站，很多頁共用一份樣式 |
| 內部 | 只有這一頁用的樣式 |
| 行內 | 老師說「學習、考試、只用一次才用」，平常少用 |

三種同時設定同一個東西時，**越靠近標籤的越優先**：行內 > 內部和外部（這兩個看誰寫在後面）。

## 三種基本選擇器
```css
.box { ... }    /* class：前面加 . */
#box2 { ... }   /* id：前面加 # */
p { ... }       /* 標籤：前面什麼都不加 */
```
| 選擇器 | HTML | 特性 |
|---|---|---|
| `.box` | `class="box"` | 群組，很多個元素可以用同一個 class |
| `#box2` | `id="box2"` | 單一，一頁裡同一個 id 只能有一個 |
| `p` | `<p>` | 所有這種標籤 |

### 權重：誰說了算
```html
<div id="box2" class="box"></div>
```
```css
.box  { background-color: lightblue; }
#box2 { background-color: lightpink; }
```
結果是粉紅色，因為 **id > class > 標籤**。分數的詳細算法見 [12/09 CSS 權重怎麼算](../../notes/02-CSS/css-15%2012%2009%20CSS%20%E6%AC%8A%E9%87%8D%E6%80%8E%E9%BA%BC%E7%AE%97%20Specificity%20%21important.md)。

## 組合選擇器
老師用三國人物當家族樹：
```html
<div class="parent-div p1">劉備
    <div class="child-div">劉封</div>
    <div class="child-div">劉禪
        <div class="child-child-div">劉31</div>
        <div class="child-child-div">劉32</div>
    </div>
</div>
<div class="parent-div p2">關羽 ...</div>
<div class="parent-div p3">張飛 ...</div>
```
| 寫法 | 選到誰 | 例子結果 | 常用嗎 |
|---|---|---|---|
| `.p1 > div` | 下一層（兒子） | 劉封、劉禪 | **最常用** |
| `.p1 div` | 裡面全部（子孫） | 劉封、劉禪、劉31、劉32 | 少用，容易選太多 |
| `.p1 + div` | 緊接在後面的一個兄弟 | 關羽 | 少用 |
| `.p1 ~ div` | 後面所有同一層的兄弟 | 關羽、張飛 | |
| `h1, p` | 兩個都選 | | 常用 |
| `*` | 全部元素 | | 常用來設 `box-sizing` |

> **注意**：空格和 `>` 差一個字差很多。期中考的 `.container > .container-left` 就是「container 的兒子」。

相關：[CSS 選擇器與盒模型](../../notes/02-CSS/css-2%20CSS%20%E9%81%B8%E6%93%87%E5%99%A8%E8%88%87%E7%9B%92%E6%A8%A1%E5%9E%8B.md)・上一堂：[用表格排版](../../notes/02-CSS/css-3%2010%2029%2011%2004%20%E7%94%A8%E8%A1%A8%E6%A0%BC%E6%8E%92%E7%89%88.md)・下一堂：[11/05 偽類與背景](../../notes/02-CSS/css-5%2011%2005%20%E5%81%BD%E9%A1%9E%20%E5%81%BD%E5%85%83%E7%B4%A0%20%E5%B1%AC%E6%80%A7%E9%81%B8%E6%93%87%E5%99%A8%20%E8%83%8C%E6%99%AF%E5%9C%96.md)
