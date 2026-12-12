# 少寫 div：<class="container">

> 解法：開頭標籤一定要有標籤名稱｜2026-12-10

## 症狀
main.html 的文字沒變藍色、沒變標楷體。

## 原因
```html
<class="container">   <!-- 錯誤：少了 div -->
```
瀏覽器不認得這種標籤，頁面上沒有 `.container`，`.container > p` 就選不到文字。

## 解法
```html
<div class="container">
```
開頭 `<div>` 和結尾 `</div>` 要成對。VS Code 點一下開頭標籤，會把對應的結尾標籤框起來，可以用來檢查。

相關：[第 4～6 步](../../notes/08-%E4%B8%99%E7%B4%9A%E6%9C%9F%E4%B8%AD%E8%80%83/exam-3%20%E7%AC%AC%204%EF%BD%9E6%20%E6%AD%A5%20%E9%A6%96%E9%A0%81%E5%85%A7%E5%AE%B9%20%E9%81%B8%E5%96%AE%20%E6%A0%A1%E9%95%B7%E7%9A%84%E8%A9%B1.md)
