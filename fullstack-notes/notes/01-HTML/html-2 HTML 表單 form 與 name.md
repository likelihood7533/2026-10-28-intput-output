# HTML 表單 form 與 name

> HTML｜進度：不懂｜整理日期：2026-12-08

## 一句話
表單是**前端把資料送給後端**的方法。`name` 是資料的標籤，PHP 用它來拿值。

## 例子
```html
<form action="create.php" method="post">
    <input type="text" name="title" placeholder="投票題目">
    <input type="text" name="options[]">
    <input type="text" name="options[]">
    <button type="submit">送出</button>
</form>
```

| 屬性 | 意思 |
|---|---|
| `action` | 送去哪一支 PHP |
| `method="post"` | 用 POST 送（資料不會出現在網址上） |
| `method="get"` | 用 GET 送（資料會出現在網址，例如 `?id=1`） |
| `name` | 這個欄位的名字，**一定要寫**，沒寫 PHP 收不到 |
| `name="options[]"` | 加 `[]`，多個欄位會變成陣列 |

## PHP 那邊怎麼收
```php
$title   = $_POST['title'];     // 對應 name="title"
$options = $_POST['options'];   // 陣列
```
網址上的 `?id=1` 則用 `$_GET['id']`。

## 記法
**表單的 `name` = PHP 的 `$_POST['name']`**，兩邊名字要一模一樣。

相關：[HTML 基本結構](../../notes/01-HTML/html-1%20HTML%20%E5%9F%BA%E6%9C%AC%E7%B5%90%E6%A7%8B.md)・[CRUD 四大指令](../../notes/05-MySQL/mysql-1%20CRUD%20%E5%9B%9B%E5%A4%A7%E6%8C%87%E4%BB%A4.md)・[全端流程](../../notes/07-%E5%B0%88%E6%A1%88/project-1%20%E5%85%A8%E7%AB%AF%E6%B5%81%E7%A8%8B%20%E5%89%8D%E5%BE%8C%E7%AB%AF%E6%80%8E%E9%BA%BC%E4%B8%B2.md)

**老師網站對照**：[PHP Lesson 1 網頁傳值](https://mackliu.github.io/php-book/2021/09/21/php-lesson-01/)
