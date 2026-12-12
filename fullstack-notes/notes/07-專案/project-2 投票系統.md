# 投票系統

> 專案｜進度：半懂｜整理日期：2026-12-08

上課的期末專案，把前端、PHP、MySQL 串在一起的完整例子。

## 檔案地圖
| 檔案 | 有沒有畫面 | 做什麼 | CRUD |
|---|---|---|---|
| `index.php` | 有 | 前台投票列表 | R |
| `poll.php` | 有 | 單一投票頁 | R |
| `vote.php` | 沒有 | 處理投票 | C |
| `result.php` | 有 | 投票結果 | R |
| `admin/polls.php` | 有 | 後台投票管理 | R |
| `admin/poll_form.php` | 有 | 新增、修改的表單 | — |
| `api/create_poll.php` | 沒有 | 新增投票 | C |
| `api/update_poll.php` | 沒有 | 修改投票 | U |
| `admin/poll_status.php` | 沒有 | 上架、下架 | U |
| `admin/poll_delete.php` | 沒有 | 刪除 | D |
| `includes/db.php` | 沒有 | 連資料庫 | — |
| `includes/data.php` | 沒有 | 撈資料的函式 | R |

## 建議閱讀順序
- [ ] 第 1 關：`includes/config.php` → `includes/db.php`
- [ ] 第 2 關：`index.php` → `data.php` 的 `public_polls()`
- [ ] 第 3 關：`poll.php` → `find_poll()`、`poll_options()`
- [ ] 第 4 關：`admin/poll_form.php` → `api/create_poll.php`
- [ ] 第 5 關：`update_poll.php`、`poll_status.php`、`poll_delete.php`

## 管理者帳號
帳號 `admin`，密碼 `admin1234`（本機練習用）。

## 我的筆記
（上課時把看懂的地方、問題寫在這裡）

相關：[全端流程 前後端怎麼串](../../notes/07-%E5%B0%88%E6%A1%88/project-1%20%E5%85%A8%E7%AB%AF%E6%B5%81%E7%A8%8B%20%E5%89%8D%E5%BE%8C%E7%AB%AF%E6%80%8E%E9%BA%BC%E4%B8%B2.md)・[CRUD 四大指令](../../notes/05-MySQL/mysql-1%20CRUD%20%E5%9B%9B%E5%A4%A7%E6%8C%87%E4%BB%A4.md)
