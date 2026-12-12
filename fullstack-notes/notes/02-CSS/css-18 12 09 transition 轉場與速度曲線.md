# 12/09 transition：轉場與速度曲線

> CSS｜進度：半懂｜上課日期：2026-12-09

## 一句話
`transition` 讓樣式**慢慢變過去**，不是一下子跳到結果；`transition-timing-function` 決定變化的**速度節奏**：一路等速、先快後慢，還是先慢後快。

上課檔案：`s20261217_05_transition.html`、`s20261217_06_transition.html`（檔名寫 1217，內容是 12/09 的課）

## 範例一：寬度慢慢變長（05_transition）
```css
.box {
    width: 300px;
    height: 300px;
    background-color: lightblue;
    transition: all 3s;      /* 所有樣式的變化都花 3 秒 */
}

.box:hover {
    width: 1200px;           /* 滑鼠移上去，寬度變 1200px */
}
```
- 沒有 `transition`：滑鼠一碰，寬度**瞬間**跳到 1200px
- 有 `transition: all 3s`：寬度花 **3 秒**慢慢拉長；滑鼠移開時也花 3 秒慢慢縮回去

## transition 怎麼寫
```css
transition: all 3s;
/*          要變的屬性  花多久 */
```
| 寫法 | 意思 |
|---|---|
| `transition: all 3s;` | 所有屬性的變化都花 3 秒 |
| `transition: width 2s;` | **只有寬度**會慢慢變，其他屬性還是瞬間變 |
| `transition: width 2s, background 1s;` | 寬度花 2 秒、背景花 1 秒，用逗號分開 |
| `transition: all 0.3s;` | 0.3 秒，一般網站按鈕常用的速度 |

完整寫法有四個值，常用的是前三個：
```css
transition: width  2s    ease-in   0.5s;
/*          屬性   時間  速度曲線  延遲多久才開始 */
```

## 範例二：五種速度曲線（06_transition）
```css
div {
    width: 100px;
    height: 100px;
    background: red;
    transition: width 2s;                  /* 寬度花 2 秒變化 */
}

#div1 { transition-timing-function: linear; }
#div2 { transition-timing-function: ease; }
#div3 { transition-timing-function: ease-in; }
#div4 { transition-timing-function: ease-out; }
#div5 { transition-timing-function: ease-in-out; }

div:hover {
    width: 300px;                          /* 滑鼠移上去，寬度 100 → 300 */
}
```
五個紅色方塊都是 2 秒從 100px 長到 300px，**總時間一樣，但過程的快慢不一樣**。

## 五種速度曲線
| 值 | 速度節奏 | 像什麼 | 什麼時候用 |
|---|---|---|---|
| `linear` | 從頭到尾**等速** | 電扶梯 | 旋轉的載入圖示、跑馬燈 |
| `ease`（預設） | 慢 → **快** → 慢 | 一般開車 | 不知道選什麼就用它 |
| `ease-in` | **慢慢加速**，最後最快 | 車子起步 | 東西離開畫面 |
| `ease-out` | 一開始快，**慢慢停下來** | 煞車 | 東西進入畫面、選單展開 |
| `ease-in-out` | 慢 → 快 → 慢（比 ease 更對稱） | 盪鞦韆 | 來回移動的動畫 |

**記法**：`in` 是「進場慢」（開頭慢），`out` 是「出場慢」（結尾慢）。

| | 開頭 | 結尾 |
|---|---|---|
| `ease-in` | 慢 | 快 |
| `ease-out` | 快 | 慢 |
| `ease-in-out` | 慢 | 慢 |

沒寫 `transition-timing-function` 的話，預設是 `ease`。

## 要注意的地方
### 1. transition 寫在平常的狀態
```css
.box { transition: all 3s; }     /* ✓ 寫在這裡，移進移出都會慢慢變 */
.box:hover { width: 1200px; }
```
只寫在 `:hover` 裡的話，移進去會慢慢變，**移出來會瞬間跳回去**。

### 2. 不是每個屬性都能慢慢變
| 可以 | 不行 |
|---|---|
| 寬高、顏色、透明度（`opacity`）、`transform`、`margin`、`padding` | `display`（只有顯示和不顯示，沒有中間值） |

想做「慢慢出現」，用 `opacity: 0` → `opacity: 1`，不要用 `display: none`。

### 3. 只寫 width 時，其他屬性不會慢慢變
06_transition 寫的是 `transition: width 2s`，如果 hover 時也改背景色，顏色會**瞬間**變，只有寬度慢慢變。想全部都慢慢變，就寫 `all`。

## transition、transform、animation 怎麼分
| | 做什麼 | 自己會動嗎 |
|---|---|---|
| `transform` | 變成什麼樣子（移動、旋轉、放大） | 不會，只是一個狀態 |
| `transition` | 變化**花多久**、**什麼節奏** | 不會，要 `:hover` 這種觸發 |
| `animation` | 照 `@keyframes` 自己動 | 會，可以一直重複 |

最常見的組合：**`transition` + `:hover` + `transform`**，例如按鈕滑鼠移上去慢慢放大。

## 怎麼看速度曲線
按 F12 → 點元素 → Styles 裡 `transition` 旁邊有一個小曲線圖示，點下去會出現**曲線編輯器**，可以拖拉看不同曲線的差別，還能預覽動畫。

## 自己試試
1. 把 06_transition 的 `transition: width 2s;` 改成 `5s`，五種曲線的差別會更明顯
2. 讓 05_transition 的方塊滑鼠移上去時，寬度變長、顏色變粉紅，**而且顏色要 1 秒、寬度要 3 秒**
3. 做一個按鈕，滑鼠移上去 0.3 秒內放大 1.1 倍，用 `ease-out`

<details>
<summary>看答案</summary>

2. 
```css
.box {
    width: 300px; height: 300px; background-color: lightblue;
    transition: width 3s, background-color 1s;
}
.box:hover { width: 1200px; background-color: lightpink; }
```
3. 
```css
.btn { transition: transform 0.3s ease-out; }
.btn:hover { transform: scale(1.1); }
```
</details>

相關：[12/09 transform：移動、旋轉、放大](../../notes/02-CSS/css-17%2012%2009%20transform%20%E7%A7%BB%E5%8B%95%20%E6%97%8B%E8%BD%89%20%E6%94%BE%E5%A4%A7.md)・[鄭宇翔老師 CSS（三）transition 與 animation](../../notes/02-CSS/css-14%2011%2012%20%E9%84%AD%E5%AE%87%E7%BF%94%E8%80%81%E5%B8%AB%20CSS%20%E4%B8%89%20transition%20%E8%BD%89%E5%A0%B4%E8%88%87%20animation%20%E5%8B%95%E7%95%AB.md)

參考：[W3Schools CSS Transitions](https://www.w3schools.com/css/css3_transitions.asp)
