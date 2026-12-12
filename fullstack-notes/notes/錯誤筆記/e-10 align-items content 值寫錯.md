# align-items: content 值寫錯

> 解法：置中是 center，不是 content｜2026-12-10

## 症狀
選單沒有水平置中。

## 原因
`align-items: content;` 不是正確的值，瀏覽器直接忽略。center（置中）和 content（內容）長得很像，容易打錯。

## 解法
```css
align-items: center;
```
**小技巧**：VS Code 打 `align-items:` 後會跳出選單，用選的不要自己打。F12 裡打錯的屬性會有刪除線和黃色警告。
