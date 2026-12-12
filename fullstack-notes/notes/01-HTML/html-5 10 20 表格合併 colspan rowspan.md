# 10/20 表格合併 colspan、rowspan

> HTML｜進度：半懂｜上課日期：2026-10-20

## 一句話
`colspan` 讓一格**往右**吃掉旁邊的格子，`rowspan` 讓一格**往下**吃掉下面的格子；被吃掉的格子要刪掉。

上課檔案：`s20261020/` 的 01_table、02_homework、03_table

## colspan 和 rowspan
```html
<table>
    <tr>
        <td colspan="2">11</td>   <!-- 佔 2 格寬 -->
        <!-- <td>12</td> 被 11 吃掉了，要刪掉 -->
        <td>13</td>
    </tr>
    <tr>
        <td>21</td>
        <td>22</td>
        <td rowspan="2">23</td>   <!-- 佔 2 格高 -->
    </tr>
    <tr>
        <td>31</td>
        <td>32</td>
        <!-- <td>33</td> 被 23 吃掉了，要刪掉 -->
    </tr>
</table>
```
畫出來長這樣：

| 11（跨兩欄） | ← | 13 |
|---|---|---|
| 21 | 22 | 23（跨兩列） |
| 31 | 32 | ↑ |

| 屬性 | 方向 | 記法 |
|---|---|---|
| `colspan="2"` | 往右合併 2 格 | column 直行，跨好幾個直行 |
| `rowspan="2"` | 往下合併 2 格 | row 橫列，跨好幾個橫列 |

## 老師的做法：先畫滿，再註解
1. 先把每一格都寫出來，編號用「列號＋欄號」：第 2 列第 3 格就是 `23`
2. 決定哪一格要合併，加上 `colspan` 或 `rowspan`
3. 被吃掉的格子**用 `Ctrl + /` 註解掉**，不要直接刪，比較好檢查

**檢查方法**：每一列「實際的格子數 + 被合併吃掉的數量」都要一樣多。

## 作業：10 列 × 6 欄的合併表格
`02_homework.html` 是一張 10 列、每列 6 格的大表格，練習各種合併：
- `<td colspan="5">21</td>`：一格橫跨 5 格
- `<td rowspan="2">31</td>` 加 `<td colspan="3">32</td>`：同一列裡同時有往下和往右
- `<td rowspan="3">83</td>`：往下跨 3 列

做法一樣：先畫滿 60 格，再一格一格合併、註解。

## 表頭和框線
```html
<tr>
    <th>Firstname</th>
    <th>Lastname</th>
</tr>
```
```css
table, th, td {
    border: 1px solid black;
    border-collapse: collapse;   /* 兩條框線合成一條 */
}
```
- `<th>`：表頭格，字會自動變粗、置中
- `border-collapse: collapse`：沒加的話，每格都有自己的框，會變成雙線

## 用 vh 設定高度
```css
td {
    height: 30vh;
}
```
`vh` = viewport height，**畫面高度的百分比**。`30vh` 就是畫面高度的 30%，視窗變大變小會跟著變。

上一堂：[10/14 HTML 骨架](../../notes/01-HTML/html-4%2010%2014%20HTML%20%E9%AA%A8%E6%9E%B6%20%E6%8F%9B%E8%A1%8C%20%E5%B5%8C%E5%85%A5%E5%BD%B1%E7%89%87.md)・同一天：[10/20 表單元件](../../notes/01-HTML/html-6%2010%2020%20%E8%A1%A8%E5%96%AE%E5%85%83%E4%BB%B6%E5%A4%A7%E5%85%A8.md)
