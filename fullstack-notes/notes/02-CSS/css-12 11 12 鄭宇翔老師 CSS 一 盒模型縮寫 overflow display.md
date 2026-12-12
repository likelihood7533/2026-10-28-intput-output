# 11/12 鄭宇翔老師 CSS（一）：盒模型縮寫、overflow、display

> CSS｜進度：半懂｜上課日期：2026-11-12

## 一句話
11/12 鄭宇翔老師的 CSS 課從**盒子**開始：`border`、`padding`、`margin` 都能用**一行寫完四個方向**；`overflow` 決定內容超出時怎麼辦；`display` 決定元素怎麼排。

上課檔案：`box.html`、`display.html`

## 盒子的四層（由內到外）
```
┌──────── margin 外距（盒子和別人的距離）────────┐
│ ┌────── border 邊框 ──────┐                    │
│ │ ┌──── padding 內距 ───┐ │                    │
│ │ │      內容 content   │ │                    │
│ │ └─────────────────────┘ │                    │
│ └─────────────────────────┘                    │
└────────────────────────────────────────────────┘
```

## 老師的範例（加上註解）
```css
div {
    width: 300px;
    height: 300px;

    /* border: 粗細 樣式 顏色 */
    border: 2px solid black;

    /* padding 寫 4 個值：上 右 下 左（順時針） */
    padding: 10px 20px 30px 40px;

    /* 寬高包含 border 和 padding，盒子不會被撐大 */
    box-sizing: border-box;

    /* margin 寫 2 個值：上下 10px，左右 auto（水平置中） */
    margin: 10px auto;

    /* 內容超出盒子時，出現捲軸 */
    overflow: scroll;
}
```

## padding、margin 的縮寫：最重要的表
| 寫幾個值 | 意思 | 例子 |
|---|---|---|
| 1 個 | 上下左右都一樣 | `padding: 10px;` |
| 2 個 | 上下、左右 | `margin: 10px auto;` |
| 3 個 | 上、左右、下 | `padding: 10px 20px 30px;` |
| 4 個 | 上、右、下、左 | `padding: 10px 20px 30px 40px;` |

**記法：4 個值從上面開始，順時針繞一圈**（上 → 右 → 下 → 左），像時鐘從 12 點走到 9 點。

`margin: 10px auto;` 是最常見的寫法：上下空 10px，左右自動平分，盒子就水平置中了。

## border 的三個值
```css
border: 2px solid black;
/*      粗細 樣式  顏色  */
```
| 樣式 | 長相 |
|---|---|
| `solid` | 實線 |
| `dashed` | 虛線（一段一段） |
| `dotted` | 點點線 |
| `none` | 沒有框 |

## box-sizing
| 值 | 寬度怎麼算 | 例子：width 300、padding 左右各 20、border 各 2 |
|---|---|---|
| `content-box`（預設） | width 只算內容 | 實際寬 300 + 40 + 4 = **344px** |
| `border-box` | width 包含 padding 和 border | 實際寬就是 **300px** |

用 `border-box` 比較好算，所以大家習慣在最上面寫 `* { box-sizing: border-box; }`。

## overflow：內容太多放不下怎麼辦
第一個 div 放了一大段文字，300×300 的盒子裝不下：

| 值 | 效果 |
|---|---|
| `visible`（預設） | 照樣顯示，文字會跑出盒子外面 |
| `hidden` | 超出的部分藏起來 |
| `scroll` | 一定出現捲軸 |
| `auto` | 需要的時候才出現捲軸 |

## display：元素怎麼排
```html
<div>123456</div>
<div>123456</div>
<span>123456</span>
<span>123456</span>
```
| | `div`（block） | `span`（inline） |
|---|---|---|
| 能不能設寬高 | 可以 | 不行，大小由內容撐開 |
| 怎麼排 | 自己佔一整行 | 跟別人排在同一行 |

老師示範把它們改掉：
```css
div {
    width: 100px;
    height: 100px;
    background: gray;
    display: inline-block;   /* 外面像 inline（排在一起），裡面像 block（能設寬高） */
}
span {
    display: none;           /* 整個不顯示，也不佔位置 */
}
```

> **注意**：老師提醒 `inline-block` 的盒子之間會出現一點**莫名其妙的空隙**。那是 HTML 裡換行造成的空白，被當成一個空格。之後學 flex 就不會有這個問題。

相關：[11/17 margin、padding、display](../../notes/02-CSS/css-7%2011%2017%20margin%20padding%20box-sizing%20display.md)（另一位老師的版本，可以對照看）・下一篇：[鄭宇翔老師 CSS（二）](../../notes/02-CSS/css-13%2011%2012%20%E9%84%AD%E5%AE%87%E7%BF%94%E8%80%81%E5%B8%AB%20CSS%20%E4%BA%8C%20float%20position%20%E5%95%86%E5%93%81%E5%8D%A1%E7%89%87.md)

上課檔案來自 11/12 鄭宇翔老師的網頁排版編輯課。
