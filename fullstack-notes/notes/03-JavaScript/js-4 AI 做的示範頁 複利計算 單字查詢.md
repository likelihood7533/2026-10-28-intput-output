# AI 做的示範頁：複利計算、單字查詢

> JavaScript｜進度：半懂｜上課日期：2026-10-28

## 一句話
老師示範用 AI 把簡單的表單做成完整的小工具：**財務安全數字**、**定期定額複利**、**單筆投入複利**、**英文單字查詢**。不用全部看懂，看懂架構和公式就好。

上課檔案：`s20261028/` 的 03_rich、04_dca、05_one，`s20261104/04_iframe`

## 共同架構：輸入區 → 按鈕 → 輸出區
四個工具都跟 [計算機](../../notes/03-JavaScript/js-2%2010%2028%20%E8%A8%88%E7%AE%97%E6%A9%9F%20%E8%A1%A8%E5%96%AE%E6%8E%A5%20JavaScript.md) 同一個模式：
```js
form.addEventListener('submit', e => {
    e.preventDefault();          // 不要換頁
    // 1. 拿輸入框的值
    // 2. 檢查有沒有亂打
    // 3. 套公式算
    // 4. 把結果寫到輸出區
});
```
**學到的事**：先自己用 HTML 把畫面和 id 排好，再請 AI 補 JS，AI 比較不會寫錯。

## 1. 財務安全數字
輸入每月的食、衣、住、行、其他支出，算出撐十年生活要多少錢。
```
每月總支出 = 食 + 衣 + 住 + 行 + 其他
財務安全數字 = 每月總支出 × 12 個月 × 10 年
```
```js
const monthly = values.reduce((sum, v) => sum + v.value, 0);   // 五項加總
const yearly = monthly * 12;
const safety = yearly * 10;
```
`reduce` 是「把陣列加總成一個數字」的寫法。

## 2. 定期定額複利
每個月固定投入一筆錢，算 N 年後會變多少。
```
月利率 r = 年化報酬率 ÷ 100 ÷ 12
期數 n = 年數 × 12
到期金額 = 每月投入 × ((1 + r)ⁿ - 1) ÷ r
```
```js
const n = Math.round(years * 12);              // 總期數（月）
const r = rate / 100 / 12;                     // 月利率
const factor = r === 0 ? n : (Math.pow(1 + r, n) - 1) / r;
const total = monthly * factor;
```
- `Math.pow(a, b)`：a 的 b 次方
- `條件 ? A : B`：條件成立用 A，否則用 B（利率 0 時不能除以 0）

## 3. 單筆投入複利
一次投入一筆錢，算 N 年後會變多少。畫面跟定期定額幾乎一模一樣，只差輸入欄位和公式。這個是**一年複利一次**：
```
到期金額 = 本金 × (1 + 年利率)^年數
```
```js
const r = rate / 100;                    // 年利率
const total = principal * Math.pow(1 + r, years);
```
頁面還會算「幾年翻倍」：`Math.log(2) / Math.log(1 + r)`。
**觀察**：兩個檔案只差幾行，這就是「做好一個模板再複製修改」，跟期中考子頁的做法一樣。

## 4. 英文單字查詢（iframe）
輸入英文單字，左右兩個 iframe 同時打開兩個線上字典。
```js
const q = encodeURIComponent(word);   // 把單字轉成網址可以用的格式
const url2 = 'https://en.m.wiktionary.org/wiki/' + q;
document.getElementById('iframe2').src = url2;   // 換掉 iframe 的網址
```
- 改 iframe 的 `src`，窗戶裡就換成新的網頁
- 有些網站不允許被放進別人的 iframe，所以旁邊另外附「新分頁開啟」的連結

這頁也用到還沒教的 CSS：`display: grid`（格線排版）、`@media`（螢幕小於 800px 時改成一欄）、`--bg` 這種 CSS 變數。之後會學到。

上一個：[購物車小計與打折](../../notes/03-JavaScript/js-3%2011%2005%20%E8%B3%BC%E7%89%A9%E8%BB%8A%E5%B0%8F%E8%A8%88%E8%88%87%E6%89%93%E6%8A%98.md)
