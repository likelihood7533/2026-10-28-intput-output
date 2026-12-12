# 做出 3D 互動、電影級動態網站要學什麼

> 3D 與動態網頁｜進度：不懂｜整理日期：2026-12-09

## 一句話
想做出「**3D 互動、電影級動態**」的網站，要在課程的 HTML、CSS、JavaScript 之上，再加三樣東西：**GSAP（動畫**）、**Three.js（3D**）、**React（現成元件**）。你的 3D 美術背景在這條路上是很大的優勢。

整理自網路上分享的「10 個提升設計水準的網站」，加上學習順序。

## 這種網站是怎麼做出來的
到 Awwwards 看得獎網站，你會發現大部分都用了這幾樣技術：

| 效果 | 用什麼做 | 課程有沒有教 |
|---|---|---|
| 版面、文字、圖片 | HTML、CSS | 有 |
| 滑鼠移上去的效果、簡單動畫 | CSS `transition`、`animation` | 有（12/09） |
| 往下捲動時，東西跟著動、飛進來、放大 | JavaScript + **GSAP**（ScrollTrigger） | 沒有，要自己學 |
| 滑順的捲動手感 | **Lenis** 之類的平滑捲動套件 | 沒有 |
| 網頁裡可以轉的 3D 模型、3D 場景 | **Three.js**（WebGL） | 沒有，你的強項 |
| 水波、光暈、扭曲等特殊視覺 | **Shader**（GLSL） | 沒有，最難 |
| 很炫的按鈕、卡片、背景元件 | **React** + Tailwind + Framer Motion | 沒有 |

**所以：課程教的 HTML、CSS、JavaScript 是地基，一定要先穩，這些炫的東西都是蓋在上面的**。

## 學習順序（配合課表）
| 階段 | 時間 | 學什麼 | 做出什麼 |
|---|---|---|---|
| 1 | 現在～12/17 | 期中考，HTML、CSS 練熟 | 校園社團介紹網 |
| 2 | 12/18～1/27 | **JavaScript 打穩**（課堂上就會教） | 課堂作業 |
| 3 | 年假前後 | `<model-viewer>`：把自己的 Blender 模型放上網頁 | 一頁會轉的 3D 作品展示 |
| 4 | 2 月 | **GSAP + ScrollTrigger**：捲動動畫 | 往下捲時模型跟著轉的頁面 |
| 5 | 2～3 月 | **Three.js**：燈光、相機、載入 `.glb`、滑鼠互動 | 可以互動的 3D 場景 |
| 6 | 結訓後 | React、Shader | 作品集網站 |

> **注意**：乙級在 3/16（學科）和 4/7（術科），這條線不要擠掉乙級的練習時間。3D 網頁是長期的路，結訓後繼續走也完全來得及。

## 為什麼 3D 美術在這裡特別吃香
- **會做低模**：網頁 3D 要在手機上跑得動，模型要輕
- **會烘焙貼圖**：高模的細節烘到低模的法線貼圖，是網頁 3D 的標準做法
- **懂燈光、材質、構圖**：Three.js 的燈光和材質觀念跟 Blender 一樣
- **懂關鍵影格**：GSAP 的時間軸動畫跟你在 3D 軟體裡做動畫是同一套想法

很多前端工程師卡在「做不出好看的 3D 素材」，你剛好相反，要補的是程式。

## 10 個網站，分成四類
更多網站（共 26 個、分 8 類）見 [設計資源網站總整理](../../notes/10-3D%20%E8%88%87%E5%8B%95%E6%85%8B%E7%B6%B2%E9%A0%81/web3d-2%20%E8%A8%AD%E8%A8%88%E8%B3%87%E6%BA%90%E7%B6%B2%E7%AB%99%E7%B8%BD%E6%95%B4%E7%90%86%2026%20%E5%80%8B.md)。

### 一、看靈感：先知道好的網站長什麼樣子
| 網站 | 是什麼 | 怎麼用 |
|---|---|---|
| [Awwwards](https://www.awwwards.com/) | 收錄得過國際大獎的網站設計 | 每天看幾個，按 F12 看它用了什麼技術 |
| [Godly](https://godly.website/) | 精選的創意網站設計 | 找版面、配色、字體的靈感 |
| [60fps.design](https://60fps.design/) | 介面動態效果的參考資料 | 研究按鈕、轉場、捲動動畫怎麼動才好看 |

### 二、拿現成元件：直接複製來用
| 網站 | 是什麼 | 要先會什麼 |
|---|---|---|
| [21st.dev](https://21st.dev/) | 可以直接複製使用的介面元件 | React |
| [Aceternity UI](https://ui.aceternity.com/) | 視覺效果很強的動態元件 | React、Tailwind CSS、Framer Motion |
| [Magic UI](https://magicui.design/) | 做登陸頁面用的動態元件 | React、Tailwind CSS |

> **注意**：這三個網站的元件幾乎都是用 **React** 寫的，複製下來不能直接貼進一般的 HTML 檔用。現在先拿來**看效果、找靈感**，等學了 React 再拿來用。

### 三、3D 和特效
| 網站 | 是什麼 | 怎麼用 |
|---|---|---|
| [Three.js](https://threejs.org/) | 在網頁做 3D 的函式庫 | 首頁的 examples 有上百個範例，每個都能看原始碼 |
| [Shadertoy](https://www.shadertoy.com/) | 用 Shader 做的特殊視覺效果 | 先欣賞就好，Shader 是最後才學的 |

### 四、用 AI 做網站
| 網站 | 是什麼 |
|---|---|
| [Scrolltide](https://scrolltide.co/) | 600 多個提示詞加上程式碼，可以用 Claude、Cursor、Lovable 做 3D 互動網站 |
| [Lovable](https://lovable.dev/) | 用文字描述，AI 幫你做出可以用的網站或應用程式 |

## 用 AI 做 3D 網站，要注意什麼
用這些提示詞和 AI 工具，確實可以很快做出很炫的頁面。但跟老師今天示範的一樣：
1. **AI 做出來的東西，你要看得懂**，才改得動。想換成自己的模型、調整動畫節奏，都要動程式
2. **出錯時要會找問題**：3D 網頁常見的問題是模型載不出來、手機上很卡、貼圖不見，這些 AI 不一定一次就修得好
3. **面試會問**：作品集裡的網站，面試官會問「這段是怎麼做的」，答不出來就扣分

所以最好的用法是：**自己先學會基礎 → 用 AI 加速 → 看懂 AI 寫的每一段**。

## 第一步可以先做什麼
期中考後、有空的時候，先試這個：在 Blender 匯出一個 `.glb` 模型，用 `<model-viewer>` 放進網頁。幾行 HTML 就能讓自己的作品在瀏覽器裡轉起來，馬上看到成果。

```html
<!-- 載入 model-viewer（Google 做的 3D 展示元件） -->
<script type="module" src="https://ajax.googleapis.com/ajax/libs/model-viewer/3.5.0/model-viewer.min.js"></script>

<!-- 放一個 3D 模型 -->
<model-viewer
    src="./models/my-model.glb"   
    alt="我的 3D 作品"
    camera-controls               
    auto-rotate                   
    style="width: 100%; height: 500px;">
</model-viewer>
```
| 屬性 | 意思 |
|---|---|
| `src` | 模型檔案的位置，要是 `.glb` 或 `.gltf` |
| `camera-controls` | 可以用滑鼠拖曳旋轉、滾輪縮放 |
| `auto-rotate` | 自己慢慢轉 |

> **注意**：用瀏覽器直接打開 HTML 檔時，模型可能載不出來，要用 VS Code 的 Live Server 或 XAMPP（`http://localhost/`）打開。

之後會在這個科目繼續加：model-viewer 詳細用法、GSAP 捲動動畫、Three.js 入門。

相關：[12/09 animation 與 @keyframes](../../notes/02-CSS/css-19%2012%2009%20animation%20%40keyframes%20%E8%AE%93%E6%96%B9%E5%A1%8A%E7%B9%9E%E4%B8%80%E5%9C%88.md)・[12/09 transform](../../notes/02-CSS/css-17%2012%2009%20transform%20%E7%A7%BB%E5%8B%95%20%E6%97%8B%E8%BD%89%20%E6%94%BE%E5%A4%A7.md)・[JavaScript 變數、函式、事件](../../notes/03-JavaScript/js-1%20JavaScript%20%E8%AE%8A%E6%95%B8%20%E5%87%BD%E5%BC%8F%20%E4%BA%8B%E4%BB%B6.md)
