# 11/19 include 共用版面：頁首、選單、頁尾

> PHP｜進度：半懂｜上課日期：2026-11-19

## 一句話
每一頁都一樣的部分（頁首、選單、頁尾）拆成獨立檔案，每頁用 `include_once` 拿進來。**改一個檔案，全站一起變**。

上課檔案：`include/` 資料夾（優品辦公用品公司網站）

## 檔案架構
```
include/
 ├ css/style.css
 ├ inc/
 │  ├ header.php     頁首：公司名稱、客服電話
 │  ├ navbar.php     選單
 │  └ footer.php     頁尾：地址、電話、版權
 ├ index.php         首頁
 ├ about.php         關於我們
 ├ products.php      產品介紹
 ├ contact.php       與我們聯絡
 └ stakeholder.php   關係人專區
```

## 每一頁長這樣
```php
<!DOCTYPE html>
<html lang="zh-Hant">
<head>
    <meta charset="UTF-8">
    <title>優品辦公用品有限公司</title>
    <link rel="stylesheet" href="./css/style.css">
</head>
<body>
    <?php include_once "./inc/header.php" ?>
    <?php include_once "./inc/navbar.php" ?>

    <main class="main">
        <!-- 只有這裡每頁不一樣 -->
    </main>

    <?php include_once "./inc/footer.php"; ?>
</body>
</html>
```
五個頁面只有 `<main>` 裡面不一樣，上下都是共用的。

## include 家族
| 寫法 | 找不到檔案時 | 同一個檔案重複載入 |
|---|---|---|
| `include` | 警告，程式繼續跑 | 會載入兩次 |
| `include_once` | 警告，程式繼續跑 | 只載入一次 |
| `require` | **錯誤，程式停止** | 會載入兩次 |
| `require_once` | **錯誤，程式停止** | 只載入一次 |

版面零件用 `include_once`；少了就不能跑的檔案（例如資料庫連線）用 `require_once`。

## 頁尾自動顯示今年
```php
&copy; <?php echo date('Y'); ?> 優品辦公用品有限公司 版權所有
```
`&copy;` 是 © 符號。年份用 `date('Y')`，明年不用改。

## 選單自動標示目前這一頁
`inc/navbar.php` 比原本的 `navbar.php` 多了這段：
```php
<?php $file = pathinfo($_SERVER['SCRIPT_NAME'], PATHINFO_FILENAME); ?>

<li><a <?= ($file == 'index') ? "class='active'" : ""; ?> href="index.php">首頁</a></li>
<li><a <?= ($file == 'about') ? "class='active'" : ""; ?> href="about.php">關於我們</a></li>
```
| 程式 | 意思 |
|---|---|
| `$_SERVER['SCRIPT_NAME']` | 現在打開的是哪個檔案，例如 `/include/about.php` |
| `pathinfo(..., PATHINFO_FILENAME)` | 只拿檔名，不要路徑和副檔名 → `about` |
| `(條件) ? A : B` | 是這一頁就印 `class='active'`，不是就印空字串 |

```css
.navbar .active {
    /* 目前這頁的選單項目換顏色 */
}
```
navbar.php 只有一份，但它被 about.php 載入時，`$file` 就是 `about`，所以「關於我們」會亮起來。

> **注意**：`inc/header.php` 的公司名稱寫成「文利辦公用品」，頁尾和標題是「優品辦公用品」，應該是上課改到一半，自己練習時可以統一。

相關：[include 與畫星星](../../notes/04-PHP/php-3%20include%20%E8%88%87%E7%95%AB%E6%98%9F%E6%98%9F%20stars.md)・[投票系統](../../notes/07-%E5%B0%88%E6%A1%88/project-2%20%E6%8A%95%E7%A5%A8%E7%B3%BB%E7%B5%B1.md)（`includes/header.php` 也是同樣做法）

**老師網站對照**：[PHP Lesson 3 程式檔案拆分](https://mackliu.github.io/php-book/2021/09/21/php-lesson-03/)
