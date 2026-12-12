# 10/28 計算機：表單接 JavaScript

> JavaScript｜進度：半懂｜上課日期：2026-10-28

## 一句話
先用 HTML 做出計算機的表單，再交給 AI 加上 JavaScript：**抓到按鈕被按 → 拿輸入框的值 → 算 → 把結果寫到畫面上**。

上課檔案：`s20261028/` 的 01_calculator（只有畫面）、02_ai（加上 JS）

## 第一步：HTML 畫面
```html
<div class="container-input box">
    <form action="" method="get">
        <p>
            <label for="num1">num1?</label>
            <input type="text" name="num1" id="num1">
        </p>
        <p>
            <label for="num2">num2?</label>
            <input type="text" name="num2" id="num2">
        </p>
        <p>
            <label for="opt">opt?</label>
            <select name="opt" id="opt">
                <option value="+">+</option>
                <option value="-">-</option>
                <option value="*">*</option>
                <option value="/">/</option>
            </select>
        </p>
        <p><input type="submit" value="submit" id="myBtn"></p>
    </form>
</div>
<div class="container-output box"></div>
```
```css
.box {
    width: 50%;
    margin: auto;        /* 盒子置中 */
    margin-top: 20px;
    text-align: center;  /* 字置中 */
}
.container-input  { background-color: lightblue; }
.container-output { background-color: lightpink; height: 40vh; }
```
上面是**輸入區**，下面是**輸出區**。一個 div 同時有 `box` 和 `container-input` 兩個 class，共用的寫在 `.box`。

## 第二步：JavaScript 讓它會算
```js
// 1. 找到表單和輸出區
const form = document.querySelector('.container-input form');
const output = document.querySelector('.container-output');

// 2. 表單被送出時，執行裡面的程式
form.addEventListener('submit', function (e) {
    e.preventDefault();   // 不要真的送出、不要重新整理頁面

    // 3. 拿輸入框的值，轉成數字
    const num1 = Number(document.getElementById('num1').value);
    const num2 = Number(document.getElementById('num2').value);
    const opt = document.getElementById('opt').value;

    // 4. 檢查是不是數字
    if (isNaN(num1) || isNaN(num2)) {
        output.textContent = '請輸入有效的數字';
        return;
    }

    // 5. 看運算符號決定怎麼算
    let result;
    switch (opt) {
        case '+': result = num1 + num2; break;
        case '-': result = num1 - num2; break;
        case '*': result = num1 * num2; break;
        case '/':
            if (num2 === 0) {
                output.textContent = '除數不能為 0';
                return;
            }
            result = num1 / num2;
            break;
    }

    // 6. 把結果寫到輸出區
    output.textContent = `${num1} ${opt} ${num2} = ${result}`;
});
```

## 一行一行看重點
| 程式 | 意思 |
|---|---|
| `document.querySelector('.box')` | 用 CSS 選擇器找到一個元素 |
| `document.getElementById('num1')` | 用 id 找元素 |
| `.value` | 輸入框裡填的值（一定是**文字**） |
| `Number(...)` | 把文字轉成數字。不轉的話 `"1" + "2"` 會變成 `"12"` |
| `addEventListener('submit', ...)` | 監聽「表單送出」這件事 |
| `e.preventDefault()` | 阻止預設動作：不要跳頁 |
| `isNaN(x)` | 是不是「不是數字」 |
| `return` | 到這裡就停，下面不做了 |
| `switch` / `case` / `break` | 看值是什麼就跳去做哪一段，跟 PHP 一樣 |
| `===` | 嚴格相等，值和型別都要一樣 |
| `` `${num1} + ${num2}` `` | 樣板字串：反引號裡用 `${}` 放變數 |
| `.textContent = ...` | 把文字放進元素裡 |

## 跟 PHP 版的差別
| | JavaScript | PHP |
|---|---|---|
| 在哪裡算 | 瀏覽器，不用換頁 | 伺服器，送出後換頁 |
| 拿值 | `document.getElementById('num1').value` | `$_GET['num1']` |

表單的 `name="num1"` 是給 PHP 用的，`id="num1"` 是給 JS 用的，所以兩個都寫。

相關：[JavaScript 變數、函式、事件](../../notes/03-JavaScript/js-1%20JavaScript%20%E8%AE%8A%E6%95%B8%20%E5%87%BD%E5%BC%8F%20%E4%BA%8B%E4%BB%B6.md)・下一個：[購物車小計與打折](../../notes/03-JavaScript/js-3%2011%2005%20%E8%B3%BC%E7%89%A9%E8%BB%8A%E5%B0%8F%E8%A8%88%E8%88%87%E6%89%93%E6%8A%98.md)
