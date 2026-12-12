# 11/18 float 浮動與 clear

> CSS｜進度：半懂｜上課日期：2026-11-18

## 一句話
`float` 讓元素**飄到左邊或右邊**，文字會繞著它排（像 Word 的文繞圖）；用完要 `clear: both` 讓後面的東西回到正常位置。

上課檔案：`s20261118/` 的 01_float、02_float_box、06_float

## 文繞圖
```html
很多文字……<img src="https://picsum.photos/id/237/300/300">……很多文字
```
```css
img {
    float: left;          /* 圖片飄到左邊，文字繞著它 */
    margin-left: 100px;
}
```
改成 `float: right` 就飄到右邊。

## 用 float 排欄位
```html
<div class="clear-both">
    <div class="box box21 float-left"></div>
    <div class="box box22 float-left"></div>
</div>
<div class="clear-both">
    <div class="box box31 float-left"></div>
    <div class="box box32 float-left"></div>
    <div class="box box33 float-right"></div>
</div>
```
```css
.float-left  { float: left; }
.float-right { float: right; }
.clear-both  { clear: both; }

.box   { height: 25vh; }
.box21 { width: 50%; }
.box31 { width: 33%; }
```
| 屬性 | 意思 |
|---|---|
| `float: left` | 往左飄，後面的東西排在它右邊 |
| `float: right` | 往右飄 |
| `clear: both` | 左右兩邊都不准有飄著的東西，自己乖乖排到下面 |

老師把 float 寫成 `.float-left` 這種**工具 class**，要用就加上去，不用每個盒子重寫。

## 為什麼要 clear？
float 的元素會「飄起來」，不佔原本的位置。後面的盒子會跑上來塞進空位，版面就亂了。外面包一層 `clear: both`，下一組才會從新的一行開始。

> **注意**：float 是比較舊的排版方法，現在多用 flex。丙級考題和舊網站還很常見，看得懂就好。

上一堂：[導覽列 ul li](../../notes/02-CSS/css-8%2011%2017%20%E7%94%A8%20ul%20li%20%E5%81%9A%E5%B0%8E%E8%A6%BD%E5%88%97.md)・同一天：[position 定位](../../notes/02-CSS/css-10%2011%2018%20position%20%E5%AE%9A%E4%BD%8D.md)
