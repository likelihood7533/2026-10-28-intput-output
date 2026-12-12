# 10/14 HTML 骨架、換行、嵌入影片

> HTML｜進度：半懂｜上課日期：2026-10-14

## 一句話
每個網頁都從同一個**骨架**開始；`<br>` 換行、`<iframe>` 嵌影片、`<img>` 放網路圖片，再用表格排出九宮格。

上課檔案：`s20261014/` 的 01_html、02_song、03_table

## HTML 骨架
在 VS Code 打 `!` 再按 `Tab`，就會自動長出來：
```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Document</title>
    <style>
        /* CSS 寫在這裡 */
    </style>
</head>
<body>
    <!-- 看得到的內容寫在這裡 -->
</body>
</html>
```
| 部分 | 意思 |
|---|---|
| `<head>` | 設定區，看不到：編碼、分頁標題、CSS |
| `<body>` | 內容區，畫面上看得到的東西 |
| `<title>` | 瀏覽器分頁上的標題 |
| `charset="UTF-8"` | 中文才不會變亂碼 |

## 標題、段落、換行
```html
<h1>大標題</h1>
<p>這是一個段落。</p>
第一行<br>
第二行<br><br>
空一行之後的第三行
```
- `<h1>`～`<h6>`：標題，數字越小字越大
- `<p>`：段落，前後會自動空一點距離
- `<br>`：換行，**不用寫結尾標籤**。在 HTML 裡直接按 Enter 是不會換行的，一定要用 `<br>`

上課用一首英文歌的歌詞練習：每一行歌詞後面加 `<br>`，再用 CSS 把標題變紅色、置中：
```css
h1 {
    color: red;
    text-align: center;
}
```

## 嵌入 YouTube 影片
到 YouTube 影片按「分享」→「嵌入」，複製那段 `<iframe>` 程式碼貼進來：
```html
<iframe width="560" height="315" src="https://www.youtube.com/embed/影片代碼" allowfullscreen></iframe>
```
`<iframe>` 就像「網頁裡開一扇窗」，窗裡顯示另一個網頁。期中考的校園社團網也是用它。

## 用網路上的假圖片
```html
<img src="https://picsum.photos/id/20/400/300" alt="">
```
picsum.photos 是免費的假圖片網站：`id/20` 是第幾張圖，`400/300` 是寬 400、高 300。練習排版時很好用。

## 九宮格表格
```html
<table>
    <tr><td>1</td><td>2</td><td>3</td></tr>
    <tr><td>4</td><td>5</td><td>6</td></tr>
    <tr><td>7</td><td>8</td><td>9</td></tr>
</table>
```
```css
table {
    width: 80%;
    margin: auto;          /* 表格置中 */
}
td {
    height: 100px;
    text-align: center;    /* 文字置中 */
    background-color: lightblue;
}
```
兩種置中：`margin: auto` 讓**整個盒子**置中，`text-align: center` 讓**裡面的字**置中。

## VS Code 多游標技巧
| 快捷鍵 | 做什麼 |
|---|---|
| `!` + `Tab` | 產生 HTML 骨架 |
| `Alt + Shift + 滑鼠左鍵拖曳` | 一次選很多行，同時打字 |
| `Alt + 滑鼠左鍵` | 點哪裡就多一個游標 |
| `Home` / `End` | 跳到這行最前面 / 最後面 |

**每行結尾一次加 `<br>`**：`Alt + Shift` 拖曳選取多行 → 按 `End` → 打 `<br>`。

上一堂：[10/12 圖片與表格](../../notes/01-HTML/html-3%2010%2012%20%E5%9C%96%E7%89%87%E8%88%87%E8%A1%A8%E6%A0%BC%20%E4%BB%BF%E5%81%9A%E7%94%A2%E5%93%81%E9%A0%81.md)・下一堂：[10/20 表格合併](../../notes/01-HTML/html-5%2010%2020%20%E8%A1%A8%E6%A0%BC%E5%90%88%E4%BD%B5%20colspan%20rowspan.md)

**老師網站對照**：[VS Code 安裝與設定](https://mackliu.github.io/php-book/2021/09/18/dev-tools-02/)、[常用快速鍵及打字練習](https://mackliu.github.io/php-book/2021/09/18/dev-tools-07/)
