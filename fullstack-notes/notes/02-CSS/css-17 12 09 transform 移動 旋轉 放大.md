# 12/09 transform：移動、旋轉、放大

> CSS｜進度：半懂｜上課日期：2026-12-09

## 一句話
`transform` 可以讓盒子**移動、旋轉、放大縮小**，而且不會推擠到旁邊的東西；搭配 `transition`，變化就會慢慢動過去。

上課檔案：`s20261217_05_transform.html`（檔名寫 1217，內容是 12/09 的課）

## 老師的範例（加上註解）
```html
<h2>transform</h2>
<div class="container">
    <div class="item box1"></div>
    <div class="item box2"></div>
    <div class="item box3"></div>
</div>
```
```css
.container {
    display: flex;                   /* 三個方塊橫排 */
    justify-content: space-around;   /* 平均分開 */
    align-items: center;
}

.item {
    width: 300px;
    height: 300px;
    background-color: lightblue;
    transition: all 2s;              /* 所有變化都花 2 秒慢慢變 */
}

.box1:hover {
    /* 往右 150px、往下 500px，順時針轉 15 度，放大 1.3 倍 */
    transform: translate(150px, 500px) rotate(15deg) scale(1.3);
    background-color: lightpink;
}
.box2:hover {
    /* 不左右移、往下 500px，轉 30 度，放大 1.3 倍 */
    transform: translate(0px, 500px) rotate(30deg) scale(1.3);
    background-color: lightyellow;
}
.box3:hover {
    /* 往右 100px、往下 500px，逆時針轉 15 度（負數），放大 1.3 倍 */
    transform: translate(100px, 500px) rotate(-15deg) scale(1.3);
    background-color: lightgreen;
}
```
滑鼠移到方塊上，方塊會一邊移動、一邊旋轉、一邊放大，顏色也跟著變，整個過程花 2 秒。

## transform 的三個基本動作
| 寫法 | 做什麼 | 例子 | 說明 |
|---|---|---|---|
| `translate(x, y)` | 移動 | `translate(150px, 500px)` | 往右 150px、往下 500px |
| `rotate(角度)` | 旋轉 | `rotate(15deg)` | 順時針 15 度，負數是逆時針 |
| `scale(倍數)` | 放大縮小 | `scale(1.3)` | 1 是原本大小，1.3 放大，0.5 縮一半 |

### 正數、負數往哪裡
| | 正數 | 負數 |
|---|---|---|
| `translate` 的 x | 往右 | 往左 |
| `translate` 的 y | **往下** | **往上** |
| `rotate` | 順時針 | 逆時針 |

> **注意**：網頁的 y 軸是**往下為正**，跟數學課相反。老師上課一開始把 box3 寫成 `translate(100px, -500px)`，方塊就往**上**飛；後來改成 `500px` 往下，再用 `rotate(-15deg)` 示範逆時針轉。

`deg` 是「度」（degree），轉一圈是 `360deg`。

## 一次寫好幾個動作
```css
transform: translate(150px, 500px) rotate(15deg) scale(1.3);
```
好幾個動作寫在**同一個 transform 裡，用空格隔開**。

> **注意**：不能分成三行寫：
> ```css
> transform: translate(150px, 500px);
> transform: rotate(15deg);       /* 這行會蓋掉上一行！ */
> ```
> 同一個屬性寫兩次，後面的會蓋掉前面的，最後只剩 rotate。

**順序也會影響結果**：「先移動再旋轉」和「先旋轉再移動」，最後停的位置不一樣。先旋轉的話，方塊的方向轉了，之後的移動是照轉過的方向走。初學先記住照老師的順序寫：**translate → rotate → scale**。

## transform 和 margin、position 移動的差別
| | `transform: translate()` | `margin`、`position: relative` |
|---|---|---|
| 旁邊的東西會不會被推開 | **不會**，原本的位置還佔著 | 會 |
| 動畫順不順 | 很順，瀏覽器有特別處理 | 比較卡 |
| 適合 | 滑鼠效果、動畫 | 排版 |

想做「滑鼠移上去動一下」的效果，用 `transform` 最好。

## transition 要寫在哪裡
```css
.item {
    transition: all 2s;     /* 寫在平常的狀態 ✓ */
}
.box1:hover {
    transform: ...;         /* :hover 只寫要變成什麼樣子 */
}
```
寫在平常的狀態，**滑鼠移進去和移出來都會慢慢變**。如果只寫在 `:hover` 裡，移出來時會一下子跳回原本的樣子。（跟 [鄭宇翔老師 CSS（三）](../../notes/02-CSS/css-14%2011%2012%20%E9%84%AD%E5%AE%87%E7%BF%94%E8%80%81%E5%B8%AB%20CSS%20%E4%B8%89%20transition%20%E8%BD%89%E5%A0%B4%E8%88%87%20animation%20%E5%8B%95%E7%95%AB.md) 講的一樣。）

## 自己玩的時候會發現：方塊一直抖
滑鼠移上去，方塊往下飛 500px，**滑鼠就不在方塊上了** → hover 消失 → 方塊飛回來 → 又碰到滑鼠 → 又飛走……所以會一直來回抖。

這是移動距離太大造成的。實際做網頁時常見的解法：
1. **移動距離小一點**，例如 `translate(0, -10px)`，往上浮一點點，滑鼠還在方塊上
2. **外面包一層，hover 寫在外層**：外層不動，裡面的方塊動
```css
.wrap:hover .item {
    transform: translate(0, -10px) scale(1.05);
}
```
`.wrap:hover .item` 的意思是「滑鼠移到 `.wrap` 上時，它裡面的 `.item`」。

## 常見的實用效果
```css
/* 卡片浮起來 */
.card { transition: all 0.3s; }
.card:hover { transform: translateY(-8px); }

/* 按鈕放大 */
.btn { transition: all 0.3s; }
.btn:hover { transform: scale(1.1); }

/* 圖示轉一圈 */
.icon { transition: all 0.5s; }
.icon:hover { transform: rotate(360deg); }
```
- `translateY(-8px)`：只往上移，不用寫 x
- 還有 `translateX()` 只左右移

期中考 guitar_learning 的按鈕就是用 `transform: scale(1.2)`。

## transform 其他寫法（看到認得就好）
| 寫法 | 效果 |
|---|---|
| `translateX(50px)` / `translateY(50px)` | 只左右 / 只上下移動 |
| `scale(1.5, 1)` | 寬變 1.5 倍、高不變 |
| `skew(20deg)` | 歪斜，像把方塊推斜 |
| `transform-origin: top left;` | 改變旋轉、縮放的中心點（預設是正中間） |

## 自己試試
1. 讓 box2 滑鼠移上去時只轉一整圈，不移動、不放大
2. 讓三個方塊滑鼠移上去時都往上浮 20px、放大 1.1 倍，而且不會抖
3. 把 `transition: all 2s;` 改成 `0.3s`，感覺有什麼不同？

<details>
<summary>看答案</summary>

1. `.box2:hover { transform: rotate(360deg); }`
2. `.item:hover { transform: translateY(-20px) scale(1.1); }`，移動距離小，滑鼠還在方塊上，所以不會抖
3. 0.3 秒很快，比較像一般網站的按鈕效果；2 秒很慢，適合上課看清楚每個變化
</details>

相關：[12/09 transition 速度曲線](../../notes/02-CSS/css-18%2012%2009%20transition%20%E8%BD%89%E5%A0%B4%E8%88%87%E9%80%9F%E5%BA%A6%E6%9B%B2%E7%B7%9A.md)・[12/09 RWD 響應式 @media](../../notes/02-CSS/css-16%2012%2009%20RWD%20%E9%9F%BF%E6%87%89%E5%BC%8F%20%40media%20%E7%9C%8B%E8%9E%A2%E5%B9%95%E5%AF%AC%E5%BA%A6%E6%8F%9B%E6%A8%A3%E5%BC%8F.md)・[鄭宇翔老師 CSS（三）transition 與 animation](../../notes/02-CSS/css-14%2011%2012%20%E9%84%AD%E5%AE%87%E7%BF%94%E8%80%81%E5%B8%AB%20CSS%20%E4%B8%89%20transition%20%E8%BD%89%E5%A0%B4%E8%88%87%20animation%20%E5%8B%95%E7%95%AB.md)・[期中考第 7～10 步](../../notes/08-%E4%B8%99%E7%B4%9A%E6%9C%9F%E4%B8%AD%E8%80%83/exam-4%20%E7%AC%AC%207%EF%BD%9E10%20%E6%AD%A5%20%E5%AD%90%E9%A0%81%E6%A8%A1%E6%9D%BF%20%E6%9B%B8%E7%B1%A4%20%E6%8C%89%E9%88%95%20%E6%AA%A2%E6%9F%A5.md)

參考：[W3Schools CSS 2D Transforms](https://www.w3schools.com/css/css3_2dtransforms.asp)
