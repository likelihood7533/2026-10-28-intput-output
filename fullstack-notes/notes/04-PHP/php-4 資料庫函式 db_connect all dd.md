# 資料庫函式 db_connect、all、dd

> PHP｜進度：半懂｜上課日期：2026-12-08

上一篇：[03 include 與畫星星 stars](../../notes/04-PHP/php-3%20include%20%E8%88%87%E7%95%AB%E6%98%9F%E6%98%9F%20stars.md)

三個函式各做一件事：**連線 → 拿資料 → 印出來**。

```php
$pdo  = db_connect('money');
$rows = all("transactions", " LIMIT 10");
dd($rows);
```

## db_connect：連線
```php
function db_connect($dbname) {
    return new PDO("mysql:host=localhost;charset=utf8;dbname=$dbname", 'root', '');
}
```
| 內容 | 意思 |
|---|---|
| `PDO` | PHP 內建、跟資料庫溝通的工具 |
| `new` | 建立一條新的連線 |
| `mysql:` | 用 MySQL |
| `host=localhost` | 資料庫在這台電腦 |
| `charset=utf8` | 中文不會亂碼 |
| `dbname=$dbname` | 要連哪個資料庫 |
| `'root'`, `''` | 帳號、密碼（XAMPP 預設沒密碼） |

## all：拼 SQL、拿多筆資料
```php
function all($table, $where = "", $arg = "") {
    global $pdo;
    $sql = "SELECT * FROM $table ";

    if (is_array($where)) {
        foreach ($where as $key => $value) {
            $tmp[] = "`$key`='$value'";
        }
        $sql .= " WHERE " . join(" AND ", $tmp);
    } else {
        $sql .= $where;
    }

    if (isset($arg)) {
        $sql .= $arg;
    }
    echo $sql;
    return $pdo->query($sql)->fetchAll(PDO::FETCH_ASSOC);
}
```

### 一段一段看
1. `global $pdo;`：借用外面的資料庫連線
2. `$sql = "SELECT * FROM $table ";`：先寫好開頭，**故意留空格**
3. `is_array($where)`：檢查是不是陣列
4. 是陣列 → `foreach` 一個一個變成 `` `欄位`='值' `` → 用 `join(" AND ", ...)` 串起來 → 接上 `WHERE`
5. 不是陣列 → 當字串直接接上去（字串裡要自己寫 `WHERE`）
6. `$arg`：再接一段，例如 `LIMIT 10`、`ORDER BY`
7. `echo $sql;`：印出拼好的 SQL，除錯用
8. `query()` 送出 → `fetchAll()` 拿回全部 → `FETCH_ASSOC` 用欄位名稱當標籤

### 符號
- `.`：字串串接
- `.=`：接在原本的後面，等於 `$sql = $sql . ...`
- `$tmp[] = ...`：在陣列最後面加一個
- `->`：「的」，`$pdo->query` 就是 `$pdo` 的 query 功能
- `` ` ``：反引號，標示欄位名稱

### 用法
```php
all("transactions");                                // 全部
all("transactions", ['status' => 'paid', 'id' => 3]); // 陣列條件
all("transactions", "WHERE id > 5");                // 字串條件
all("transactions", "", " ORDER BY id DESC LIMIT 5"); // 最新 5 筆
```

## dd：印出來看
```php
function dd($array) {
    echo "<pre>";
    print_r($array);
    echo "</pre>";
}
```
- `print_r()`：把陣列內容全部印出
- `<pre>`：照原本的換行和縮排顯示
- 名字借自 Laravel 的「dump and die」

## account 是什麼
`account` = **帳號**，會員資料表裡存登入帳號的欄位常這樣取名。
- 註冊：`INSERT INTO users (account, password) VALUES (?, ?)`
- 登入：`SELECT * FROM users WHERE account = ?`

## 安全提醒：SQL injection
`all()` 把值直接塞進 SQL。練習沒問題，但值如果來自**使用者輸入**，就可能被拿來改掉你的 SQL。之後要改用 `?` 佔位符號（prepared statement）：
```php
$stmt = $pdo->prepare('SELECT * FROM todos WHERE id = ?');
$stmt->execute([$id]);
```

下一篇：[05 單字 變數與邏輯](../../notes/04-PHP/php-5%20%E5%96%AE%E5%AD%97%20%E8%AE%8A%E6%95%B8%E8%88%87%E9%82%8F%E8%BC%AF.md)

> **注意**：老師後來把這組函式更新成完整的 CRUD 版本，見 [老師的 CRUD 函式組](../../notes/04-PHP/php-6%20%E8%80%81%E5%B8%AB%E7%9A%84%20CRUD%20%E5%87%BD%E5%BC%8F%E7%B5%84%20all%20find%20insert%20update%20del%20q.md)。

**老師網站對照**：[PHP Lesson 4 PHP + MySQL](https://mackliu.github.io/php-book/2021/09/21/php-lesson-04/)、[PHP Lesson 5 自訂函式](https://mackliu.github.io/php-book/2021/09/21/php-lesson-05/)
