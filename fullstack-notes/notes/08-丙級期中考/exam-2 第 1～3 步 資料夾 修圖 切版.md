# 第 1～3 步：資料夾、修圖、切版

> 丙級期中考｜進度：不懂｜上課日期：2026-12-02

## 一句話
先把資料夾和圖片準備好，再用**空盒子加背景色**把版面切對，這是整題最重要的一步。

## 第 1 步：建資料夾、放素材（5 分鐘）
```
web01/
 ├ css/style.css
 ├ images/        ← 圖片全部丟這裡
 ├ index.html
 ├ main.html
 ├ guitar_history.html
 ├ guitar_event.html
 └ guitar_learning.html
```
6 個檔案先全部建好，空的也沒關係。在 VS Code 打 `!` 再按 `Tab`，會自動長出 HTML 骨架。

## 第 2 步：影像合成（15 分鐘）
先做這步，後面才有圖可以放。
- logo1 ＋ logo2 ＋ logo3 → 合成 `logo.png`，大小 994×60
- 0102 人物 ＋ 0103 背景 → 合成 `0104.jpg`

> **注意**：卡在修圖就先拿任意一張圖改名頂替，最後有時間再回來做。不要讓修圖卡住寫程式。

## 第 3 步：切版，只放空盒子（25 分鐘）⭐
### index.html 先只寫空的 div
```html
<div class="header"></div>
<div class="container">
  <div class="container-left">
    <div class="left-top"></div>
    <div class="left-bottom"></div>
  </div>
  <div class="container-right">
    <div class="right-top"></div>
    <div class="right-bottom"></div>
  </div>
</div>
<div class="footer"></div>
```
記得在 `<head>` 連上 CSS：
```html
<link rel="stylesheet" href="./css/style.css">
```

### style.css：每個盒子給寬、高、背景色
這是老師 12/02 版的寫法（整個版面寬 1024px、高 768px）：
```css
* {
    box-sizing: border-box;
    overflow: hidden;        /* 超出格子的部分都隱藏 */
}
.header {
    width: 1024px;
    height: 65px;
    margin: auto;            /* 置中 */
    background-color: lightblue;
}
.container {
    width: 1024px;
    height: calc(768px - 65px - 20px);   /* 扣掉 header 和 footer */
    margin: auto;
    display: flex;                       /* 左右並排 */
}
.container > .container-left {
    width: 215px;
    background-color: lightcoral;
}
.container-left > .left-top {
    height: calc(100% - 25px);
    background-color: lightskyblue;
}
.container-left > .left-bottom {
    height: 25px;
    background-color: darkblue;
}
.container > .container-right {
    width: calc(100% - 215px);   /* 小心！不是 770px */
    background-color: darkred;
}
.container-right > .right-top {
    height: 29px;
    background-color: lightpink;
}
.container-right > .right-bottom {
    height: calc(100% - 29px);
}
.footer {
    width: 1024px;
    height: 20px;
    margin: auto;
    background-color: lightyellow;
}
```

**過關條件**：存檔、重新整理瀏覽器，看到 7 個色塊排在對的位置。確認後把背景色註解掉，換成框線（見下面）。

### 色塊對了 → 換成框線
把每個 `background-color` 註解掉，在**有框線的盒子**加上 `border`，再用 `border-width` 把**會跟旁邊重疊的那一邊**設成 0。

`border-width` 的四個數字是**上 右 下 左**（順時針，跟 padding、margin 一樣）：

```css
.header {
    border: 1px solid black;          /* 四邊都畫 */
}
.container-left > .left-top {
    border: 1px solid black;
    border-width: 0 0 1px 1px;        /* 上 0、右 0、下 1、左 1 */
}
.container-left > .left-bottom {
    border: 1px solid black;
    border-width: 0 0 1px 1px;        /* 上 0、右 0、下 1、左 1 */
}
.container-right > .right-top {
    border: 1px solid black;
    border-width: 0 1px 1px 1px;      /* 只有上面 0 */
}
.container-right > .right-bottom {
    border: 1px solid black;
    border-width: 0 1px 1px 1px;      /* 只有上面 0 */
}
.footer {
    border: 1px solid black;
    border-width: 0 1px 1px 1px;      /* 只有上面 0 */
}
```

**一定要先寫 `border`，再寫 `border-width`**：`border` 會把粗細重設成四邊 1px，寫在後面會把 `border-width` 蓋掉（分數一樣，後面的贏）。

**只有兩種組合要記**：

| 盒子 | 寫法 | 白話 |
|---|---|---|
| header | 只寫 `border` | 四邊都畫 |
| left-top、left-bottom | `border-width: 0 0 1px 1px;` | 拿掉上、右 |
| right-top、right-bottom、footer | `border-width: 0 1px 1px 1px;` | 只拿掉上 |

**為什麼拿掉這幾邊**：兩個盒子貼在一起，相鄰的那條線**只留一個人畫**，不然會變雙線。

| 盒子 | 拿掉 | 原因 |
|---|---|---|
| left-top | 上、右 | 上面有 header 的下框線；右邊有 right 那排的左框線 |
| left-bottom | 上、右 | 上面有 left-top；右邊有 right-bottom |
| right-top | 上 | 上面有 header |
| right-bottom | 上 | 上面有 right-top |
| footer | 上 | 上面有 left-bottom、right-bottom |

#### 對照：老師原本的寫法
老師是一邊寫一行，效果完全一樣：

```css
.container-left > .left-top {
    border: 1px solid black;
    border-top: 0px;
    border-right: 0px;
}
.container-right > .right-top {
    border: 1px solid black;
    border-top: 0px;
}
```

| 老師的寫法 | 等於 |
|---|---|
| `border-top: 0px;` + `border-right: 0px;` | `border-width: 0 0 1px 1px;` |
| `border-top: 0px;` | `border-width: 0 1px 1px 1px;` |

#### 其他一次管兩邊的寫法
| 寫法 | 拿掉 |
|---|---|
| `border-width: 1px 0;` | 左右（上下留著） |
| `border-width: 0 1px;` | 上下（左右留著） |
| `border-inline: 0;` | 左 + 右 |
| `border-block: 0;` | 上 + 下 |

拼字要注意是 **border**，`0` 可以不寫 px。

`.container`、`.container-left`、`.container-right` 這三個大盒子**不畫框線**，只負責排版（老師把它們的 border 註解掉了）。

| 寫法 | 意思 |
|---|---|
| `display: flex` | 裡面的盒子排成一排 |
| `calc(100% - 25px)` | 讓電腦算：全部高度減 25px |
| `.container > .container-left` | container 的兒子 container-left |
| `overflow: hidden` | 內容超出盒子的部分藏起來，版面不會被撐破 |
| `/* ... */` | CSS 註解，暫時關掉一行 |

> **注意**：老師提醒 `calc()` 的寫法：**數字跟 px 不能有空格**（`65px` 不能寫 `65 px`），**減號前後一定要有空格**（`768px - 65px`，不能寫 `768px-65px`）。

上一篇：[期中考總覽](../../notes/08-%E4%B8%99%E7%B4%9A%E6%9C%9F%E4%B8%AD%E8%80%83/exam-1%20%E6%9C%9F%E4%B8%AD%E8%80%83%E7%B8%BD%E8%A6%BD%20%E5%81%9A%E9%A1%8C%E9%A0%86%E5%BA%8F.md)・下一篇：[第 4～6 步：首頁內容](../../notes/08-%E4%B8%99%E7%B4%9A%E6%9C%9F%E4%B8%AD%E8%80%83/exam-3%20%E7%AC%AC%204%EF%BD%9E6%20%E6%AD%A5%20%E9%A6%96%E9%A0%81%E5%85%A7%E5%AE%B9%20%E9%81%B8%E5%96%AE%20%E6%A0%A1%E9%95%B7%E7%9A%84%E8%A9%B1.md)
