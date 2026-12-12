# 12/09 CSS 權重怎麼算（Specificity、!important）

> CSS｜進度：半懂｜上課日期：2026-12-09

## 一句話
很多條 CSS 同時設定同一個元素時，**分數高的贏**。分數用三個數字算：**id - class - 標籤**，從左邊開始比，左邊大的就贏。

這是 [11/04 CSS 寫法與權重](../../notes/02-CSS/css-4%2011%2004%20CSS%20%E4%B8%89%E7%A8%AE%E5%AF%AB%E6%B3%95%20%E9%81%B8%E6%93%87%E5%99%A8%20%E6%AC%8A%E9%87%8D.md) 的進階版：那時候只學「id > class > 標籤」，今天學怎麼**算分數**。

## 權重表（老師上課的表，翻成中文）
| 選擇器 | 例子 | 說明 | 分數 |
|---|---|---|---|
| 行內樣式 | `<h1 style="color: pink;">` | 最高，蓋過所有選擇器 | 最大 |
| id 選擇器 | `#navbar` | 第二高 | **1**-0-0 |
| class、屬性選擇器、偽類 | `.test`、`[type="text"]`、`:hover` | 第三高 | 0-**1**-0 |
| 標籤、偽元素 | `h1`、`::before`、`::after` | 低 | 0-0-**1** |
| 全部選擇器、`:where()` | `*`、`:where()` | 沒有分數 | 0-0-0 |

**記法**：三格分數就像「**百位 - 十位 - 個位**」。id 是百位、class 是十位、標籤是個位。

| 格子 | 放什麼 | 冒號數量提示 |
|---|---|---|
| 第一格（id） | `#名字` | |
| 第二格（class 類） | `.名字`、`[屬性]`、`:hover` 這種**一個冒號** | 一個冒號 = 偽類 = class 等級 |
| 第三格（標籤類） | `div`、`p`、`::before` 這種**兩個冒號** | 兩個冒號 = 偽元素 = 標籤等級 |

## 怎麼算分數
**數一數選擇器裡有幾個 id、幾個 class 類、幾個標籤類**，填進三格：

| 選擇器 | id | class 類 | 標籤類 | 分數 |
|---|---|---|---|---|
| `p` | 0 | 0 | 1 | 0-0-1 |
| `.box` | 0 | 1 | 0 | 0-1-0 |
| `div.box` | 0 | 1 | 1 | 0-1-1 |
| `.menu a` | 0 | 1 | 1 | 0-1-1 |
| `.menu a:hover` | 0 | 2 | 1 | 0-2-1（`:hover` 算 class 類） |
| `#nav` | 1 | 0 | 0 | 1-0-0 |
| `#nav .menu li` | 1 | 1 | 1 | 1-1-1 |
| `input[type="text"]` | 0 | 1 | 1 | 0-1-1（`[type]` 算 class 類） |
| `p::before` | 0 | 0 | 2 | 0-0-2（`::before` 算標籤類） |
| `*` | 0 | 0 | 0 | 0-0-0 |

## 怎麼比大小
**從左邊開始比，左邊大的直接贏，後面不用看**。

| 比賽 | 分數 | 誰贏 | 為什麼 |
|---|---|---|---|
| `#nav` vs `.a .b .c .d` | 1-0-0 vs 0-4-0 | `#nav` | 第一格 1 > 0，class 再多都沒用 |
| `.box p` vs `p` | 0-1-1 vs 0-0-1 | `.box p` | 第二格 1 > 0 |
| `div p` vs `p` | 0-0-2 vs 0-0-1 | `div p` | 第三格 2 > 1 |
| `.a` vs `.b` | 0-1-0 vs 0-1-0 | **寫在後面的** | 分數一樣，後面蓋前面 |

> **注意**：不能真的當成十進位相加。11 個 class 是 0-11-0，還是輸給 1 個 id 的 1-0-0。

## 例子：猜猜看是什麼顏色
```html
<div id="nav" class="menu">
    <p class="item">首頁</p>
</div>
```
```css
#nav p       { color: red; }      /* 1-0-1 */
.menu .item  { color: blue; }     /* 0-2-0 */
p.item       { color: green; }    /* 0-1-1 */
p            { color: gray; }     /* 0-0-1 */
```
答案是**紅色**。`#nav p` 有一個 id，第一格是 1，其他都是 0，直接贏。

## 老師的範例：猜猜四行字是什麼顏色
上課檔案：`s20261217_01_specificity.html`、`s20261217_02_important.html`（檔名寫 1217，內容是 12/09 早上的課）

```css
#text-green { color: darkgreen; }   /* 1-0-0 */
*           { color: red; }         /* 0-0-0 */
h1          { color: blue; }        /* 0-0-1 */
.text-pink  { color: lightpink; }   /* 0-1-0 */
.text-pink  { color: darkred; }     /* 0-1-0，跟上一條一樣，寫在後面 */
```
```html
<h1>h1 text</h1>
<h1 class="text-pink">h1 text class</h1>
<h1 class="text-pink" id="text-green">h1 text class and id</h1>
text
```
| 哪一行 | 套得到的規則 | 結果 | 為什麼 |
|---|---|---|---|
| `h1 text` | `*`、`h1` | **藍色** | `h1`（0-0-1）> `*`（0-0-0） |
| `h1 text class` | `*`、`h1`、兩條 `.text-pink` | **深紅色** | class 最大，兩條 class 一樣大，**後面的贏** |
| `h1 text class and id` | 全部 | **深綠色** | id（1-0-0）最大 |
| 最後的 `text` | `*` | **紅色** | 它直接在 body 裡，只有 `*` 選得到 |

**`*` 的分數是 0，但不是沒用**：別人都沒選到的地方（像最後那行 text），它就會生效。

### 加上 !important（02_important）
```css
.text-pink { color: lightpink !important; }
.text-pink { color: lightgoldenrodyellow !important; }
.text-pink { color: darkred; }
```
| 哪一行 | 結果 | 為什麼 |
|---|---|---|
| `h1 text class` | **淡金黃色** | 兩條 `!important` 打架，一樣大，後面的贏；沒有 important 的深紅色直接輸 |
| `h1 text class and id` | **淡金黃色** | `!important` 連 id 都壓過去了 |

### 老師的三句話
1. **同樣條件，越靠近（越後面）的越重**
2. **不同條件，id > class**
3. **少用 id，多用 class；!important 強制忽略權重，少用，容易出問題**

為什麼少用 id？id 的分數太大，之後想用 class 改樣式會改不動，只好越寫越多 id 或 !important，最後整份 CSS 很難維護。

## 三個特例
### 1. 行內樣式最大
```html
<p class="item" style="color: pink;">首頁</p>
```
寫在標籤上的 `style` 比任何選擇器都大，上面的例子會變粉紅色。

### 2. !important 比行內還大
```css
p { color: orange !important; }
```
加了 `!important` 就壓過所有東西，連行內樣式都輸。鄭宇翔老師的 `transition.html` 也有用到 `color: red !important;`。

> **注意**：`!important` 很霸道，用多了會變成「大家都 important，又要比誰比較 important」，很難改。**能不用就不用**，先試著把選擇器寫得更精準。

### 3. 分數一樣，後面贏
```css
.box { color: red; }
.box { color: blue; }   /* 這條在後面，贏 */
```
外部 CSS 檔和 `<style>` 也是一樣，**看誰比較晚出現**。

## 優先順序總整理（大到小）
1. `!important`
2. 行內樣式 `style="..."`
3. id 多的
4. class、屬性、偽類多的
5. 標籤、偽元素多的
6. 分數一樣：寫在後面的

## :where() 是什麼
```css
:where(.menu, .nav) a { color: black; }
```
`:where()` 括號裡可以放好幾個選擇器，意思是「其中一個符合就套用」。特別的是**括號裡的分數全部算 0**，所以上面這條只有 `a` 的 0-0-1，很容易被別的規則蓋過。適合用來寫「預設樣式」。

## 為什麼要懂權重
寫 CSS 最常遇到：「**我明明有寫，為什麼沒效果**？」九成是被別條分數更高的規則蓋掉了。

**除錯方法**：按 F12 → 點那個元素 → 看右邊的 Styles 面板。被蓋掉的屬性會有**刪除線**，最上面那條就是贏的規則，滑鼠移到選擇器上還會顯示分數。

## 自己練習
算出分數，比比看誰贏：
1. `ul li a` vs `.nav a`
2. `#main .box` vs `.content .box p`
3. `a:hover` vs `.link`（兩條寫在同一個 CSS 檔，`.link` 在後面）
4. `input[type="text"]` vs `.form input`

<details>
<summary>看答案</summary>

1. 0-0-3 vs **0-1-1** → `.nav a` 贏（第二格 1 > 0）
2. **1-1-0** vs 0-2-1 → `#main .box` 贏（第一格 1 > 0）
3. 0-1-1 vs 0-1-0 → **`a:hover` 贏**（第三格 1 > 0，順序只有分數一樣時才看）
4. 0-1-1 vs 0-1-1 → 分數一樣，**寫在後面的贏**
</details>

相關：[11/04 CSS 寫法、選擇器、權重](../../notes/02-CSS/css-4%2011%2004%20CSS%20%E4%B8%89%E7%A8%AE%E5%AF%AB%E6%B3%95%20%E9%81%B8%E6%93%87%E5%99%A8%20%E6%AC%8A%E9%87%8D.md)・[11/05 偽類、偽元素](../../notes/02-CSS/css-5%2011%2005%20%E5%81%BD%E9%A1%9E%20%E5%81%BD%E5%85%83%E7%B4%A0%20%E5%B1%AC%E6%80%A7%E9%81%B8%E6%93%87%E5%99%A8%20%E8%83%8C%E6%99%AF%E5%9C%96.md)

參考：[W3Schools CSS Specificity](https://www.w3schools.com/css/css_specificity.asp)
