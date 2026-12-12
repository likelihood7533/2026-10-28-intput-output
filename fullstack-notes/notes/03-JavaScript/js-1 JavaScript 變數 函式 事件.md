# JavaScript 變數、函式、事件

> JavaScript｜進度：半懂｜整理日期：2026-12-08

## 一句話
概念跟 PHP 很像，主要差在**寫法**。學會一種語言，另一種就快了。

## 跟 PHP 對照
| 概念 | PHP | JavaScript |
|---|---|---|
| 變數 | `$name = "小明";` | `let name = "小明";` |
| 不會變的值 | `const PI = 3.14;` | `const PI = 3.14;` |
| 印出來看 | `echo` / `dd()` | `console.log()`（按 F12 看） |
| 函式 | `function add($a, $b) { return $a + $b; }` | `function add(a, b) { return a + b; }` |
| 箭頭函式 | `fn($x) => $x * 2` | `(x) => x * 2` |
| 字串串接 | `"你好" . $name` | `"你好" + name` 或 `` `你好${name}` `` |
| 陣列 | `[1, 2, 3]` | `[1, 2, 3]` |
| 跑陣列 | `foreach ($arr as $v)` | `arr.forEach(v => ...)` 或 `for (const v of arr)` |
| 在哪裡跑 | 伺服器 | 瀏覽器 |

## 事件：使用者做了什麼，就執行什麼
```html
<button id="btn">按我</button>

<script>
const btn = document.querySelector('#btn');   // 1. 找到按鈕
btn.addEventListener('click', () => {          // 2. 被點的時候
    alert('你按了按鈕！');                       // 3. 做這件事
});
</script>
```

| 常用 | 意思 |
|---|---|
| `document.querySelector('.card')` | 找到一個元素（寫法跟 CSS 選擇器一樣） |
| `addEventListener('click', ...)` | 監聽事件 |
| `element.textContent = '...'` | 改文字 |
| `element.classList.add('active')` | 加 class |
| `confirm('確定要刪除嗎？')` | 跳出確認視窗，投票系統的刪除按鈕常用 |

## 除錯
按 **F12** → Console 分頁，`console.log()` 印出的東西和錯誤訊息都在這裡。

相關：[PHP 函式寫法](../../notes/04-PHP/php-2%20PHP%20%E5%87%BD%E5%BC%8F%E5%AF%AB%E6%B3%95.md)
