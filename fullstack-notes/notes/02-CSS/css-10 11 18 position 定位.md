# 11/18 position 定位

> CSS｜進度：半懂｜上課日期：2026-11-18

## 一句話
`position` 讓元素用 `top`、`right`、`bottom`、`left` 指定位置。四種要記：relative、absolute、fixed、sticky。

上課檔案：`s20261118/` 的 03_position、04_fixed、05_absolute、07_sticky

## 四種 position
| 值 | 以誰為準 | 會不會跟著捲動 | 常見用途 |
|---|---|---|---|
| `relative` 相對 | 自己原本的位置 | 會 | 微調位置；當 absolute 的「爸爸」 |
| `absolute` 絕對 | 最近一個有 position 的爸爸 | 會 | 盒子角落的標籤、關閉按鈕 |
| `fixed` 固定 | 瀏覽器畫面 | **不會**，永遠在同一個地方 | 右下角客服按鈕、回到頂端 |
| `sticky` 黏著 | 捲到指定位置時 | 先跟著捲，到了就黏住 | 黏在上方的導覽列 |

## relative：從自己原本的位置移動
```css
.box {
    position: relative;
    left: 100px;   /* 往右移 100px（從左邊推過來） */
    top: 50px;     /* 往下移 50px（從上面推下來） */
}
```
`left: 100px` 的意思是「左邊空出 100px」，所以是**往右**移。

## absolute：貼在爸爸的角落
```html
<div class="box">
    <div class="box-in-right-top"></div>
    <div class="box-in-right-bottom"></div>
</div>
```
```css
.box {
    width: 300px;
    height: 300px;
    position: relative;      /* 爸爸要有 position */
}
.box-in-right-top {
    width: 50px;
    height: 50px;
    position: absolute;
    top: 0px;
    right: 0px;              /* 貼在爸爸的右上角 */
}
.box-in-right-bottom {
    position: absolute;
    bottom: 0px;
    right: 0px;              /* 貼在爸爸的右下角 */
}
```
**口訣：子絕父相**。兒子 `absolute`，爸爸要 `relative`。爸爸沒設的話，兒子會跑去以整個網頁為準。

## fixed：固定在畫面上
```css
.box {
    position: fixed;
    right: 0px;
    bottom: 0px;    /* 永遠在畫面右下角，怎麼捲都在 */
}
```

## sticky：捲到就黏住
```css
.box {
    position: sticky;
    top: 0px;       /* 捲到碰到畫面頂端時，黏在那裡 */
}
```
老師的範例放了很長的假文字，往下捲就能看到盒子黏在上面。

上一堂：[float 浮動](../../notes/02-CSS/css-9%2011%2018%20float%20%E6%B5%AE%E5%8B%95%E8%88%87%20clear.md)・下一堂：[11/25 Flex 排版](../../notes/02-CSS/css-11%2011%2025%20Flex%20%E6%8E%92%E7%89%88%E5%AF%A6%E4%BD%9C.md)
