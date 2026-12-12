# 老師的 CRUD 函式組：all、find、insert、update、del、q

> PHP｜進度：不懂｜上課日期：2026-12-08

## 一句話
老師把資料庫的動作包成 6 個函式：`all`、`find` 查詢，`insert` 新增，`update` 修改，`del` 刪除，`q` 萬用。**用法都是「表名，再加條件**」。

## 一張表看懂
| 函式 | CRUD | 做什麼 | 回傳 |
|---|---|---|---|
| `all($table, 條件, 額外)` | R | 拿**多筆** | 二維陣列（很多筆） |
| `find($table, 條件)` | R | 拿**一筆** | 一維陣列（一筆） |
| `insert($table, $data)` | C | 新增一筆 | 無 |
| `update($table, $data)` | U | 修改一筆（`$data` 裡要有 `id`） | 改了幾筆 |
| `del($table, 條件)` | D | 刪除 | 刪了幾筆 |
| `q($sql)` | 萬用 | 自己寫的任何 SELECT | 二維陣列 |

## 新觀念：...$arg 可以傳任意個參數
```php
function all($table, ...$arg) {
```
`...$arg` 的意思是「後面傳幾個都可以，全部收進 `$arg` 這個陣列」。

| 呼叫 | `$arg` 裡面 |
|---|---|
| `all('transactions')` | `[]`（空的） |
| `all('transactions', ['type'=>'income'])` | `[ ['type'=>'income'] ]` |
| `all('transactions', ['type'=>'income'], ' ORDER BY amount DESC')` | `[ 條件陣列, ' ORDER BY ...' ]` |

所以函式裡用 `$arg[0]` 拿第一個（條件）、`$arg[1]` 拿第二個（額外的字串），再用 `isset()` 檢查有沒有傳。比舊版 `$where = ""` 的寫法更有彈性。

## all：拿多筆
```php
$rows = all('transactions');                                   // 全部
$rows = all('transactions', ['type'=>'income', 'account'=>4]); // 收入而且帳戶是 4
$rows = all('transactions', ['type'=>'income'], ' ORDER BY amount DESC'); // 再加排序
$rows = all('transactions', ' WHERE amount > 500');            // 條件直接寫字串
```
陣列條件會變成 `` WHERE `type`='income' AND `account`='4' ``。

## find：拿一筆
```php
$row = find('transactions', 5);                       // id 是 5 的那筆
$row = find('transactions', ['title'=>'朋友聚餐']);    // 品項是「朋友聚餐」的那筆
echo $row['amount'];                                   // 直接拿欄位
```
- 傳**數字** → 當作 id，變成 `` WHERE `id`='5' ``
- 傳**陣列** → 跟 `all` 一樣組條件
- 用 `fetch()` 不是 `fetchAll()`，所以只拿**第一筆**，結果是一維陣列，可以直接 `$row['title']`

| | `all` 的結果 | `find` 的結果 |
|---|---|---|
| 長相 | `[ [第1筆], [第2筆], ... ]` | `[ 'id'=>5, 'title'=>'...' ]` |
| 拿金額 | `$rows[0]['amount']` | `$row['amount']` |
| 印出來 | 要用 `foreach` | 直接用 |

## insert：新增一筆
```php
$data = [
    'txn_at'  => '2026-12-08 15:11:00',
    'type'    => 'expense',
    'amount'  => '560',
    'account' => '1',
    'category'=> '4',
    'store'   => '11',
    'title'   => '隨便買買',
    'note'    => '亂測'
];
insert('transactions', $data);
```
函式裡面做的事：
```php
$cols = array_keys($array);                      // 拿出所有 key → 欄位名稱
$sql .= "(`" . join("`, `", $cols) . "`)";       // (`txn_at`, `type`, `amount`, ...)
$sql .= " VALUES('" . join("', '", $array) . "')"; // VALUES('2026-12-08 ...', 'expense', ...)
```
**陣列的 key = 欄位名稱，value = 要存的值**，跟上課講的 `array_keys()`、`array_values()` 同一個觀念。

> **注意**：老師測試資料裡 `'account'=>'悠遊卡'` 是文字，但查詢時用的是 `'account'=>4` 數字。account 欄位存的應該是帳戶的**編號**，新增時要填數字，請到 phpMyAdmin 確認。

## update：修改一筆
```php
update('transactions', ['id'=>5, 'amount'=>'800', 'note'=>'改過了']);
```
函式裡面做的事：
1. `$id = $arg[0]['id'];`：先把 id 拿出來記住
2. `unset($arg[0]['id']);`：從陣列刪掉 id（id 本身不用改）
3. 剩下的組成 `` `amount` = '800', `note` = '改過了' ``
4. 最後加上 `` WHERE `id`='5' ``

結果：`` UPDATE transactions SET `amount` = '800', `note` = '改過了' WHERE `id`='5' ``

**陣列裡一定要有 `id`**，不然不知道要改哪一筆。常見用法是先 `find` 拿出來、改值、再 `update` 存回去：
```php
$row = find('transactions', 5);
$row['amount'] = 800;
update('transactions', $row);
```

## del：刪除
```php
del('transactions', 5);                        // 刪 id 是 5 的那筆
del('transactions', ['type'=>'transfer']);     // 刪掉所有轉帳
```

> **注意**：`del('transactions')` 什麼條件都不給，會變成 `DELETE FROM transactions`，**整張表清空**！練習前先備份，或在 phpMyAdmin 匯出一份。

## q：萬用查詢
```php
$rows = q("SELECT `id`,`type`,`amount`,`title` FROM `transactions` WHERE `amount` > 500");
```
你寫什麼 SQL 就送什麼。`all` 和 `find` 只能查一張表，要 `JOIN`、`GROUP BY` 就用 `q()`。寫法見 [查詢 SELECT 萬用公式](../../notes/05-MySQL/mysql-2%20%E6%9F%A5%E8%A9%A2%20SELECT%20%E8%90%AC%E7%94%A8%E5%85%AC%E5%BC%8F.md)。

## query 和 exec 差在哪
| | 用在 | 回傳 |
|---|---|---|
| `$pdo->query($sql)` | SELECT（要拿資料回來） | 結果，再接 `fetch()` 或 `fetchAll()` |
| `$pdo->exec($sql)` | INSERT、UPDATE、DELETE（只要執行） | 影響了幾筆 |

## 從 transactions 表看到的欄位
| 欄位 | 意思 |
|---|---|
| `id` | 編號 |
| `txn_at` | 交易時間 |
| `type` | 種類：`income` 收入、`expense` 支出、`transfer` 轉帳 |
| `amount` | 金額 |
| `account` | 帳戶編號 |
| `to_account` | 轉入帳戶（轉帳才有） |
| `category` | 分類編號 |
| `store` | 店家編號 |
| `title` | 品項 |
| `note` | 備註 |

## 除錯小技巧
`find`、`del`、`insert` 裡面都有 `echo $sql;`，執行時畫面會先印出組好的 SQL。看不懂結果時，把那句 SQL 複製到 phpMyAdmin 的「SQL」分頁執行，就知道問題在 SQL 還是在 PHP。

上課重點整理：[12/08 自訂函式](../../notes/04-PHP/php-12%2012%2008%20%E4%B8%8A%E8%AA%B2%E9%87%8D%E9%BB%9E%20%E8%87%AA%E8%A8%82%E5%87%BD%E5%BC%8F.md)・上一版：[資料庫函式 db_connect、all、dd](../../notes/04-PHP/php-4%20%E8%B3%87%E6%96%99%E5%BA%AB%E5%87%BD%E5%BC%8F%20db_connect%20all%20dd.md)・相關：[CRUD 四大指令](../../notes/05-MySQL/mysql-1%20CRUD%20%E5%9B%9B%E5%A4%A7%E6%8C%87%E4%BB%A4.md)

**老師網站對照**：[PHP Lesson 4 PHP + MySQL](https://mackliu.github.io/php-book/2021/09/21/php-lesson-04/)、[PHP Lesson 5 自訂函式](https://mackliu.github.io/php-book/2021/09/21/php-lesson-05/)、[練習解答 01 常用自訂函式](https://mackliu.github.io/php-book/2021/11/30/php-practice-anser-01/)
