# include 與畫星星 stars

> PHP｜進度：半懂｜上課日期：2026-12-08

上一篇：[02 PHP 函式寫法](../../notes/04-PHP/php-2%20PHP%20%E5%87%BD%E5%BC%8F%E5%AF%AB%E6%B3%95.md)

## 兩個檔案的關係
- `common.php`：**工具箱**，裡面放 `add`、`stars`、`dd` 三個函式
- `index.php`：**真正顯示的網頁**，把工具箱拿過來用

```php
include "common.php";   // 把工具箱整個貼到這裡
stars(2, 11);           // 畫 11 層直角三角形
stars("正三角形", 11);   // 畫 11 層正三角形
```
分開放的好處：工具箱寫一次，每一頁 `include` 一下就能用。

> 如果同時 include 兩個都有 `dd()` 的檔案，會出現「函式重複定義」的錯誤。

## switch：看值跳去做哪一段
```php
switch ($shape) {
    case 1:
    case "正三角形":
        // 畫正三角形
        break;
    case 2:
    case "直角三角形":
        // 畫直角三角形
        break;
}
```
- 兩個 `case` 疊在一起：傳 `1` 或 `"正三角形"` 都做同一段
- `break`：做完了，離開

## 直角三角形
```php
for ($i = 0; $i < $size; $i++) {      // 外圈：第幾行
    for ($j = 0; $j <= $i; $j++) {    // 內圈：這行印幾顆
        echo "*";
    }
    echo "<br>";
}
```
| `$i` | 內圈跑幾次 | 印出 |
|---|---|---|
| 0 | 1 | `*` |
| 1 | 2 | `**` |
| 2 | 3 | `***` |

**外圈管「第幾行」，內圈管「這行印幾個」**。

## 正三角形：先印空白，再印星星
```php
for ($j = 0; $j < $size - 1 - $i; $j++) { echo "&nbsp;"; }
for ($k = 0; $k < 2 * $i + 1; $k++)     { echo "*"; }
```
`$size = 3` 時：

| `$i` | 空白 `3-1-$i` | 星星 `2*$i+1` | 印出 |
|---|---|---|---|
| 0 | 2 | 1 | `␣␣*` |
| 1 | 1 | 3 | `␣***` |
| 2 | 0 | 5 | `*****` |

- `&nbsp;`：HTML 的空白，一般空白會被網頁縮掉
- CSS 用 `Courier New` 等寬字型，空白跟星星一樣寬，形狀才不會歪

## 動手試
- 把 `11` 改成 `3`、`5`
- 把 `stars(2, 11)` 改成 `stars(1, 11)`
- 把 `echo "*"` 改成 `echo "❤"`

下一篇：[04 資料庫函式 db_connect all dd](../../notes/04-PHP/php-4%20%E8%B3%87%E6%96%99%E5%BA%AB%E5%87%BD%E5%BC%8F%20db_connect%20all%20dd.md)

**老師網站對照**：[Lesson 2 PHP 程式流程控制](https://mackliu.github.io/php-book/2021/09/19/basic-lesson-02/)
