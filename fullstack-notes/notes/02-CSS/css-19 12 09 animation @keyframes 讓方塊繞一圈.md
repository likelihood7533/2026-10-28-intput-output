# 12/09 animation：@keyframes 讓方塊繞一圈

> CSS｜進度：半懂｜上課日期：2026-12-09

## 一句話
`animation` 搭配 `@keyframes` 可以讓東西**自己一直動**，不用滑鼠觸發。`@keyframes` 用百分比寫「動到幾 % 時要在哪裡、長什麼樣子」，瀏覽器會自動補上中間的過程。

上課檔案：`s20261217_08_animation.html`（老師寫的）、`09_animation_ai.html`、`10_animation_ai.html`（老師請 AI 改的），檔名寫 1217，內容是 12/09 的課

## 範例一：方塊繞一個長方形（08，老師寫的）
```css
div {
    width: 100px;
    height: 100px;
    background: lightblue;
    animation: myAnimation;              /* 用哪一組動畫（名字自己取） */
    animation-duration: 4s;              /* 跑一圈花 4 秒 */
    animation-iteration-count: infinite; /* 無限重複 */
}

@keyframes myAnimation {
    0% {                                  /* 開始：左上 */
        background-color: lightblue;
        transform: translate(0px, 0px);
    }
    25% {                                 /* 1 秒時：往右 1000px */
        background-color: lightpink;
        transform: translate(1000px, 0px);
    }
    50% {                                 /* 2 秒時：右下 */
        background-color: lightyellow;
        transform: translate(1000px, 500px);
    }
    75% {                                 /* 3 秒時：左下 */
        background-color: lightyellow;
        transform: translate(0px, 500px);
    }
    100% {                                /* 4 秒時：回到左上 */
        background-color: lightblue;
        transform: translate(0px, 0px);
    }
}
```
方塊會「右 → 下 → 左 → 上」繞一圈，顏色也跟著變，永遠不停。

### 百分比怎麼換成秒數
總長 4 秒，所以：

| 百分比 | 第幾秒 | 位置 |
|---|---|---|
| 0% | 0 秒 | 左上 (0, 0) |
| 25% | 1 秒 | 右上 (1000, 0) |
| 50% | 2 秒 | 右下 (1000, 500) |
| 75% | 3 秒 | 左下 (0, 500) |
| 100% | 4 秒 | 回到左上 |

**公式：秒數 = 總時間 × 百分比**。只要寫「關鍵的那幾格」，中間怎麼移動瀏覽器會自己算，這就是「關鍵影格（keyframe）」的意思。

> **3D 美術的你應該很熟悉**：這跟 Blender、3ds Max 的時間軸打關鍵影格一模一樣，只是時間用百分比表示。

## 範例二：繞著整個螢幕跑（09，AI 改的）
老師請 AI 改成「不管視窗多大，都剛好繞著螢幕邊緣跑」：
```css
body {
    margin: 0;          /* 清掉網頁預設邊距，方塊才能貼到最邊邊 */
    padding: 0;
    overflow: hidden;   /* 不要出現捲軸 */
}

div {
    width: 100px;
    height: 100px;
    background-color: lightblue;
    animation: myAnimation 4s linear infinite;   /* 一行寫完：名稱 時間 速度 次數 */
}

@keyframes myAnimation {
    0%, 100% {                                          /* 起點和終點一樣，合併寫 */
        transform: translate(0, 0);
    }
    25% {
        transform: translate(calc(100vw - 100px), 0);   /* 螢幕寬度扣掉方塊寬 */
    }
    50% {
        transform: translate(calc(100vw - 100px), calc(100vh - 100px));
    }
    75% {
        transform: translate(0, calc(100vh - 100px));
    }
}
```

### AI 改了哪些地方
| 老師的寫法 | AI 的寫法 | 好處 |
|---|---|---|
| 分三行：`animation`、`animation-duration`、`animation-iteration-count` | 一行：`animation: myAnimation 4s linear infinite;` | 比較短 |
| `1000px`、`500px` 寫死 | `calc(100vw - 100px)` | 視窗多大都剛好貼邊 |
| 0% 和 100% 分開寫一樣的內容 | `0%, 100% { }` 合併 | 不用寫兩次 |
| 沒寫速度曲線（預設 `ease`） | `linear` 等速 | 不會在每個角落停頓一下 |

**為什麼要減 100px**？`translate` 移動的是方塊的**左上角**。移到 `100vw` 的話，方塊左上角在螢幕最右邊，整個方塊就跑出畫面了。扣掉方塊自己的寬度 100px，右邊才會剛好貼齊。

| 單位 | 意思 |
|---|---|
| `100vw` | 整個視窗的寬度（viewport width） |
| `100vh` | 整個視窗的高度（viewport height） |

**`ease` 和 `linear` 的差別**：老師的版本沒寫速度曲線，預設是 `ease`（慢 → 快 → 慢），所以方塊到每個角落都會放慢、停頓一下；AI 改成 `linear`，全程等速，看起來比較順。見 [transition 速度曲線](../../notes/02-CSS/css-18%2012%2009%20transition%20%E8%BD%89%E5%A0%B4%E8%88%87%E9%80%9F%E5%BA%A6%E6%9B%B2%E7%B7%9A.md)。

## 範例三：三個全螢幕區塊，各有一個方塊在跑（10，AI 改的）
老師給 AI 的指令寫在檔案最下面：「增加三個 container，width 100%、height 100vh，每個 container 內都可以 box 轉來轉去」。

```html
<div class="container">
    <div class="title">Container 1 (往下滑還有喔)</div>
    <div class="box box1"></div>
</div>
<div class="container">...box2...</div>
<div class="container">...box3...</div>
```
```css
.container {
    width: 100%;
    height: 100vh;              /* 每個區塊都是一整個螢幕高 */
    position: relative;         /* 當方塊的爸爸（定位基準點） */
    overflow: hidden;           /* 方塊跑出去的部分藏起來 */
    border-bottom: 2px dashed #ccc;
}

/* 三個區塊不同背景色 */
.container:nth-child(1) { background-color: #e6f7ff; }
.container:nth-child(2) { background-color: #f6ffed; }
.container:nth-child(3) { background-color: #fff7e6; }

.box {
    width: 100px;
    height: 100px;
    position: absolute;         /* 以自己的 container 為準 */
}

/* 同一組動畫，不同速度 */
.box1 { background-color: #1890ff; animation: moveAround 4s linear infinite; }
.box2 { background-color: #52c41a; animation: moveAround 6s linear infinite; }  /* 慢 */
.box3 { background-color: #fa8c16; animation: moveAround 3s linear infinite; }  /* 快 */

/* 文字放在正中間 */
.title {
    position: absolute;
    top: 50%;
    left: 50%;
    transform: translate(-50%, -50%);
    pointer-events: none;       /* 滑鼠點不到這段字，不會擋住下面的東西 */
}
```
`@keyframes moveAround` 跟範例二一樣。

### 新觀念
| 寫法 | 意思 |
|---|---|
| `:nth-child(1)` | 第 1 個小孩。`.container:nth-child(2)` 就是第 2 個 container |
| 同一組 `@keyframes`、不同秒數 | 動畫只寫一次，三個方塊共用，各自設定快慢 |
| `position: relative` + `absolute` | 子絕父相，方塊在自己的區塊裡跑，不會跑到別的區塊 |
| `pointer-events: none` | 這個元素不接收滑鼠事件 |

### 置中的萬用寫法
```css
position: absolute;
top: 50%;
left: 50%;
transform: translate(-50%, -50%);
```
1. `top: 50%; left: 50%;`：把元素的**左上角**放到正中間，這時候元素其實偏右下
2. `translate(-50%, -50%)`：再往左、往上移**自己**寬高的一半，就剛好置中了

`translate` 的百分比是「**自己**的寬高」，`top`、`left` 的百分比是「**爸爸**的寬高」，所以兩個配在一起才能置中。這招很常用，記起來。

## animation 一行寫法
```css
animation: myAnimation 4s linear infinite;
/*         名稱        時間 速度曲線 次數 */
```
| 分開寫的屬性 | 例子 |
|---|---|
| `animation-name` | `myAnimation` |
| `animation-duration` | `4s` |
| `animation-timing-function` | `linear`、`ease` |
| `animation-delay` | `1s`（等 1 秒才開始） |
| `animation-iteration-count` | `3`、`infinite` |
| `animation-direction` | `alternate`（來回） |

老師的範例三行就等於 AI 的一行，兩種寫法都要看得懂。

## 學到的一件事：怎麼請 AI 改程式
老師示範的流程：
1. **先自己寫出能動的版本**（08），知道每一行在做什麼
2. **告訴 AI 想改成什麼**，例如「繞著整個螢幕」、「三個全螢幕 container，每個裡面都有 box 轉來轉去」
3. **看懂 AI 改了哪裡**，不是複製貼上就好

AI 的程式裡註解寫得很清楚，這也是好習慣：讀 AI 的程式時，先看註解再看程式。

## 自己試試
1. 把範例一改成**順時針轉一圈後，反方向轉回來**（提示：`animation-direction: alternate`）
2. 讓範例二的方塊在 4 個角落各**停 0.5 秒**再走（提示：同一個位置寫在兩個百分比，例如 20% 和 25%）
3. 在範例三加第 4 個 container，方塊 2 秒跑一圈

<details>
<summary>看答案</summary>

1. 在 `div` 加上 `animation-direction: alternate;`
2. 
```css
@keyframes myAnimation {
    0%, 12.5%, 100% { transform: translate(0, 0); }
    25%, 37.5%      { transform: translate(calc(100vw - 100px), 0); }
    50%, 62.5%      { transform: translate(calc(100vw - 100px), calc(100vh - 100px)); }
    75%, 87.5%      { transform: translate(0, calc(100vh - 100px)); }
}
```
4 秒的 12.5% 是 0.5 秒，同一個位置維持 12.5% 就會停 0.5 秒

3. HTML 多一個 container 和 `<div class="box box4">`，CSS 加 `.container:nth-child(4)` 的背景色和 `.box4 { animation: moveAround 2s linear infinite; }`
</details>

相關：[12/09 transform](../../notes/02-CSS/css-17%2012%2009%20transform%20%E7%A7%BB%E5%8B%95%20%E6%97%8B%E8%BD%89%20%E6%94%BE%E5%A4%A7.md)・[12/09 transition 速度曲線](../../notes/02-CSS/css-18%2012%2009%20transition%20%E8%BD%89%E5%A0%B4%E8%88%87%E9%80%9F%E5%BA%A6%E6%9B%B2%E7%B7%9A.md)・[鄭宇翔老師 CSS（三）](../../notes/02-CSS/css-14%2011%2012%20%E9%84%AD%E5%AE%87%E7%BF%94%E8%80%81%E5%B8%AB%20CSS%20%E4%B8%89%20transition%20%E8%BD%89%E5%A0%B4%E8%88%87%20animation%20%E5%8B%95%E7%95%AB.md)

參考：[W3Schools CSS Animations](https://www.w3schools.com/css/css3_animations.asp)
