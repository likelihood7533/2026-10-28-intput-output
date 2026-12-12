# 全端流程：前後端怎麼串

> 專案｜進度：半懂｜整理日期：2026-12-08

## 一句話
**前端**是使用者看到的畫面，**後端**負責處理資料，**資料庫**負責存資料。全端就是三個都會一點，還知道它們怎麼接起來。

## 誰負責什麼
| 角色 | 技術 | 在哪裡跑 | 負責 |
|---|---|---|---|
| 前端 | HTML | 瀏覽器 | 內容和結構 |
| 前端 | CSS | 瀏覽器 | 外觀 |
| 前端 | JavaScript | 瀏覽器 | 互動 |
| 後端 | PHP | 伺服器（XAMPP 的 Apache） | 接收資料、處理邏輯、組 HTML |
| 資料庫 | MySQL | 伺服器（XAMPP 的 MySQL） | 存資料 |

## 一次「新增投票」發生了什麼
1. 使用者在**表單**填題目，按送出（HTML）
2. 瀏覽器把資料用 POST 送到 `create_poll.php`
3. PHP 用 `$_POST['title']` 拿到資料
4. PHP 組出 `INSERT INTO polls ...`，透過 PDO 送給 MySQL
5. MySQL 把資料存進 `polls` 表
6. PHP 用 `header('Location: polls.php')` 叫瀏覽器跳回列表
7. `polls.php` 用 `SELECT` 拿資料，`foreach` 印成 HTML
8. 瀏覽器收到 HTML，套上 CSS 顯示出來

## 要記住的兩件事
- **PHP 先跑完才送出**：瀏覽器按右鍵「檢視原始碼」只看得到 HTML，看不到 PHP。
- **前後端用表單的 `name` 對接**：表單 `name="title"` ↔ PHP `$_POST['title']` ↔ 資料表欄位 `title`。

相關：[表單](../../notes/01-HTML/html-2%20HTML%20%E8%A1%A8%E5%96%AE%20form%20%E8%88%87%20name.md)・[CRUD](../../notes/05-MySQL/mysql-1%20CRUD%20%E5%9B%9B%E5%A4%A7%E6%8C%87%E4%BB%A4.md)・[投票系統](../../notes/07-%E5%B0%88%E6%A1%88/project-2%20%E6%8A%95%E7%A5%A8%E7%B3%BB%E7%B5%B1.md)

**老師網站對照**：[PHP Lesson 1 網頁傳值](https://mackliu.github.io/php-book/2021/09/21/php-lesson-01/)、[PHP Lesson 4 PHP + MySQL](https://mackliu.github.io/php-book/2021/09/21/php-lesson-04/)
