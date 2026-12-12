# 11/17 用 ul li 做導覽列

> CSS｜進度：半懂｜上課日期：2026-11-17

## 一句話
網站上方的選單，標準做法是用 `<ul>` 清單裝連結，再用 `display: inline-block` 讓它們**橫著排**。

上課檔案：`s20261117/` 的 08_ul_li、09_nav

## 清單
```html
<!-- ul 無序清單：前面是圓點 -->
<ul>
    <li>首頁</li>
    <li>關於我們</li>
</ul>

<!-- ol 有序清單：前面是 1. 2. 3. -->
<ol>
    <li>amy</li>
    <li>bob</li>
</ol>
```
| 標籤 | 意思 |
|---|---|
| `<ul>` | unordered list 無序清單 |
| `<ol>` | ordered list 有序清單 |
| `<li>` | list item 清單裡的一項 |

## 做成導覽列
```html
<nav>
    <ul>
        <li><a href="">首頁</a></li>
        <li><a href="">關於我們</a></li>
        <li><a href="">服務項目</a></li>
        <li><a href="">聯絡我們</a></li>
    </ul>
</nav>
```
```css
nav {
    background-color: black;
    padding: 20px;
}
li {
    display: inline-block;    /* li 本來是 block 會換行，改成橫排 */
    margin-right: 15px;
}
a {
    text-decoration: none;    /* 拿掉連結底線 */
    display: inline-block;    /* a 本來是 inline 不能設 padding 範圍 */
    padding: 8px 16px;        /* 上下 8px、左右 16px，變成按鈕大小 */
    border-radius: 5px;
}
a:hover {
    background-color: lightpink;
}
```
**每一行在做什麼**：
1. `<li>` 預設是 block，一個佔一行 → 改成 `inline-block` 就橫著排
2. `<a>` 預設是 inline → 改成 `inline-block` 才能用 padding 撐出按鈕的大小
3. `:hover` 讓滑鼠移上去時變色

`<nav>` 是有語意的標籤，意思是「這裡是導覽區」，跟 `<div>` 長得一樣，但搜尋引擎看得懂。

> **注意**：學了 flex 之後，也可以在 `ul` 加 `display: flex` 讓 li 橫排，見 [11/25 Flex 排版](../../notes/02-CSS/css-11%2011%2025%20Flex%20%E6%8E%92%E7%89%88%E5%AF%A6%E4%BD%9C.md)。

上一堂：[盒模型與 display](../../notes/02-CSS/css-7%2011%2017%20margin%20padding%20box-sizing%20display.md)・下一堂：[11/18 float 浮動](../../notes/02-CSS/css-9%2011%2018%20float%20%E6%B5%AE%E5%8B%95%E8%88%87%20clear.md)
