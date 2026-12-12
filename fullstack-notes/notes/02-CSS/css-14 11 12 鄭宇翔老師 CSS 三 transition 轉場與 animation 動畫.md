# 11/12 鄭宇翔老師 CSS（三）：transition 轉場與 animation 動畫

> CSS｜進度：半懂｜上課日期：2026-11-12

## 一句話
`transition` 讓樣式**慢慢變過去**（要有觸發，例如滑鼠移上去）；`animation` 搭配 `@keyframes` 可以**自己一直動**，不用觸發。

上課檔案：`transition.html`、`transition2.html`、`transition3.html`、`animation.html`

## transition：滑鼠移上去慢慢變
```css
#link {
    color: black;
    text-decoration: none;
    transition: all 1s;          /* 所有樣式的變化都花 1 秒 */
}
#link:hover {
    color: red;
    background: pink;
    display: inline-block;       /* transform 要對 block 類的元素才有效 */
    transform: scale(1.1);       /* 放大 1.1 倍 */
}
```
| 寫法 | 意思 |
|---|---|
| `transition: all 1s;` | 全部樣式的變化都花 1 秒 |
| `transition: color 5s, background 1s;` | 顏色花 5 秒、背景花 1 秒，分開設定 |
| `transform: scale(1.1)` | 放大 1.1 倍 |

**重點**：`transition` 寫在**平常的狀態**（`#link`），不是寫在 `:hover`。這樣滑鼠移進、移出都會慢慢變。

> **注意**：`<a>` 是 inline 元素，`transform` 對它沒效果，所以老師在 hover 時加上 `display: inline-block`。

## 底線從左邊長出來
```css
#link {
    color: black;
    text-decoration: none;
    position: relative;          /* 當底線的爸爸 */
}
#link::after {                   /* 用偽元素做一條線 */
    content: "";                 /* 偽元素一定要有 content，空的也要寫 */
    width: 0px;                  /* 一開始寬度 0，看不到 */
    height: 2px;
    background: blue;
    position: absolute;
    bottom: 0;                   /* 貼在文字下面 */
    left: 0;                     /* 從左邊開始 */
    transition: width 2s;        /* 寬度變化花 2 秒 */
}
#link:hover::after {
    width: 40px;                 /* 滑鼠移上去，線長到 40px */
}
```
**拆解**：
1. `::after` 在連結後面多做一個「看不見的盒子」
2. 把它設成高 2px 的藍色長條，貼在文字底部，一開始寬度 0
3. 滑鼠移上去時寬度變 40px，搭配 `transition` 就會慢慢長出來

`:hover::after` 的意思是「滑鼠移上去時，它的 `::after`」。

## 底線從中間往兩邊長
```css
#link::before {
    /* 同樣的長條，從中間往左長 */
    right: 50%;                  /* 右邊貼在正中間 */
    /* 其他同上：content、width: 0、height、background、absolute、bottom、transition */
}
#link:hover::before { width: 20px; }

#link::after {
    /* 從中間往右長 */
    left: 50%;                   /* 左邊貼在正中間 */
}
#link:hover::after { width: 20px; }
```
`::before` 往左長 20px、`::after` 往右長 20px，合起來就是從中間往兩邊展開的 40px 底線。

## animation：自己一直動
```css
#box {
    width: 200px;
    height: 200px;
    position: relative;          /* 要用 left 移動，所以要有 position */
    background: black;
    animation: move 3s infinite alternate;
}
@keyframes move {
    0%   { left: 0px; }          /* 開始：在左邊 */
    100% { left: 500px; }        /* 結束：往右 500px */
}
```
黑色方塊會在 0 到 500px 之間來回移動，永遠不停。

### animation 的值
```css
animation: move   3s   infinite  alternate;
/*         名稱  時間  播放次數  方向       */
```
| 項目 | 常用值 | 意思 |
|---|---|---|
| 名稱 | `move` | 對應 `@keyframes move` |
| 時間 | `3s` | 播一次花 3 秒 |
| 時間函數 | `linear` / `ease` | 等速 / 先快後慢（預設 ease） |
| 延遲 | `1s` | 等 1 秒才開始 |
| 播放次數 | `3` / `infinite` | 播 3 次 / 無限次 |
| 方向 | `normal` | 0% → 100% |
| | `reverse` | 100% → 0% |
| | `alternate` | 來回：0% → 100% → 0% |
| 完成模式 | `forwards` | 播完停在最後一格 |
| | `none` | 播完變回原本的樣子 |

### 顏色一直變
```css
#box2 {
    background: pink;
    animation: color 10s infinite;
}
@keyframes color {
    0%   { filter: hue-rotate(0deg); }     /* 原本的顏色 */
    100% { filter: hue-rotate(360deg); }   /* 色相轉一整圈 */
}
```
`hue-rotate` 把顏色在色環上轉動，轉 360 度剛好回到原色，所以會一直循環變色。

## transition 和 animation 比較
| | transition | animation |
|---|---|---|
| 要不要觸發 | 要（`:hover` 等） | 不用，自己會動 |
| 能不能重複 | 每次觸發動一次 | 可以 `infinite` |
| 中間過程 | 只有開始和結束 | `@keyframes` 可以設很多格（0%、50%、100%） |
| 適合 | 按鈕、連結的滑鼠效果 | 載入動畫、輪播、裝飾 |

期中考 guitar_learning 的按鈕放大效果，就是用 `transition` + `transform: scale()`。

相關：[11/05 偽類、偽元素](../../notes/02-CSS/css-5%2011%2005%20%E5%81%BD%E9%A1%9E%20%E5%81%BD%E5%85%83%E7%B4%A0%20%E5%B1%AC%E6%80%A7%E9%81%B8%E6%93%87%E5%99%A8%20%E8%83%8C%E6%99%AF%E5%9C%96.md)・[期中考第 7～10 步](../../notes/08-%E4%B8%99%E7%B4%9A%E6%9C%9F%E4%B8%AD%E8%80%83/exam-4%20%E7%AC%AC%207%EF%BD%9E10%20%E6%AD%A5%20%E5%AD%90%E9%A0%81%E6%A8%A1%E6%9D%BF%20%E6%9B%B8%E7%B1%A4%20%E6%8C%89%E9%88%95%20%E6%AA%A2%E6%9F%A5.md)・上一篇：[鄭宇翔老師 CSS（二）](../../notes/02-CSS/css-13%2011%2012%20%E9%84%AD%E5%AE%87%E7%BF%94%E8%80%81%E5%B8%AB%20CSS%20%E4%BA%8C%20float%20position%20%E5%95%86%E5%93%81%E5%8D%A1%E7%89%87.md)

上課檔案來自 11/12 鄭宇翔老師的網頁排版編輯課。
