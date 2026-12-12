# 12/10 DOM 與 BOM：按按鈕顯示視窗大小

> JavaScript｜進度：半懂｜上課日期：2026-12-10

## 一句話
**DOM 是網頁裡的東西**（標題、按鈕、文字），**BOM 是瀏覽器本身**（視窗大小、網址、上一頁）。JS 透過 `document` 改網頁、透過 `window` 問瀏覽器。

## DOM 和 BOM 差在哪
| | DOM | BOM |
|---|---|---|
| 全名 | Document Object Model | Browser Object Model |
| 管什麼 | **網頁內容**：h1、a、button、span… | **瀏覽器**：視窗大小、網址、歷史紀錄 |
| 從哪裡開始 | `document` | `window` |
| 例子 | `document.querySelector('.tv')` | `window.innerWidth` |
| 比喻 | 電視**節目裡**的東西 | **電視機**本身（螢幕多大、轉到哪台） |

`document` 其實也住在 `window` 裡面（`window.document`），平常省略 `window.` 不寫。

## 第一個檔案：dom.html，看看 document 長什麼樣子
```html
<body>
    <h1>A heading</h1>
    <a href="">Link text</a>

    <script>
        // 把整個網頁（document）印到 Console
        console.log('document', document);
        // console 自己也是一個物件，印出來看看它有哪些功能
        console.log('console', console);
    </script>
</body>
```

**動手看**：按 F12 → Console，點開 `document` 前面的小三角形，會看到 `<html>` → `<head>`、`<body>` → `<h1>`、`<a>`，**一層包一層像樹枝**，這就是 DOM 樹。

點開 `console` 會看到 `log`、`error`、`table`… 都是它的功能，所以才能寫 `console.log()`。

## 第二個檔案：bom.html，按按鈕顯示視窗大小
### 成品
一顆按鈕 `myBtn`，按下去旁邊的 `mySpan` 會變成像 `1280 , 720` 這樣的數字（視窗的寬和高）。

### 完整程式（加註解）
```html
<button type="button" class="myBtn">myBtn</button>
<span class="mySpan">mySpan</span>

<script>
    // 1.bind：抓到按鈕和要顯示文字的地方
    let myBtn = document.querySelector('.myBtn');
    let mySpan = document.querySelector('.mySpan');

    console.log('myBtn', myBtn);    // 檢查有沒有抓到
    console.log('mySpan', mySpan);

    // 2.action：按下 myBtn → mySpan 顯示寬和高
    myBtn.addEventListener('click', function () {
        console.log('myBtn ok');

        // 問瀏覽器：現在視窗多寬、多高？（單位是 px）
        let myWidth = window.innerWidth;
        let myHeight = window.innerHeight;

        // 把兩個數字組成一段文字（反引號寫法，下面解釋）
        let myText = `${myWidth} , ${myHeight}`;

        // 把文字放進 span 裡
        mySpan.innerText = myText;
    });
</script>
```

### 一行一行看懂
| 程式 | 白話 |
|---|---|
| `window.innerWidth` | 瀏覽器視窗裡面能看到的寬度（px） |
| `window.innerHeight` | 能看到的高度（px） |
| `` `${myWidth} , ${myHeight}` `` | 把變數塞進文字裡 |
| `mySpan.innerText = myText` | 把 span 裡的字換成 myText |

## 重點：為什麼量寬高要寫在 click **裡面**？
老師程式裡有一段被註解掉的寫法，是寫在 click **外面**：

```js
// ❌ 寫在外面：打開網頁時量一次就固定了
let myWidth = window.innerWidth;

myBtn.addEventListener('click', function () {
    console.log(myWidth);   // 不管視窗怎麼拉，都是一開始的數字
});
```

```js
// ✅ 寫在裡面：每按一次就重新量一次
myBtn.addEventListener('click', function () {
    let myWidth = window.innerWidth;
    console.log(myWidth);   // 拉小視窗再按，數字會變
});
```

**試試看**：兩種都打一遍，把瀏覽器視窗拉小再按按鈕，就看得出差別。

就像拍照：寫在外面是**打開網頁時拍一張**，之後一直看那張舊照片；寫在裡面是**每次按都重拍**。

## 反引號 `` ` ``：把變數塞進文字
反引號在鍵盤 **Esc 下面**（數字 1 左邊那顆），不是單引號 `'`。

| 語言 | 寫法 | 結果 |
|---|---|---|
| PHP | `"$v1 , $v2"`（雙引號） | 1280 , 720 |
| JS 舊寫法 | `myWidth + ' , ' + myHeight` | 1280 , 720 |
| JS 反引號 | `` `${myWidth} , ${myHeight}` `` | 1280 , 720 |

反引號裡面用 `${ }` 把變數包起來，比用 `+` 一段一段接清楚很多。

## innerText：改元素裡的字
| 寫法 | 意思 |
|---|---|
| `mySpan.innerText = '你好'` | 把 span 裡的字換成「你好」 |
| `mySpan.innerText` | 讀出 span 現在的字 |
| `mySpan.textContent = '你好'` | 差不多的寫法，[JS 筆記](../../notes/03-JavaScript/js-1%20JavaScript%20%E8%AE%8A%E6%95%B8%20%E5%87%BD%E5%BC%8F%20%E4%BA%8B%E4%BB%B6.md) 裡用的是這個 |
| `mySpan.innerHTML = '<b>你好</b>'` | 會把 `<b>` 當成標籤（變粗體），之後會學 |

## 跟上午的遙控器比一比
| | 上午：遙控器 | 下午：量視窗 |
|---|---|---|
| 1.bind | 抓電視、三顆按鈕 | 抓按鈕、span |
| 2.action | 按下 → 換 class 變色 | 按下 → 量寬高、換文字 |
| 改了什麼 | `setAttribute('class', ...)` | `innerText = ...` |
| 用到 BOM 嗎 | 沒有，只改網頁（DOM） | 有，問瀏覽器 `window.innerWidth` |

**步驟完全一樣**：先抓、再說按下去做什麼。差別只在「做什麼」那一段。

## 和 CSS RWD 的關係
[@media](../../notes/02-CSS/css-16%2012%2009%20RWD%20%E9%9F%BF%E6%87%89%E5%BC%8F%20%40media%20%E7%9C%8B%E8%9E%A2%E5%B9%95%E5%AF%AC%E5%BA%A6%E6%8F%9B%E6%A8%A3%E5%BC%8F.md) 用 CSS 判斷「螢幕 768px 以下就換排版」；`window.innerWidth` 是用 JS 拿到同一個數字。按 F12 → Ctrl+Shift+M 切換手機尺寸，再按按鈕，就看得到手機的寬度。

## 常見錯誤
- 反引號打成單引號 `'${myWidth}'` → 畫面直接顯示 `${myWidth}` 這幾個字
- `innerText` 大小寫打錯（T 要大寫）
- `innerWidth` 寫成 `innerwidth` → 拿到 `undefined`
- 量寬高寫在 click 外面 → 拉視窗後數字不會變

## 動手練習
1. **照打兩個檔案**，在 Console 點開 `document` 看 DOM 樹
2. **把寬高寫在 click 外面**，拉視窗後按按鈕，比較兩種寫法
3. **改顯示文字**：變成 `寬 1280px，高 720px`
4. **挑戰**：不用按按鈕，視窗一拉就自動更新（提示：`window.addEventListener('resize', function () { ... });`，`resize` 是視窗大小改變的事件）

相關：[12/10 遙控器換電視顏色](../../notes/03-JavaScript/js-5%2012%2010%20%E9%81%99%E6%8E%A7%E5%99%A8%E6%8F%9B%E9%9B%BB%E8%A6%96%E9%A1%8F%E8%89%B2%20%E7%B6%81%E5%AE%9A%E8%88%87%E9%BB%9E%E6%93%8A%E4%BA%8B%E4%BB%B6.md)、[JavaScript 變數、函式、事件](../../notes/03-JavaScript/js-1%20JavaScript%20%E8%AE%8A%E6%95%B8%20%E5%87%BD%E5%BC%8F%20%E4%BA%8B%E4%BB%B6.md)、[CSS @media](../../notes/02-CSS/css-16%2012%2009%20RWD%20%E9%9F%BF%E6%87%89%E5%BC%8F%20%40media%20%E7%9C%8B%E8%9E%A2%E5%B9%95%E5%AF%AC%E5%BA%A6%E6%8F%9B%E6%A8%A3%E5%BC%8F.md)

