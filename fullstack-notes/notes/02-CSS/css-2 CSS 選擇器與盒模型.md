# CSS 選擇器與盒模型

> CSS｜進度：半懂｜整理日期：2026-12-08

## 一句話
CSS 先用**選擇器**找到元素，再用**屬性: 值**設定它長什麼樣子。

## 基本寫法
```css
選擇器 {
    屬性: 值;
}

h1 {
    color: #4f7cac;
    font-size: 32px;
}
```

## 選擇器
| 寫法 | 選到誰 | HTML |
|---|---|---|
| `p` | 所有 `<p>` | `<p>` |
| `.btn` | class 是 btn 的 | `<a class="btn">` |
| `#header` | id 是 header 的（一頁只能一個） | `<div id="header">` |
| `.card p` | .card 裡面的 p | |
| `*` | 全部，上課的 `index.php` 有用到 | |

## 盒模型
每個元素都是一個盒子，從內到外：

| 層 | 意思 |
|---|---|
| content | 內容 |
| `padding` | 內距：內容到邊框的距離 |
| `border` | 邊框 |
| `margin` | 外距：跟其他盒子的距離 |

```css
.card {
    padding: 16px;
    border: 1px solid #ddd;
    margin: 20px;
    border-radius: 12px;   /* 圓角 */
    box-sizing: border-box; /* 寬度包含 padding 和 border，比較好算 */
}
```

## CSS 寫在哪
1. `<style>` 標籤裡（上課的 `index.php` 就是這樣）
2. 另外一個 `.css` 檔，用 `<link rel="stylesheet" href="style.css">` 載入（正式專案最常用）

相關：[CSS Flex 排版](../../notes/02-CSS/css-1%20CSS%20Flex%20%E6%8E%92%E7%89%88.md)
