# 11/16 session：記住登入狀態

> PHP｜進度：半懂｜上課日期：2026-11-16

## 一句話
**session 是伺服器幫每個訪客準備的置物櫃**：登入成功時把帳號放進 `$_SESSION`，之後每一頁都能檢查「這個人登入過沒有」。

上課檔案：`session.php`、`login/` 資料夾（login.php、api/chk_login.php、user.php）

## session 怎麼運作
1. 每一頁最上面寫 `session_start();`，打開置物櫃
2. 伺服器發給瀏覽器一張號碼牌（存在 cookie 裡）
3. 之後每次瀏覽器來，都會帶著號碼牌，伺服器就知道要打開哪個置物櫃
4. 放東西：`$_SESSION['login'] = 'admin';`；拿東西：`$_SESSION['login']`

| | session | cookie |
|---|---|---|
| 存在哪 | 伺服器 | 使用者的瀏覽器 |
| 使用者能不能改 | 不能 | 能 |
| 適合放 | 登入狀態、購物車 | 「記住我」、語言設定 |

## 登入成功時存進 session
`login/api/chk_login.php`：
```php
<?php
session_start();                    // 一定要在最上面

$users = [
    'acc' => 'admin',
    'pw'  => '1234',
];

if ($users['acc'] == $_POST['acc'] && $users['pw'] == $_POST['pw']) {
    $_SESSION['login'] = $_POST['acc'];      // 放進置物櫃
    header('Location: ../user.php?acc=' . $_POST['acc']);
} else {
    header('Location: ../error.php');
}
exit;
```
跟上一版比，只多了 `session_start()` 和 `$_SESSION['login'] = ...` 兩行。

## 登入頁先檢查有沒有登入過
`login/login.php`：
```php
<?php session_start(); ?>
...
<?php if (isset($_SESSION['login'])): ?>
    <h1>使用者已登入</h1>
    <p>帳號：<?= htmlspecialchars($_SESSION['login']) ?></p>
    <a href="user.php?acc=<?= urlencode($_SESSION['login']) ?>">前往會員中心</a>
<?php else: ?>
    <h1>會員登入</h1>
    <form action="./api/chk_login.php" method="post"> ... </form>
<?php endif; ?>
```
- 置物櫃裡有 `login` → 顯示「已登入」
- 沒有 → 顯示登入表單
- `if (...):` … `else:` … `endif;` 是夾在 HTML 裡的寫法，見 [萬年曆（二）](../../notes/04-PHP/php-8%2011%2010%20%E8%90%AC%E5%B9%B4%E6%9B%86%20%E4%BA%8C%20%E5%85%B1%E7%94%A8%E8%A8%88%E7%AE%97%E8%88%87%E5%A4%9A%E7%A8%AE%E5%A4%96%E8%A7%80.md)

## 重點
| 程式 | 意思 |
|---|---|
| `session_start()` | 每個要用 session 的頁面都要寫，而且要在任何 HTML 輸出**之前** |
| `$_SESSION['login'] = 值` | 存 |
| `isset($_SESSION['login'])` | 有沒有登入 |
| `unset($_SESSION['login'])` | 登出：把這個東西拿掉 |
| `session_destroy()` | 登出：整個置物櫃清掉 |

## 還可以改進的地方
老師這版只做到「存」和「檢查」，下一步通常會做：
1. **會員頁改用 session 檢查**：`login/user.php` 還是看網址的 `?acc=`，改成 `if (!isset($_SESSION['login']))` 就踢回登入頁，別人才不能直接打網址進來
2. **登出頁**：做一個 `logout.php`，裡面 `session_start(); unset($_SESSION['login']); header('Location: login.php');`
3. **路徑**：`login/` 資料夾裡的 user.php 和 error.php 還是導回 `login.html`，但這個資料夾的登入頁是 `login.php`，要記得改

> **注意**：`session_start()` 前面不能有任何輸出，連一個空白或換行都不行，不然會出現 `headers already sent` 錯誤。上課的 `session.php` 把它寫在 `<h2>` 後面，有些環境會跳出這個錯誤，習慣寫在檔案第一行最安全。

上一篇：[登入流程](../../notes/04-PHP/php-10%2011%2010%20%E7%99%BB%E5%85%A5%E6%B5%81%E7%A8%8B%20%E8%A1%A8%E5%96%AE%20%E6%AF%94%E5%B0%8D%E5%B8%B3%E5%AF%86%20%E8%BD%89%E5%9D%80.md)・相關：[投票系統](../../notes/07-%E5%B0%88%E6%A1%88/project-2%20%E6%8A%95%E7%A5%A8%E7%B3%BB%E7%B5%B1.md)（`login.php` 也是用 session）

**老師網站對照**：[PHP Lesson 2 COOKIE 和 SESSION](https://mackliu.github.io/php-book/2021/09/21/php-lesson-02/)
