# HTML 基本結構

> HTML｜進度：半懂｜整理日期：2026-12-08

## 一句話
HTML 用**標籤**把內容包起來，告訴瀏覽器「這是標題」「這是段落」。

## 骨架
```html
<!DOCTYPE html>
<html lang="zh-Hant">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>分頁上的標題</title>
</head>
<body>
    <h1>網頁上看得到的內容</h1>
</body>
</html>
```
- `<head>`：看不到的設定，例如編碼、標題、載入 CSS
- `<body>`：畫面上看得到的內容
- `charset="UTF-8"`：中文不會變亂碼

## 常用標籤
| 標籤 | 意思 |
|---|---|
| `<h1>`～`<h6>` | 標題，數字越小越大 |
| `<p>` | 段落 |
| `<a href="網址">` | 連結 |
| `<img src="圖片" alt="說明">` | 圖片 |
| `<div>` | 區塊（一個方框，最常用） |
| `<span>` | 一小段文字 |
| `<ul>` `<li>` | 項目清單 |
| `<br>` | 換行 |
| `<pre>` | 照原樣顯示，`dd()` 有用到 |

## 標籤的寫法
```html
<a href="index.php" class="btn">回首頁</a>
```
- `a`：標籤名稱
- `href`、`class`：**屬性**，補充設定
- 中間的「回首頁」：內容
- `</a>`：結束標籤

## 跟 PHP 的關係
`.php` 檔裡可以混著寫 HTML 和 PHP。`<?php ... ?>` 裡面的是 PHP，外面的是 HTML。PHP 先在伺服器跑完，送到瀏覽器的只剩 HTML。

相關：[HTML 表單 form 與 name](../../notes/01-HTML/html-2%20HTML%20%E8%A1%A8%E5%96%AE%20form%20%E8%88%87%20name.md)・[全端流程](../../notes/07-%E5%B0%88%E6%A1%88/project-1%20%E5%85%A8%E7%AB%AF%E6%B5%81%E7%A8%8B%20%E5%89%8D%E5%BE%8C%E7%AB%AF%E6%80%8E%E9%BA%BC%E4%B8%B2.md)
