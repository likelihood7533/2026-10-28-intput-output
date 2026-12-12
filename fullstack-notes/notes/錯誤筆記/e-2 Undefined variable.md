# Undefined variable

> 解法：函式裡讀不到外面的變數，改用參數或 global｜2026-12-08

## 錯誤訊息
```
Warning: Undefined variable $pdo
```

## 原因
1. 變數名稱打錯（大小寫也算）
2. 在**函式裡面**用了外面的變數。函式裡看不到外面的變數

## 解法
```php
function all($table) {
    global $pdo;   // 借用外面的 $pdo
    ...
}
```
或把變數當參數傳進去。
