# 11/12 鄭宇翔老師 CSS（二）：float、position、商品卡片

> CSS｜進度：半懂｜上課日期：2026-11-12

## 一句話
`float` 讓盒子靠左或靠右排；外層用 `overflow: hidden` 才不會**高度變 0**。`position` 決定盒子以誰為準來移動。最後把這些組合成一張**商品卡片**，角落還貼著緞帶。

上課檔案：`float.html`、`position.html`、`position2.html`、`position3.html`、`card.html`

## float：靠左、靠右
```css
.box {
    width: 100px;
    height: 100px;
    background: gray;
    border: 1px solid black;
}
.left  { float: left; }
.right { float: right; }
```
```html
<div class="box left"></div>
<div class="box left"></div>
<p>一段文字……</p>   <!-- 文字會繞著左邊兩個方塊排 -->
```
float 的東西會「飄起來」，後面的文字會繞著它走，跟 Word 的文繞圖一樣。

### 不想被繞：clear
```html
<p style="clear: both">這段文字不會繞，乖乖排到方塊下面</p>
```

### float 的大問題：外層高度變 0
```html
<div id="content">
    <div class="box left"></div>
    <div class="box left"></div>
</div>
```
裡面的盒子都飄起來了，外層 `#content` 會以為自己是空的，**高度變成 0**，背景色就看不到。

老師的解法：
```css
#content {
    overflow: hidden;    /* 讓外層把飄起來的小孩包住，高度就回來了 */
    background: black;
}
```
| 問題 | 解法 |
|---|---|
| 後面的文字被繞著排 | 後面的元素加 `clear: both` |
| 外層高度變 0 | 外層加 `overflow: hidden` |

## position：以誰為準來移動
### static 和 relative
```css
#static {
    position: static;   /* 預設值，不能移動 */
    left: 100px;        /* 沒有效果！ */
}
#relative {
    position: relative; /* 以自己原本的位置為準 */
    left: 300px;        /* 左邊空出 300px → 往右移 */
    top: 200px;         /* 上面空出 200px → 往下移 */
}
```
`left: 300px` 是「**左邊**推開 300px」，所以盒子是往**右**跑。

### absolute：以爸爸為準
```css
#out {
    width: 500px;
    height: 500px;
    background: black;
    position: relative;  /* 爸爸要有 position，兒子才會以它為準 */
    left: 300px;
}
#in {
    width: 100px;
    height: 100px;
    background: gray;
    position: absolute;  /* 以最近一個有 position 的上層為準 */
    left: 300px;         /* 距離爸爸左邊 300px */
}
```
往上找都沒有設 position 的話，就以整個網頁（body）為準。口訣：**子絕父相**。

### fixed 和 sticky
```css
body { height: 5000px; }   /* 頁面拉很長，才捲得動 */

#fixed {
    position: fixed;    /* 固定在視窗上，怎麼捲都在右下角 */
    right: 10px;
    bottom: 10px;
}
#sticky {
    position: sticky;   /* 先跟著捲，捲到離頂端 10px 時黏住 */
    top: 10px;
}
```

| position | 以誰為準 | 會不會跟著捲 |
|---|---|---|
| `static` | 不能移動（預設） | 會 |
| `relative` | 自己原本的位置 | 會 |
| `absolute` | 最近有 position 的爸爸 | 會 |
| `fixed` | 瀏覽器視窗 | **不會** |
| `sticky` | 捲到指定位置前正常、之後黏住 | 先會、後不會 |

## 綜合練習：雙十一商品卡片
```html
<h1 id="title">雙十一特賣</h1>
<div id="container">
    <div class="card">
        <img class="card-img" src="https://picsum.photos/id/1/200/200">
        <h2>商品商品</h2>
        <p>商品說明……</p>
        <img class="card-ribbon" src="./ribbon.png">   <!-- 角落的緞帶 -->
    </div>
    <!-- 再兩張一樣的卡片 -->
</div>
```
```css
#title {
    text-align: center;
}
#container {
    overflow: hidden;    /* 包住飄起來的卡片 */
    width: 810px;        /* 3 張卡片的寬度：(250 + 10×2) × 3 = 810 */
    margin: auto;        /* 置中 */
}
.card {
    width: 250px;
    float: left;         /* 三張卡片靠左排成一排 */
    margin: 10px;
    border: 1px solid black;
    border-radius: 10px;                 /* 圓角 */
    padding: 10px;
    box-shadow: 5px 5px 5px 1px black;   /* 陰影 */
    position: relative;                  /* 當緞帶的爸爸 */
    box-sizing: border-box;

    .card-img {
        width: 100%;     /* 圖片撐滿卡片 */
    }
    .card-ribbon {
        position: absolute;   /* 以卡片為準 */
        top: -12px;           /* 負數：往上超出卡片一點 */
        left: -11px;          /* 往左超出一點，看起來像貼在角落 */
        width: 100px;
    }
}
```

### 重點拆解
**1. 為什麼寬度是 810px**？每張卡片 250px，左右 margin 各 10px，所以一張佔 270px，三張就是 810px。

**2. box-shadow 五個值**：
```css
box-shadow: 5px 5px 5px 1px black;
/*          右移 下移 模糊 擴大 顏色 */
```

**3. 緞帶怎麼貼上去**：卡片 `relative`、緞帶 `absolute`，再用**負數**的 `top`、`left` 讓緞帶超出卡片邊緣一點點。

**4. CSS 巢狀寫法**：`.card-img` 寫在 `.card { }` 的大括號**裡面**，意思是「`.card` 裡面的 `.card-img`」，等於 `.card .card-img`。這是比較新的 CSS 寫法，新版瀏覽器才支援；考試或舊瀏覽器建議分開寫：
```css
.card .card-img { width: 100%; }
.card .card-ribbon { position: absolute; top: -12px; left: -11px; width: 100px; }
```

相關：[11/18 float 浮動](../../notes/02-CSS/css-9%2011%2018%20float%20%E6%B5%AE%E5%8B%95%E8%88%87%20clear.md)・[11/18 position 定位](../../notes/02-CSS/css-10%2011%2018%20position%20%E5%AE%9A%E4%BD%8D.md)・上一篇：[鄭宇翔老師 CSS（一）](../../notes/02-CSS/css-12%2011%2012%20%E9%84%AD%E5%AE%87%E7%BF%94%E8%80%81%E5%B8%AB%20CSS%20%E4%B8%80%20%E7%9B%92%E6%A8%A1%E5%9E%8B%E7%B8%AE%E5%AF%AB%20overflow%20display.md)・下一篇：[鄭宇翔老師 CSS（三）](../../notes/02-CSS/css-14%2011%2012%20%E9%84%AD%E5%AE%87%E7%BF%94%E8%80%81%E5%B8%AB%20CSS%20%E4%B8%89%20transition%20%E8%BD%89%E5%A0%B4%E8%88%87%20animation%20%E5%8B%95%E7%95%AB.md)

上課檔案來自 11/12 鄭宇翔老師的網頁排版編輯課。
