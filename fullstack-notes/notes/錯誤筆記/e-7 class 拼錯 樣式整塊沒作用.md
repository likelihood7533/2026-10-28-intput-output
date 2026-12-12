# class 拼錯，樣式整塊沒作用

> 解法：HTML 的 class 和 CSS 的選擇器要一字不差｜2026-12-10

## 症狀
選單的寬高、背景圖、字型全部沒套用。

## 原因
```html
<div class="memu">吉他社</div>   <!-- 錯誤：memu 拼錯 -->
```
```css
.menu { ... }   /* CSS 寫的是 menu */
```
名稱對不上，CSS 找不到這個元素。

## 解法
改成 `class="menu"`。樣式整塊沒作用時，**第一個先檢查拼字**：在 VS Code 選取 class 名稱按 `Ctrl + F`，看 HTML 和 CSS 是不是都找得到。

相關：[第 4～6 步](../../notes/08-%E4%B8%99%E7%B4%9A%E6%9C%9F%E4%B8%AD%E8%80%83/exam-3%20%E7%AC%AC%204%EF%BD%9E6%20%E6%AD%A5%20%E9%A6%96%E9%A0%81%E5%85%A7%E5%AE%B9%20%E9%81%B8%E5%96%AE%20%E6%A0%A1%E9%95%B7%E7%9A%84%E8%A9%B1.md)
