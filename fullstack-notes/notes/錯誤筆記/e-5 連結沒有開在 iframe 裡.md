# 連結沒有開在 iframe 裡

> 解法：target 要跟 iframe 的 name 一字不差｜2026-12-08

## 狀況
點吉他社，整個頁面被換掉，沒有出現在右邊框框裡。

## 原因
連結的 `target` 跟 iframe 的 `name` 不一樣。

## 解法
```html
<a href="./guitar_history.html" target="myFrame">吉他社</a>
<iframe src="./main.html" name="myFrame"></iframe>
```
兩邊的名字要一字不差，大小寫也一樣。

## 相反的狀況：框中框
子頁的「回首頁」沒加 `target="_top"`，首頁會在框框裡打開。
