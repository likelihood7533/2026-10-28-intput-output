# PHP 函式寫法

> PHP｜進度：半懂｜整理日期：2026-12-08

上一篇：[01 什麼是函式](../../notes/04-PHP/php-1%20%E4%BB%80%E9%BA%BC%E6%98%AF%E5%87%BD%E5%BC%8F%20function.md)

## 基本寫法
```php
function sayHello() {
    echo "哈囉！";
}
sayHello();   // 哈囉！
```

## 帶參數、有回傳值
```php
function add($a, $b) {
    return $a + $b;
}
echo add(3, 5);   // 8
```
PHP 的變數都以 `$` 開頭，參數也一樣。

## 參數預設值
沒傳這個參數，就用預設值：
```php
function greet($name = "訪客") {
    return "你好，$name";
}
echo greet();        // 你好，訪客
echo greet("小明");  // 你好，小明
```
> 有預設值的參數要放在**後面**。`stars($shape = "正三角形", $size)` 這種寫法在 PHP 8 會跳出 Deprecated 警告。

## 型別宣告（PHP 7 以後）
```php
function multiply(int $a, int $b): int {
    return $a * $b;
}
```

## 匿名函式與箭頭函式
```php
$square = function($x) { return $x * $x; };
echo $square(4);   // 16

$double = fn($x) => $x * 2;   // PHP 7.4+
echo $double(5);   // 10
```

## 內建函式
PHP 已經內建很多函式，直接用：
```php
strlen("hello");      // 5，字串長度
strtoupper("hello");  // HELLO，轉大寫
count([1, 2, 3]);     // 3，陣列有幾個
```

## 要注意：變數範圍
函式裡面**讀不到**外面的變數：
```php
$x = 10;
function test() {
    echo $x;   // 錯誤：$x 未定義
}
```
解法：當參數傳進去，或在函式裡寫 `global $x;` 借用外面的變數（見 [04 資料庫函式 db_connect all dd](../../notes/04-PHP/php-4%20%E8%B3%87%E6%96%99%E5%BA%AB%E5%87%BD%E5%BC%8F%20db_connect%20all%20dd.md)）。

## 函式可以寫在呼叫的下面
同一個檔案裡的 function，不管寫在哪裡都能先用，PHP 會先把它們讀進來。

下一篇：[03 include 與畫星星 stars](../../notes/04-PHP/php-3%20include%20%E8%88%87%E7%95%AB%E6%98%9F%E6%98%9F%20stars.md)

**老師網站對照**：[PHP Lesson 5 自訂函式](https://mackliu.github.io/php-book/2021/09/21/php-lesson-05/)、[Lesson 1 PHP 程式語言基礎](https://mackliu.github.io/php-book/2021/09/19/basic-lesson-01/)
