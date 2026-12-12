# Unknown database

> 解法：資料庫還沒建立，先到 phpMyAdmin 匯入 schema.sql｜2026-12-08

## 錯誤訊息
```
SQLSTATE[HY000] [1049] Unknown database 'vote'
```

## 原因
PHP 要連的資料庫 `vote` 還不存在，或名字打錯了。

## 解法
1. 打開 `http://localhost/phpmyadmin`
2. 確認左邊有沒有 `vote` 資料庫
3. 沒有的話：上方「匯入」→ 選 `docs/schema.sql` → 執行
4. 有的話：檢查 `db_connect('vote')` 名字有沒有拼錯
