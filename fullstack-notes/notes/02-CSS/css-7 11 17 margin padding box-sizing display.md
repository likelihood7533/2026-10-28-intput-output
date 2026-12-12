# 11/17 margin、padding、box-sizing、display

> CSS｜進度：半懂｜上課日期：2026-11-17

## 一句話
`margin` 往外推、`padding` 往內擠；加了 padding 盒子會變大，用 `box-sizing: border-box` 解決；元素分成 block、inline、inline-block 三種。

上課檔案：`s20261117/` 的 04_margin、05_padding、06_box_sizing、07_inline_block

## margin：外距，往外推
```css
.box1 {
    width: 300px;
    height: 300px;
    margin-top: 100px;      /* 上面空 100px */
    margin-left: 100px;     /* 左邊空 100px */
    margin-bottom: 100px;
}
```
- 四個方向：`margin-top`、`margin-right`、`margin-bottom`、`margin-left`
- `margin: auto`：左右自動平分，盒子就置中了（要有寬度）

## padding：內距，往內擠
```css
.box {
    width: 300px;
    height: 300px;
    padding-left: 50px;     /* 字離左邊框 50px */
    padding-right: 50px;
}
```
padding 是盒子**裡面的留白**，讓字不要黏著邊框。

## box-sizing：加了 padding 盒子不要變大
```css
.box {
    width: 300px;
    padding: 50px;
}
```
| `box-sizing` | 盒子實際寬度 | 說明 |
|---|---|---|
| `content-box`（預設） | 300 + 50 + 50 = **400px** | width 只算內容，padding 另外加 |
| `border-box` | **300px** | width 包含 padding 和邊框 |

所以老師習慣在最上面寫：
```css
* {
    box-sizing: border-box;
}
```
`*` 是全部元素。期中考的 style.css 第一行也是這個。

## display：三種元素
| 種類 | 會不會換行 | 能不能設寬高 | 常見標籤 |
|---|---|---|---|
| `block` 區塊 | 自己佔一整行 | 可以 | `div`、`h1`～`h6`、`p`、`ul`、`li` |
| `inline` 行內 | 不換行，跟著文字排 | **不行** | `span`、`a` |
| `inline-block` | 不換行 | 可以 | `img`、`input`、`button`、`select`、`textarea` |

```css
.display-block  { display: block; }    /* span 也能變成區塊 */
.display-inline { display: inline; }   /* div 也能變成行內 */
```
**實驗**：給 `<span>` 設 `width: 300px`，沒有效果，因為它是 inline；加上 `display: block` 就有了。

上一堂：[背景定位與雪碧圖](../../notes/02-CSS/css-6%2011%2017%20%E8%83%8C%E6%99%AF%E5%AE%9A%E4%BD%8D%E8%88%87%E9%9B%AA%E7%A2%A7%E5%9C%96.md)・同一天：[導覽列 ul li](../../notes/02-CSS/css-8%2011%2017%20%E7%94%A8%20ul%20li%20%E5%81%9A%E5%B0%8E%E8%A6%BD%E5%88%97.md)
