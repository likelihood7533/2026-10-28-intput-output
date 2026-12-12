# 查詢 SELECT 萬用公式

> MySQL｜進度：半懂｜上課日期：2026-12-08

## 一句話
新增、修改、刪除都是填空題，**查詢 SELECT 才是 MySQL 最難的地方**。難的不是語法，是把中文問題翻譯成 SQL。

## 萬用公式：照這個順序寫
```sql
SELECT   要哪些欄位
FROM     哪張表
JOIN     再接哪張表 ON 怎麼對起來
WHERE    篩選哪幾筆
GROUP BY 依什麼分組
HAVING   分組後再篩選
ORDER BY 怎麼排序
LIMIT    最多幾筆
```

> **注意**：順序不能換。不用每個都寫，用到哪幾個就照順序排，例如 `WHERE` 一定在 `ORDER BY` 前面。

| 部分 | 中文問法 | 例子 |
|---|---|---|
| `SELECT` | 我要看哪些欄位？ | `SELECT title, amount` |
| `FROM` | 資料在哪張表？ | `FROM transactions` |
| `JOIN ... ON` | 要不要接別張表？ | `JOIN categories ON ...` |
| `WHERE` | 只要哪幾筆？ | `WHERE amount > 500` |
| `GROUP BY` | 要不要分組統計？ | `GROUP BY type` |
| `HAVING` | 統計完再篩？ | `HAVING SUM(amount) > 3000` |
| `ORDER BY` | 怎麼排？ | `ORDER BY amount DESC` |
| `LIMIT` | 要幾筆？ | `LIMIT 10` |

## 中文翻 SQL 的三個步驟
以「**支出裡金額最大的 5 筆，列出品項和金額**」為例：

1. **要看什麼**？品項、金額 → `SELECT title, amount`
2. **從哪裡、篩什麼**？交易表、只要支出 → `FROM transactions WHERE type = 'expense'`
3. **怎麼排、要幾筆**？金額大到小、5 筆 → `ORDER BY amount DESC LIMIT 5`

```sql
SELECT title, amount
FROM transactions
WHERE type = 'expense'
ORDER BY amount DESC
LIMIT 5;
```

## WHERE 常用的條件寫法
| 寫法 | 意思 |
|---|---|
| `amount > 500` | 大於（還有 `<`、`>=`、`<=`） |
| `type = 'expense'` | 等於，文字要用**單引號** |
| `type != 'expense'` | 不等於 |
| `amount BETWEEN 100 AND 500` | 介於 100 到 500（含頭尾） |
| `title LIKE '%咖啡%'` | 包含「咖啡」，`%` 代表任意字 |
| `category IN (1, 3, 5)` | 是其中一個 |
| `note IS NULL` | 沒有填（不能寫 `= NULL`） |
| `A AND B` / `A OR B` | 兩個都要 / 其中一個就好 |

## 統計用的函式
| 函式 | 意思 | 例子 |
|---|---|---|
| `COUNT(*)` | 幾筆 | `SELECT COUNT(*) FROM transactions` |
| `SUM(欄位)` | 加總 | `SUM(amount)` |
| `AVG(欄位)` | 平均 | `AVG(amount)` |
| `MAX(欄位)` / `MIN(欄位)` | 最大 / 最小 | `MAX(amount)` |

搭配 `GROUP BY` 就能「每一組各算一次」：
```sql
SELECT type, COUNT(*) AS 筆數, SUM(amount) AS 總金額
FROM transactions
GROUP BY type;
```
`AS` 是幫欄位取別名，結果表頭就會顯示「筆數」「總金額」。

> **注意**：用了 `GROUP BY`，`SELECT` 後面只能放「分組的欄位」和「統計函式」。

## WHERE 和 HAVING 差在哪
- `WHERE`：**分組前**，一筆一筆篩
- `HAVING`：**分組後**，篩統計結果

```sql
-- 只算支出，再找總金額超過 3000 的分類
SELECT category, SUM(amount) AS 總金額
FROM transactions
WHERE type = 'expense'
GROUP BY category
HAVING SUM(amount) > 3000;
```

## JOIN：把兩張表接起來
交易表的 `category` 只存分類的編號，想看到分類的**名字**，就要接上分類表：
```sql
SELECT t.title, t.amount, c.name AS 分類
FROM transactions AS t
JOIN categories AS c ON t.category = c.id;
```
- `AS t`、`AS c`：幫表取短的別名，`t.title` 就是「交易表的 title」
- `ON`：兩張表怎麼對起來（交易的分類編號 = 分類表的 id）

| 寫法 | 結果 |
|---|---|
| `JOIN`（INNER JOIN） | 兩邊都對得上的才列出來，沒有分類的交易會**消失** |
| `LEFT JOIN` | 左邊的表**全部**列出來，對不上的那邊顯示 NULL |

```sql
-- 全部交易都列，沒分類的顯示「未分類」
SELECT t.title, IFNULL(c.name, '未分類') AS 分類
FROM transactions AS t
LEFT JOIN categories AS c ON t.category = c.id;
```

## 在 PHP 裡用：老師的 q() 萬用函式
```php
$rows = q("SELECT `id`,`type`,`amount`,`title` FROM `transactions` WHERE `amount` > 500");
dd($rows);
```
`q()` 是老師寫的函式，**你寫什麼 SQL，它就送什麼給資料庫**，再把結果全部拿回來。大概長這樣（以老師的檔案為準）：
```php
function q($sql) {
    global $pdo;
    return $pdo->query($sql)->fetchAll(PDO::FETCH_ASSOC);
}
```
| 函式 | 能做什麼 |
|---|---|
| `all('表', 條件)` | 只能查一張表，條件照它的格式傳 |
| `q("任何 SQL")` | 什麼查詢都行，`JOIN`、`GROUP BY` 都可以，但 SQL 要自己寫對 |

**練習技巧**：先在 phpMyAdmin 的「SQL」分頁把查詢寫對，再整句貼進 `q("...")`。

## 練習題（用 money 資料庫）
在 phpMyAdmin 點 money 資料庫 →「SQL」分頁，一題一題寫。

transactions 表的欄位：`id`、`txn_at`（時間）、`type`（income、expense、transfer）、`amount`、`account`（帳戶編號）、`to_account`、`category`（分類編號）、`store`（店家編號）、`title`、`note`。

> **注意**：分類表的名字欄位我寫成 `c.name`，如果第三關跑不出來，到 phpMyAdmin 看 categories 表的欄位名稱再換掉。

### 第一關：SELECT、WHERE、ORDER BY
1. 列出所有交易的品項和金額
2. 列出金額大於 500 的交易（就是老師那句）
3. 列出支出，金額由大到小
4. 列出品項包含「餐」的交易
5. 列出金額介於 100 到 1000 的交易，只要前 10 筆

<details>
<summary>看第一關答案</summary>

```sql
-- 1
SELECT title, amount FROM transactions;
-- 2
SELECT id, type, amount, title FROM transactions WHERE amount > 500;
-- 3
SELECT title, amount FROM transactions WHERE type = 'expense' ORDER BY amount DESC;
-- 4
SELECT title, amount FROM transactions WHERE title LIKE '%餐%';
-- 5
SELECT title, amount FROM transactions WHERE amount BETWEEN 100 AND 1000 LIMIT 10;
```
</details>

### 第二關：統計
6. 總共有幾筆交易？
7. 全部支出加起來多少錢？
8. 收入和支出各有幾筆、各多少錢？
9. 最貴的一筆支出是多少錢？

<details>
<summary>看第二關答案</summary>

```sql
-- 6
SELECT COUNT(*) FROM transactions;
-- 7
SELECT SUM(amount) FROM transactions WHERE type = 'expense';
-- 8
SELECT type, COUNT(*) AS 筆數, SUM(amount) AS 總金額 FROM transactions GROUP BY type;
-- 9
SELECT MAX(amount) FROM transactions WHERE type = 'expense';
```
</details>

### 第三關：JOIN
10. 列出每筆交易的品項、金額和分類名字
11. 全部交易都列出來，沒有分類的顯示「未分類」
12. 每個分類的支出總金額，由大到小排
13. 哪個分類花最多錢？只要第一名

<details>
<summary>看第三關答案</summary>

```sql
-- 10
SELECT t.title, t.amount, c.name AS 分類
FROM transactions AS t
JOIN categories AS c ON t.category = c.id;
-- 11
SELECT t.title, t.amount, IFNULL(c.name, '未分類') AS 分類
FROM transactions AS t
LEFT JOIN categories AS c ON t.category = c.id;
-- 12
SELECT c.name AS 分類, SUM(t.amount) AS 總金額
FROM transactions AS t
JOIN categories AS c ON t.category = c.id
WHERE t.type = 'expense'
GROUP BY c.name
ORDER BY 總金額 DESC;
-- 13：第 12 題最後加上
LIMIT 1;
```
</details>

寫完可以貼給 Claude 看，寫錯也沒關係，會解釋錯在哪。

相關：[CRUD 四大指令](../../notes/05-MySQL/mysql-1%20CRUD%20%E5%9B%9B%E5%A4%A7%E6%8C%87%E4%BB%A4.md)・[老師的 CRUD 函式組](../../notes/04-PHP/php-6%20%E8%80%81%E5%B8%AB%E7%9A%84%20CRUD%20%E5%87%BD%E5%BC%8F%E7%B5%84%20all%20find%20insert%20update%20del%20q.md)

**老師網站對照**：[資料庫 Lesson 3 SQL 語法](https://mackliu.github.io/php-book/2021/09/20/db-lesson-03/)、[資料庫 Lesson 4 SQL 常見函式](https://mackliu.github.io/php-book/2021/09/20/db-lesson-04/)、[資料庫 Lesson 5 結合查詢 JOIN](https://mackliu.github.io/php-book/2021/09/20/db-lesson-05/)、[資料庫 Lesson 7 SQL 語句順序](https://mackliu.github.io/php-book/2021/09/20/db-lesson-07/)
