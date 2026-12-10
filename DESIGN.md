---
version: 1.0
name: Lumory
description: Lumory 客製 3D 列印透光浮雕夜燈的設計規範。暖奶油紙色底、咖啡色文字與按鈕，畫面上唯一明亮的顏色是燈光本身。網站安靜、精確、有自信；IG 貼文溫暖、有陪伴感，靠開燈的產品照撐畫面。

colors:
  # 網站（淺色，固定，不跟裝置深色模式）
  canvas: "#fbf6ee"        # 頁面底色：暖奶油紙
  panel: "#f3eadc"         # 卡片、區塊
  hairline: "#e6d9c5"      # 細線、未選取的框
  ink: "#3b2a1d"           # 主要文字、選取框
  mute: "#8a7560"          # 次要文字、說明
  primary: "#4a3324"       # 主按鈕（深咖啡）
  on-primary: "#fff8ee"    # 主按鈕上的字
  ok: "#2f7a4a"
  warn: "#9a5b00"
  # IG 淺色版次要文字
  cocoa: "#6b5440"         # 副標、圖說
  arrow: "#8a6a48"         # 箭頭、圖示線條
  # 燈光（全系統唯一的亮色）
  light-warm: "#ffdcb0"    # 暖白 3000K
  light-cool: "#e8f0ff"    # 冷白 6000K
  halo: "#ffd9a8"          # 發光暈
  glow-orange: "#ffaa50"   # IG 深色版燈後方的暖光
  # 金色漸層（只用在 IG 深色版大標）
  gold-1: "#fff8e1"
  gold-2: "#ffe08a"
  gold-3: "#f2b544"
  # IG 深色版文字
  dark-label: "#e8c896"    # 規格欄位名稱
  dark-value: "#fff6e8"    # 規格內容、頁尾
  dark-sub: "#ffecc8"      # 副標
  dark-rule: "#785f46"     # 分隔線
  # 3D 預覽舞台
  stage-1: "#3b3b41"
  stage-2: "#1b1b1f"
  stage-3: "#0d0d0f"
  # 底座
  base-white: "#efefec"
  base-black: "#232325"

typography:
  # 網站：Inter 管數字與英文，Noto Sans TC 管中文
  web-family: 'Inter, "Noto Sans TC", "PingFang TC", "Microsoft JhengHei", system-ui, sans-serif'
  web-h1:     { fontSize: "clamp(26px,3vw,34px)", fontWeight: 700, lineHeight: 1.1, letterSpacing: "-0.02em" }
  web-h2:     { fontSize: 18px, fontWeight: 700, lineHeight: 1.3 }
  web-brand:  { fontSize: 17px, fontWeight: 700, letterSpacing: "-0.01em" }
  web-body:   { fontSize: 16px, fontWeight: 400, lineHeight: 1.55 }
  web-label:  { fontSize: 14px, fontWeight: 600 }
  web-small:  { fontSize: 13px, fontWeight: 400 }
  web-number: { fontVariantNumeric: tabular-nums, fontWeight: 600 }
  # IG（1440×1800 畫布上的像素值），字體 Noto Sans TC 可變字重
  ig-eyebrow-latin: { text: "LUMORY", fontSize: 38px, fontWeight: 700, letterSpacing: 12px }
  ig-eyebrow-cjk:   { fontSize: 38px, fontWeight: 500, letterSpacing: 4px }
  ig-title:         { fontSize: "90–150px（依字數縮放，寬度 ≤ 1120px）", fontWeight: 800, letterSpacing: "0.08em" }
  ig-caption:       { fontSize: 38–40px, fontWeight: 500–700 }
  ig-spec-label:    { fontSize: 34px, fontWeight: 500 }
  ig-spec-value:    { fontSize: 44px, fontWeight: 700 }
  ig-footer-dm:     { text: "DM", fontSize: 42px, fontWeight: 800, letterSpacing: 2px }
  ig-footer-cjk:    { text: "立即訂製", fontSize: 40px, fontWeight: 400, letterSpacing: 6px }

rounded:
  pill: 999px      # 按鈕、選項膠囊、控制列
  card: 18px       # 大卡片、3D 舞台
  tile: 14px       # 選項格、繪圖區、內框
  thumb: 12px      # 照片縮圖
  image: 8px       # 摘要圖
  tag: 6px         # 小標籤

spacing:
  page-x: "max(4vw, 16px)"
  card-padding: "clamp(16px, 2.4vw, 28px)"
  gap-grid: 20px
  gap-group: 22px
  gap-chip: 8–10px
  touch-min: 44px
  max-width: 1240px
---

# Lumory DESIGN.md

## Overview

Lumory 賣的是**客製 3D 列印透光浮雕夜燈**：客人上傳照片，做成一圈浮雕燈罩，開燈後照片才浮現。2 顆 AA 電池供電，無線不插電。

設計只有一個核心想法：**整個畫面是安靜的暖紙色，唯一會發亮的是燈。**
- 網站語氣：正式的訂製店，安靜、精確、有自信。像一張工單：編號步驟、尺寸圖、展開的燈罩條，最後把燈放在深色展示架上開燈。
- IG 語氣：溫暖、陪伴、居家。畫面靠「開燈的產品照」撐住，文字少而大。
- 兩邊共用同一組顏色、同一種中文字體、同一句行動呼籲「DM 立即訂製」。

## Colors

### 品牌底色
- `{colors.canvas}` #fbf6ee 是頁面底色。**不要用純白當底**，純白會破壞暖紙的感覺。
- `{colors.panel}` #f3eadc 用在卡片和區塊，比底色深一階，靠色差分層、不靠陰影。
- `{colors.hairline}` #e6d9c5 用在細線和未選取的框。

### 文字與按鈕
- `{colors.ink}` #3b2a1d 深咖啡是主要文字。**不用純黑**。
- `{colors.mute}` #8a7560 是說明文字。
- `{colors.primary}` #4a3324 是唯一的主按鈕顏色，字用 `{colors.on-primary}`。

### 燈光色（全系統唯一的亮色）
- 暖白 `{colors.light-warm}` #ffdcb0（3000K），冷白 `{colors.light-cool}` #e8f0ff（6000K）。
- 發光暈 `{colors.halo}`、暖光 `{colors.glow-orange}` 只出現在燈的周圍。
- 金色漸層 `{colors.gold-1}` → `{colors.gold-3}` 只用在 IG 深色版的大標題，帶一層暖色外光。

### 深色區
- 3D 預覽舞台用徑向漸層 `{colors.stage-1}` → `{colors.stage-2}` → `{colors.stage-3}`，模擬晚上關燈的房間，燈才看得出亮。
- 網站其他地方固定淺色，不跟裝置的深色模式切換。

## Typography

### 字體
- 中文：**Noto Sans TC**。網站從 Google Fonts 載入 400 / 500 / 700；IG 圖用可變字重版本。
- 英文與數字：**Inter**（網站）。數字一律用 `tabular-nums`，尺寸、數量對齊才整齊。

### 中文排版原則（最容易出錯的地方）
1. **大標字重用 800，不用 900。** 900 的中文會糊成一塊、像招牌。
2. **中文大標字距約 0.08em。** 太緊會擠，太鬆會散。
3. **英文和中文分開排。** 同一行裡「LUMORY」字距寬（12px），中文字距窄（4px），各自設定，不要套同一個值。
4. **大標不要寫滿整個寬度。** IG 標題寬度上限 1120px（畫布 1440px），字多就縮字級（150px → 最小 90px），不要硬撐。
5. **標題裡不要用「・」。** 中間點在中文大字裡會留下很大的空隙，換一句話寫。
6. 網站標題用 `text-wrap: balance`，避免最後一行只剩一兩個字。

### 層級（網站）
| 用途 | 大小 | 字重 |
|---|---|---|
| 頁首標題 h1 | clamp(26px, 3vw, 34px) | 700，字距 -0.02em |
| 區塊標題 | 18px | 700 |
| 內文 | 16px / 行高 1.55 | 400 |
| 欄位名稱 | 14px | 600 |
| 說明、圖說 | 13–14px | 400，`{colors.mute}` |

## Layout

### 網站
- 內容最寬 1240px，左右留 `max(4vw, 16px)`。
- 電腦：上方是步驟條，每一步一張大卡片，分左右兩欄（設定 ｜ 預覽）。
- 手機：上下堆疊，**預覽放最上面**，客人先看到燈。
- 所有可以點的東西高度至少 **44px**。
- 步驟條：①款式與尺寸 → ②上傳照片 → ③排列與裁切 → ④3D 預覽與確認。
- 產品範圍（文案和示意圖要跟著這些數字）：圓筒直徑 9–17 cm；長方體寬、深 8–17 cm（底座要放得下 2 顆 AA 電池）；燈罩厚度依照片明暗在 0.6–3.0 mm 之間。

### IG 貼文
- 尺寸 **1440 × 1800（4:5）**，一組 3 張輪播。
- 固定版位：
  - 上方 y≈236：副標「LUMORY ＋ 款式名」（例如「LUMORY 寵物款」）
  - 副標下方：一句大標
  - 中間：產品照或圖解
  - 下方 y≈1688：頁尾「DM 立即訂製」
- 三張的分工：
  1. **主視覺**：深色背景、燈開著、金色大標。例：「想放哪裡就放哪裡」
  2. **照片對照**：奶油底，左邊拍立得「你的照片」→ 箭頭「做成 3D 浮雕」→ 右邊開燈成品「開燈就亮」。例：「一張照片就能做」
  3. **規格**：深色模糊背景、燈的去背、規格列表。例：「每晚陪伴你」

## Elevation & Depth
- 網站幾乎不用陰影，靠 `{colors.canvas}` / `{colors.panel}` 的色差和 1px 細線分層。
- 允許的陰影只有：彈出視窗 `0 20px 60px rgba(0,0,0,.25)`、手機底部固定列 `0 -6px 24px rgba(0,0,0,.08)`、滑桿把手 `0 1px 3px rgba(0,0,0,.2)`。
- 3D 舞台上的控制列用半透明深色毛玻璃：`rgba(18,18,20,.66)` ＋ `blur(12px)`。
- IG 的去背產品用**貼緊產品的圓角遮罩**加暖色外光，不要留方形光暈。

## Shapes
- 按鈕、選項、控制列：全圓角膠囊 `{rounded.pill}`。
- 卡片、3D 舞台：`{rounded.card}` 18px。
- 選項格、繪圖區：`{rounded.tile}` 14px。
- 照片縮圖：`{rounded.thumb}` 12px，比例 4:5。
- 品牌圖示：細線條的燈罩圖形（梯形燈罩 ＋ 底座 ＋ 一道弧線），線寬 1.6，跟著文字顏色。

## Components

### 按鈕
- 主按鈕：`{colors.primary}` 底、`{colors.on-primary}` 字、高 46px、膠囊、字重 600。一個畫面只放一顆。
- 次按鈕：透明底（`{colors.canvas}`）、1.5px `{colors.hairline}` 框、高 42px。
- 選取狀態：框變 `{colors.ink}` ＋ 內側 1px 描邊，字變粗；不換底色。

### 選項（款式、尺寸、底座、燈光）
- 膠囊或方格，未選是細框，選了是深咖啡框。
- 底座顏色用小圓點示意：白 `{colors.base-white}`、黑 `{colors.base-black}`。
- 燈光色按鈕直接用燈光色當底。

### 尺寸示意圖
- 立體畫出燈罩和底座，標出燈罩高、總高（虛線）、寬或直徑，方形另外標深度。
- 旁邊放一支虛線手機（7 × 15 cm）當比例參考。
- 燈罩用目前選的燈光色漸層上色。

### 3D 開燈預覽
- 深色舞台 ＋ 底部毛玻璃控制列（開關燈、暖白／冷白）。
- 開燈時燈後面加一層 `{colors.halo}` 光暈（`mix-blend-mode: screen`）。

### 摘要（下單前）
- 左欄名稱用 `{colors.mute}`、右欄數值靠右。
- 客人版**只顯示售價**，價格那一行上方加細線、字重 700、20px。

## Voice & Copy（文字規則）

文字是 Lumory 最重要的部分，規則如下：

### 語氣
- 短、暖、口語，像朋友推薦，不像廣告。
- 一句話講一件事。大標最好 4–8 個字。
- 講「客人得到什麼」，不講技術。說「一張照片就能做」，不說「高精度 3D 浮雕建模」。

### 寫過、確認可以用的句子
- 想放哪裡就放哪裡
- 一張照片就能做
- 每晚陪伴你
- 每晚都有牠陪你
- 你的照片 → 做成 3D 浮雕 → 開燈就亮
- 尺寸、款式、燈光顏色都能選
- 線上先看 3D，滿意再下單

### 行動呼籲
- 固定寫「**DM 立即訂製**」。「DM」用英文粗體，「立即訂製」用細一點的中文。

### 規格寫法（IG 第三張）
| 欄位 | 範例 |
|---|---|
| 尺寸 | 直徑 11 × 高 13 cm |
| 照片 | 環繞一圈，頂部可再放一張 |
| 燈光 | 暖白 / 冷白 |
| 電源 | 2 顆 AA 電池，無線不插電 |
| 預覽 | 線上先看 3D，滿意再下單 |

## Photography & Imagery
- 主角永遠是**開著燈的燈**，最好是晚上、居家場景（床頭、書桌、客廳）。
- 燈光是畫面裡最亮的地方，周圍偏暗、偏暖。
- 產品是電池款，**畫面裡不能出現電線或插頭**。
- 用 AI 產生的畫面不放名人臉、真實藝術家作品或其他品牌 logo。
- 客人的照片未經同意不公開；示範一律用自己的照片或範例照片。
- AI 圖如果有瑕疵，重新產生，不要用看得出來的修補。

## Do's and Don'ts

### Do
- 底色用暖奶油 `{colors.canvas}`，文字用深咖啡 `{colors.ink}`。
- 讓燈光成為畫面裡唯一的亮色。
- 中文大標用字重 800、字距 0.08em，英文和中文分開設定字距。
- IG 每張都有固定的副標、大標、頁尾三段結構。
- 手機版預覽放最上面，點擊區至少 44px。
- 數字用 tabular-nums 對齊。

### Don't
- **IG 貼文不放售價**（網站客人版可以顯示售價）。
- 客人看得到的地方不出現成本、毛利、STL 等賣家資訊。
- 不用純白底、不用純黑字。
- 不在按鈕或裝飾上用燈光色或金色；金色只給 IG 深色版大標。
- 中文大標不用字重 900、不用「・」、不寫滿整個寬度。
- 不加硬邊或很重的陰影。
- 畫面不出現電線。
- 寵物款文案避免讓人聯想到寵物過世（例如「把牠留在光裡」），要寫「陪伴」而不是「懷念」。
