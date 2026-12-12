# Cannot redeclare function

> 解法：同一個函式被定義兩次，刪掉其中一個或只 include 一次｜2026-12-08

## 錯誤訊息
```
Fatal error: Cannot redeclare dd()
```

## 原因
同一個函式名稱被定義了兩次。例如 `common.php` 和 `db.php` 裡都有 `dd()`，又同時 `include` 這兩個檔案。

## 解法
- 把重複的函式刪掉，只留一個地方
- 或改用 `include_once`，避免同一個檔案被載入兩次
