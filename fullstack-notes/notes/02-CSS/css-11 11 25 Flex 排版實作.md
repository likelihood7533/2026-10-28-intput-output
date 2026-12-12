# 11/25 Flex 排版實作

> CSS｜進度：半懂｜上課日期：2026-11-25

## 一句話
flex 三步驟：**宣告 `display: flex` → 主軸分散 `justify-content` → 次軸置中 `align-items`**。設定寫在外層，影響裡面的小孩。

上課檔案：`s20261125/` 的 01_flex 到 05_flex1234

## 三步驟
```html
<div class="container">
    <div class="item"></div>
    <div class="item"></div>
    <div class="item"></div>
</div>
```
```css
.container {
    width: 80%;
    height: 50vh;
    margin: auto;

    display: flex;                   /* 1. 宣告 flex */
    justify-content: space-around;   /* 2. 主軸：平均分散 */
    align-items: center;             /* 3. 次軸：置中 */
}
.item {
    width: 300px;
    height: 300px;
    background-color: #ccc;
}
```
三個灰色方塊會橫排、平均分開、上下置中。以前要用 float 或 inline-block 加 margin 慢慢調，flex 三行就好。

## 主軸和次軸
| | 預設（橫排） | `flex-direction: column`（直排） |
|---|---|---|
| 主軸（`justify-content` 管） | 左右 | 上下 |
| 次軸（`align-items` 管） | 上下 | 左右 |

```css
.container {
    display: flex;
    flex-direction: column;          /* 改成直排 */
    justify-content: space-around;   /* 現在管上下 */
    align-items: center;             /* 現在管左右 */
}
```
期中考的選單就是直排：`.menu-container { flex-direction: column; align-items: center; }`

## justify-content 常用值
| 值 | 效果 |
|---|---|
| `flex-start` | 全部靠左（預設） |
| `center` | 全部擠在中間 |
| `space-between` | 頭尾貼邊，中間平均分開 |
| `space-around` | 每個左右都留一樣的空間，所以頭尾的空隙是中間的一半 |

## flex-wrap：放不下就掉到下一行
```css
.container {
    display: flex;
    justify-content: space-around;
    flex-wrap: wrap;    /* 4. 放不下就換行 */
}
.item {
    width: 300px;
    height: 300px;
    margin: 30px;
}
```
6 個方塊一行放不下，多的自動掉到下一行。沒有 `wrap` 的話，方塊會被擠扁。

## 1、2、3、4 欄排版（跟表格版比較）
```html
<div class="container"><div class="item11"></div></div>
<div class="container"><div class="item21"></div><div class="item22"></div></div>
<div class="container">...3 個...</div>
<div class="container">...4 個...</div>
```
```css
.container {
    display: flex;
    justify-content: space-between;
    align-items: center;
}
.item11 { width: 100%; }
.item21, .item22 { width: 40%; }
.item31, .item32, .item33 { width: 26.6%; }
.item41, .item42, .item43, .item44 { width: 20%; }
```
寬度加起來不到 100%，剩下的空間 `space-between` 會平均分到中間當間距。跟 [用表格排版](../../notes/02-CSS/css-3%2010%2029%2011%2004%20%E7%94%A8%E8%A1%A8%E6%A0%BC%E6%8E%92%E7%89%88.md) 做的是同一件事，但不用 table、tr、td。

## 練習網站
[Flexbox Froggy](https://flexboxfroggy.com/#zh-tw)：用 flex 把青蛙移到荷葉上，有中文。

相關：[CSS Flex 排版](../../notes/02-CSS/css-1%20CSS%20Flex%20%E6%8E%92%E7%89%88.md)・上一堂：[position 定位](../../notes/02-CSS/css-10%2011%2018%20position%20%E5%AE%9A%E4%BD%8D.md)・接下來：[期中考練習](../../notes/08-%E4%B8%99%E7%B4%9A%E6%9C%9F%E4%B8%AD%E8%80%83/exam-1%20%E6%9C%9F%E4%B8%AD%E8%80%83%E7%B8%BD%E8%A6%BD%20%E5%81%9A%E9%A1%8C%E9%A0%86%E5%BA%8F.md)
