# 第 4～6 步：首頁內容、選單、校長的話

> 丙級期中考｜進度：不懂｜上課日期：2026-12-02

## 一句話
從上往下把內容放進第 3 步的盒子。核心是 **iframe 的 `name` 要跟連結的 `target` 一模一樣**。

## 先記住 3 個觀念
1. **標籤就是盒子**：`<div>內容</div>`，開頭、結尾（多一條斜線），內容放中間
2. **屬性就是盒子的設定**：`<img src="..." width="994">` 裡的 `名字="值"`
3. **CSS 就是幫盒子化妝**：`.menu { color: #000000; }`，每行結尾的分號不能漏

**路徑小抄**：`./` = 跟我同一個資料夾，`../` = 往上一層資料夾

## 第 4 步：把內容放進首頁（20 分鐘）
### 4-1 標題區：logo，點了回首頁
```html
<div class="header">
    <a href="./index.html">
        <img src="./images/logo.png" alt="國立科技高中校園社團介紹網" width="994" height="60">
    </a>
</div>
```
把圖片包在 `<a>` 裡，效果就是「點圖片回首頁」。`alt` 是圖片載不出來時顯示的字。

### 4-2 左上：選單標題＋6 個社團
```html
<div class="left-top">
    <div class="menu-title">社團介紹</div>
    <div class="menu-container">
        <div class="menu"><a href="./guitar_history.html" target="myFrame">吉他社</a></div>
        <div class="menu">熱舞社</div>
        <div class="menu">棒球社</div>
        <div class="menu">羽球社</div>
        <div class="menu">足球社</div>
        <div class="menu">童軍社</div>
    </div>
</div>
```
題目只要求吉他社可以點，所以只有它包了 `<a>`。`target="myFrame"` 是「打開的頁面放進名叫 myFrame 的框框」。

### 4-3 左下：日期
```html
<div class="left-bottom update">最近更新日期：2026/12/04</div>
```
class 寫兩個名字用空格隔開，代表同時套用兩組 CSS。

### 4-4 右上：跑馬燈
```html
<div class="right-top">
    <marquee>歡迎光臨校園社團介紹網，參觀後請支持社團活動並熱烈參與</marquee>
</div>
```

### 4-5 右下：內容框框 iframe ⭐
```html
<div class="right-bottom">
    <iframe src="./main.html" name="myFrame" frameborder="0"></iframe>
</div>
```
- iframe 就像「網頁裡開一扇窗」，窗裡顯示另一個網頁
- `src`：一打開先顯示 main.html
- `name="myFrame"`：幫窗取名字，**要跟 4-2 的 target 一字不差，大小寫也一樣**

### 4-6 頁尾
```html
<div class="footer">網頁設計及維護：01王小明</div>
```

### 4-7 對應的 CSS
```css
.menu-title {
    font-family: '標楷體';
    font-size: 24px;
    color: #FF00FF;
    text-align: center;              /* 字置中 */
    border-bottom: 1px solid black;  /* 底線用下框線做 */
    width: 50%;
    margin: auto;                    /* 盒子本身置中 */
}
marquee {
    font-size: 24px;
    color: #0000FF;
    font-family: "標楷體";
}
iframe {
    width: 100%;    /* 塞滿外面的盒子 */
    height: 100%;
}
```

| 兩種置中 | 意思 |
|---|---|
| `text-align: center` | 盒子**裡面的字**置中 |
| `margin: auto` | **盒子本身**在外層置中（要有寬度才有效） |

## 第 5 步：選單滑鼠效果（5 分鐘）
```css
.menu-container {
    display: flex;
    flex-direction: column;  /* 直排 */
    align-items: center;     /* 水平置中 */
}
.menu {
    width: 200px;
    height: 35px;
    margin-top: 20px;
    padding-top: 6px;
    text-align: center;
    font-family: '標楷體';
    color: #000000;
    background-image: url('../images/menu1.png');
}
.menu:hover {
    background-image: url('../images/menu2.png');
}
.menu a {
    color: #000000;
    text-decoration: none;   /* 拿掉連結底線 */
}
```
- `:hover`：滑鼠停在上面的時候
- 路徑要看 **CSS 寫在哪裡**：

| CSS 寫在哪 | 圖片路徑 | 原因 |
|---|---|---|
| `css/style.css` 外部檔 | `../images/menu1.png` | CSS 檔在 css 資料夾裡，要先往上一層 |
| `index.html` 的 `<style>` 裡 | `./images/menu1.png` | 以 index.html 的位置算，images 就在旁邊 |

兩種都可以，**重點是路徑要跟著 CSS 的位置改**。寫在 `<style>` 裡的話，`<style>` 要放在 `<head>` 裡面，不要夾在 `</head>` 和 `<body>` 中間（瀏覽器還是會套用，但不是標準寫法）。

## 第 6 步：main.html 校長的話（10 分鐘）
這頁的樣式直接寫在自己的 `<style>` 裡。
```html
<!DOCTYPE html>
<html lang="zh-Hant">
<head>
    <meta charset="UTF-8">
    <title>main</title>
    <style>
        body { background-image: url('./images/0101.jpg'); }
        .container { text-align: center; }
        .container > p {
            font-family: "標楷體";
            font-size: 24px;
            font-weight: bold;    /* 粗體 */
            font-style: italic;   /* 斜體 */
            color: #0000FF;
        }
    </style>
</head>
<body>
    <div class="container">
        <img src="./images/0104.jpg" alt="科技高中校長" width="250" height="250">
        <br><br>
        <p>
            嗨！歡迎加入國立科技高中。<br>
            參加社團不僅可以豐富自己的人生、寬闊自己的視野，<br>
            也能砥礪技能、磨練人際、培養第二專長。<br>
            選擇一項您喜歡的社團，積極的參與和投入，<br>
            您會獲得一陣陣的驚喜！
        </p>
    </div>
</body>
</html>
```
- 背景圖寫在 body，圖比頁面小會自動重複鋪滿
- `.container > p`：container 裡**直接放的** p，`>` 可以想成「的兒子」

## 練習常錯的地方（12/10 自己練習時犯的錯）
做完第 4～6 步，先對照這張表檢查一遍：

| 症狀 | 原因 | 改法 |
|---|---|---|
| 選單完全沒有樣式 | HTML 寫 `class="memu"`，CSS 寫 `.menu`，拼字對不上 | HTML 和 CSS 的 class 名稱**一字不差** |
| 滑鼠移上去不換圖 | `.menu :hover` 中間多一個空格，變成選「menu 裡面的子元素」 | 黏在一起：`.menu:hover` |
| 下一行 CSS 失效 | CSS 用了 `// 註解` | CSS 註解只能用 `/* */` |
| 選單沒有置中 | `align-items: content` 不是正確的值 | `align-items: center` |
| 校長的話沒變藍色、標楷體 | 開頭寫成 `<class="container">`，少了 `div` | `<div class="container">` |
| 校長圖片靠左 | 沒寫置中 | `.container { text-align: center; }` |

**記憶法**：
- class 名稱打錯、少打標籤名稱 → 樣式**整塊沒作用**，第一個就檢查拼字
- 註解：HTML 用 `<!-- -->`，CSS 用 `/* */`，PHP、JS 用 `//`
- 冒號前後不能隨便加空格：`.menu:hover`、`a:hover`

上一篇：[第 1～3 步](../../notes/08-%E4%B8%99%E7%B4%9A%E6%9C%9F%E4%B8%AD%E8%80%83/exam-2%20%E7%AC%AC%201%EF%BD%9E3%20%E6%AD%A5%20%E8%B3%87%E6%96%99%E5%A4%BE%20%E4%BF%AE%E5%9C%96%20%E5%88%87%E7%89%88.md)・下一篇：[第 7～10 步：子頁](../../notes/08-%E4%B8%99%E7%B4%9A%E6%9C%9F%E4%B8%AD%E8%80%83/exam-4%20%E7%AC%AC%207%EF%BD%9E10%20%E6%AD%A5%20%E5%AD%90%E9%A0%81%E6%A8%A1%E6%9D%BF%20%E6%9B%B8%E7%B1%A4%20%E6%8C%89%E9%88%95%20%E6%AA%A2%E6%9F%A5.md)
