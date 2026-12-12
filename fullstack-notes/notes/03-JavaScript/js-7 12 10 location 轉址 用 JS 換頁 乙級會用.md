# 12/10 location 轉址：用 JS 換頁（乙級會用）

> JavaScript｜進度：半懂｜上課日期：2026-12-10

## 一句話
`location` 是 **BOM** 的一員（住在 `window` 裡），管的是**網址**：可以讀現在的網址，也可以**用 JS 換頁**。老師說乙級檢定會用到，最常用的是 `location.href = '網址'`。

## 轉址是什麼？要幹嘛？
**轉址 = 自動把人帶到另一個網址**，不用使用者自己點連結或打網址。

生活中其實天天遇到：

| 情況 | 轉址做了什麼 |
|---|---|
| 登入成功 | 自動跳到會員中心 |
| 沒登入就想看會員頁 | 自動踢回登入頁 |
| 表單送出後 | 自動跳到「感謝填寫」頁 |
| 刪除一筆資料後 | 自動回到列表頁（或重新整理） |
| 網站搬家 | 打舊網址會自動跳到新網址 |
| 付款完成 | 從付款頁跳回商店的訂單頁 |

`<a>` 連結要**使用者自己點**才換頁；轉址是**程式決定什麼時候換頁**，通常是「做完一件事之後」。

## 老師的範例：四顆按鈕試四種寫法
```html
<button type="button" id="hrefBtn">hrefBtn</button>
<button type="button" id="replaceBtn">replaceBtn</button>
<button type="button" id="reloadBtn">reloadBtn</button>
<button type="button" id="asignBtn">asignBtn</button>

<script>
    // 1.bind：這次用 getElementById，用 id 抓（不用加 #）
    let hrefBtn = document.getElementById('hrefBtn');
    let replaceBtn = document.getElementById('replaceBtn');
    let reloadBtn = document.getElementById('reloadBtn');
    let asignBtn = document.getElementById('asignBtn');

    // 2.action
    hrefBtn.addEventListener('click', function () {
        // href 是「屬性」（property）：用 = 設定新網址 → 可以按上一頁回來
        window.location.href = 'https://www.w3schools.com/';
    });

    replaceBtn.addEventListener('click', function () {
        // replace() 是「方法」（method）：用 () 傳網址 → 取代目前這頁，回不到上一頁
        window.location.replace('https://www.w3schools.com/');
    });

    reloadBtn.addEventListener('click', function () {
        // reload()：重新整理目前這頁
        window.location.reload();
    });

    asignBtn.addEventListener('click', function () {
        // assign()：方法，效果跟 href 一樣，可以回上一頁
        window.location.assign('https://www.w3schools.com/');
    });
</script>
```

**試試看**：四顆都按一次，跳到 W3Schools 之後按瀏覽器的「上一頁」。`href` 和 `assign` 回得來，`replace` 回不來。

### 今天的新東西
| | 說明 |
|---|---|
| `document.getElementById('hrefBtn')` | 用 id 抓元素，**括號裡不用加 #**。跟 `querySelector('#hrefBtn')` 效果一樣 |
| `window.location` | 完整寫法，平常省略 `window.` 寫 `location` 也可以 |
| 屬性 property | 一個值，用 `=` 設定：`location.href = '…'` |
| 方法 method | 一個動作，後面加 `()`：`location.replace('…')` |
| `window.location = '…'` | 直接給網址也會跳，效果等於 `location.href = '…'` |

老師的按鈕 id 寫 `asignBtn`（少一個 s），方法名稱要拼對：是 `assign`。id 是自己取的名字，拼錯沒關係，只要前後一致。

### 每種語言都有轉址
老師列出來讓你知道：**轉址是每個網站都需要的功能**，只是每種語言寫法不同。

| 語言 | 寫法 |
|---|---|
| PHP | `header("Location: https://www.google.com");` |
| JS | `location.href = "https://www.google.com";` |
| Laravel（PHP 框架，2 月會學） | `return redirect()->to("https://www.google.com");` |
| Python | `return redirect("https://www.google.com")` |
| Java | `response.sendRedirect("https://www.google.com");` |

## location 裡面有什麼
假設現在的網址是：

```
http://localhost/bquiz/index.php?do=news&p=2#top
```

| 寫法 | 拿到什麼 | 例子 |
|---|---|---|
| `location.href` | **整個網址** | `http://localhost/bquiz/index.php?do=news&p=2#top` |
| `location.protocol` | 協定 | `http:` |
| `location.hostname` | 主機名稱 | `localhost` |
| `location.pathname` | 檔案路徑 | `/bquiz/index.php` |
| `location.search` | `?` 後面的參數 | `?do=news&p=2` |
| `location.hash` | `#` 後面 | `#top` |

**動手看**：隨便打開一個網頁，F12 → Console 打 `location` 按 Enter，點開就看得到全部。

## 用 JS 換頁：四種寫法
```js
// 1. 最常用：跳到別頁（可以按「上一頁」回來）
location.href = '?do=admin';

// 2. 跟 1 一樣效果，寫成函式的樣子
location.assign('?do=admin');

// 3. 跳到別頁，但「上一頁」回不來（取代目前這頁的紀錄）
location.replace('?do=admin');

// 4. 重新整理目前這頁
location.reload();
```

| 寫法 | 換頁 | 能按上一頁回來嗎 | 什麼時候用 |
|---|---|---|---|
| `location.href = '…'` | ✅ | ✅ | 一般按鈕換頁 |
| `location.assign('…')` | ✅ | ✅ | 同上 |
| `location.replace('…')` | ✅ | ❌ | 登入、登出後，不想讓人按上一頁回去 |
| `location.reload()` | 重新整理 | — | 刪除、修改完資料，讓畫面更新 |

## 乙級常見用法
### 1. 按鈕換頁
乙級的頁面很多是 `index.php?do=xxx` 這種網址，按鈕被按就換到對應的頁：

```html
<!-- 按鈕本身不會換頁，要靠 onclick 裡的 JS -->
<button onclick="location.href='?do=login'">管理登入</button>
<button onclick="location.href='index.php'">回首頁</button>
```

`onclick="..."` 是直接寫在標籤上的事件，效果跟 [addEventListener('click')](../../notes/03-JavaScript/js-5%2012%2010%20%E9%81%99%E6%8E%A7%E5%99%A8%E6%8F%9B%E9%9B%BB%E8%A6%96%E9%A1%8F%E8%89%B2%20%E7%B6%81%E5%AE%9A%E8%88%87%E9%BB%9E%E6%93%8A%E4%BA%8B%E4%BB%B6.md) 一樣，比較短，乙級很常見。

注意引號：外面用**雙引號**，裡面的網址用**單引號**，不然會打架。

### 2. 刪除前先確認
```html
<button onclick="if (confirm('確定要刪除嗎？')) location.href='api/del.php?id=3'">刪除</button>
```
`confirm()` 按「確定」才會往下跑 `location.href`，按「取消」什麼都不做。

### 3. 送完資料後重新整理
之後學到 AJAX（不換頁就把資料送到 PHP）時，常常送完就寫：

```js
location.reload();   // 重新整理，讓畫面顯示新資料
```

### 4. 讀網址上的參數
```js
// 網址是 index.php?do=news
console.log(location.search);   // ?do=news
```

## 跟 PHP 的轉址比一比
你在 [登入流程](../../notes/04-PHP/php-10%2011%2010%20%E7%99%BB%E5%85%A5%E6%B5%81%E7%A8%8B%20%E8%A1%A8%E5%96%AE%20%E6%AF%94%E5%B0%8D%E5%B8%B3%E5%AF%86%20%E8%BD%89%E5%9D%80.md) 已經用過 PHP 的轉址，兩個都在「換頁」，差在**誰來做**：

| | PHP | JS |
|---|---|---|
| 寫法 | `header('location:user.php');` | `location.href = 'user.php';` |
| 在哪裡跑 | 伺服器 | 瀏覽器 |
| 什麼時候換頁 | PHP 檔一執行就換 | 等使用者**按了按鈕**、或 JS 跑到那一行才換 |
| 常用在 | 登入檢查、表單送出後 | 按鈕換頁、刪除確認、AJAX 送完 |
| 拿網址參數 | `$_GET['do']` | `location.search` |

PHP 的 `header('location:…')` 那個 location，跟 JS 的 `location` 意思一樣，都是「網址」。

## 常見錯誤
- `location.href('?do=admin')` → ❌ href 不是函式，要用 `=`：`location.href = '?do=admin'`
- `onclick="location.href="?do=admin""` → ❌ 雙引號裡面又用雙引號，裡面要改單引號
- `Location.href` → ❌ 小寫 `location`
- 網址打錯 → 換到 404 頁，先在網址列手動打一次確認網址是對的

## 動手練習
1. **F12 看 location**：打開任何網頁，在 Console 打 `location.href`、`location.search` 看結果
2. **做兩頁互相跳**：`a.html` 一顆按鈕跳到 `b.html`，`b.html` 一顆按鈕跳回 `a.html`
3. **比較 href 和 replace**：分別用兩種跳頁，再按瀏覽器的「上一頁」，看哪個回得去
4. **刪除確認**：做一顆按鈕，按下跳出 `confirm`，按確定才跳到 `del.html`

相關：[12/10 DOM 與 BOM](../../notes/03-JavaScript/js-6%2012%2010%20DOM%20%E8%88%87%20BOM%20%E6%8C%89%E6%8C%89%E9%88%95%E9%A1%AF%E7%A4%BA%E8%A6%96%E7%AA%97%E5%A4%A7%E5%B0%8F.md)、[12/10 遙控器換電視顏色](../../notes/03-JavaScript/js-5%2012%2010%20%E9%81%99%E6%8E%A7%E5%99%A8%E6%8F%9B%E9%9B%BB%E8%A6%96%E9%A1%8F%E8%89%B2%20%E7%B6%81%E5%AE%9A%E8%88%87%E9%BB%9E%E6%93%8A%E4%BA%8B%E4%BB%B6.md)、[登入流程](../../notes/04-PHP/php-10%2011%2010%20%E7%99%BB%E5%85%A5%E6%B5%81%E7%A8%8B%20%E8%A1%A8%E5%96%AE%20%E6%AF%94%E5%B0%8D%E5%B8%B3%E5%AF%86%20%E8%BD%89%E5%9D%80.md)、[乙級證照](../../notes/09-%E4%B9%99%E7%B4%9A%E8%AD%89%E7%85%A7)

