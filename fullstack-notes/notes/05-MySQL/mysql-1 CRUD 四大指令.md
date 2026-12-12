# CRUD 四大指令

> MySQL｜進度：半懂｜整理日期：2026-12-08

## 一句話
資料庫只做四件事：**新增、讀取、修改、刪除**，英文縮寫 CRUD。

| 字母 | 意思 | SQL | 投票系統的例子 |
|---|---|---|---|
| C | Create 新增 | `INSERT INTO` | 新增投票、投一票 |
| R | Read 讀取 | `SELECT` | 投票列表、看結果 |
| U | Update 修改 | `UPDATE` | 改題目、上架下架 |
| D | Delete 刪除 | `DELETE` | 刪除投票 |

## 寫法
```sql
-- C 新增
INSERT INTO todos (title) VALUES ('寫作業');

-- R 讀取
SELECT * FROM todos;
SELECT * FROM todos WHERE id = 3;
SELECT * FROM todos ORDER BY id DESC LIMIT 10;

-- U 修改（一定要加 WHERE！）
UPDATE todos SET title = '寫完作業' WHERE id = 3;

-- D 刪除（一定要加 WHERE！）
DELETE FROM todos WHERE id = 3;
```

> **注意**：UPDATE 和 DELETE 忘了加 WHERE
> 整張表的資料都會被改掉或刪掉。

## 在 PHP 裡用（安全寫法）
```php
$stmt = $pdo->prepare('SQL 指令，值的位置放 ?');  // 1. 準備
$stmt->execute([值1, 值2]);                       // 2. 填值並執行
$rows = $stmt->fetchAll();                        // 3. SELECT 才需要
header('Location: index.php');                    // 4. 新增/修改/刪除後跳回列表
```

## 練習方式
在 phpMyAdmin 的「SQL」分頁手打上面的句子，一次執行一句，看資料表怎麼變。

相關：[查詢 SELECT 萬用公式](../../notes/05-MySQL/mysql-2%20%E6%9F%A5%E8%A9%A2%20SELECT%20%E8%90%AC%E7%94%A8%E5%85%AC%E5%BC%8F.md)・[資料庫函式](../../notes/04-PHP/php-4%20%E8%B3%87%E6%96%99%E5%BA%AB%E5%87%BD%E5%BC%8F%20db_connect%20all%20dd.md)・[表單](../../notes/01-HTML/html-2%20HTML%20%E8%A1%A8%E5%96%AE%20form%20%E8%88%87%20name.md)

**老師網站對照**：[資料庫 Lesson 1 SQL 基本操作](https://mackliu.github.io/php-book/2021/09/20/db-lesson-01/)、[資料庫 Lesson 3 SQL 語法](https://mackliu.github.io/php-book/2021/09/20/db-lesson-03/)
