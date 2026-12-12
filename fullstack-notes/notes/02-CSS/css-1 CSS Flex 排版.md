# CSS Flex 排版

> CSS｜進度：不懂｜整理日期：2026-12-08

## 一句話
在**外層盒子**加 `display: flex`，裡面的東西就會排成一排。

```html
<div class="row">
    <div>A</div>
    <div>B</div>
    <div>C</div>
</div>
```
```css
.row {
    display: flex;
    justify-content: space-between; /* 水平方向怎麼分配 */
    align-items: center;            /* 垂直方向怎麼對齊 */
    gap: 16px;                      /* 每個之間的距離 */
}
```

| 屬性 | 常用值 | 效果 |
|---|---|---|
| `flex-direction` | `row` / `column` | 橫排 / 直排 |
| `justify-content` | `flex-start` / `center` / `space-between` | 靠左 / 置中 / 平均分開 |
| `align-items` | `flex-start` / `center` / `stretch` | 靠上 / 垂直置中 / 拉滿 |
| `flex-wrap` | `wrap` | 太多時換行 |
| `gap` | `16px` | 間距 |

## 記法
- **設定寫在外層**（爸爸），影響的是裡面（小孩）
- 想讓一個小孩撐滿剩下的空間：在那個小孩加 `flex: 1`

## 練習網站
- [Flexbox Froggy](https://flexboxfroggy.com/#zh-tw)：用遊戲學 flex

相關：[CSS 選擇器與盒模型](../../notes/02-CSS/css-2%20CSS%20%E9%81%B8%E6%93%87%E5%99%A8%E8%88%87%E7%9B%92%E6%A8%A1%E5%9E%8B.md)
