# DESIGN.md 常用風格精選

給 AI coding agent 讀的設計系統文件（`DESIGN.md`）精選集。
從 [VoltAgent/awesome-design-md](https://github.com/VoltAgent/awesome-design-md) 的 74 個風格中，挑出 6 個涵蓋最常見產品情境的版本。

## 什麼是 DESIGN.md

`DESIGN.md` 是 Google Stitch 提出的概念：一份**純文字的設計系統文件，讓 AI agent 讀了就知道你的 UI 該長什麼樣**。

| 檔案 | 誰讀 | 定義什麼 |
| --- | --- | --- |
| `AGENTS.md` / `CLAUDE.md` | 寫程式的 agent | 專案「怎麼建置」 |
| `DESIGN.md` | 生成 UI 的 agent | 專案「長什麼樣、什麼調性」 |

沒有 Figma 匯出、沒有 JSON schema、不需要任何工具鏈。丟進專案根目錄就生效。

每份檔案的結構是 **YAML frontmatter（機器可讀的 token）+ 散文規則**：

```yaml
---
colors:      { primary: "#5e6ad2", canvas: "#010102", surface-1: "#0f1011", ... }
typography:  { display-xl: { fontSize: 80px, fontWeight: 600, letterSpacing: -3.0px }, ... }
components:  { top-nav: { backgroundColor: "{colors.canvas}", height: 56px }, ... }
---
## Overview / Colors / Typography / Layout / Elevation / Components
## Do's and Don'ts / Responsive Behavior / Iteration Guide / Known Gaps
```

（章節依檔案略有出入，不是每份都收齊九節。）

真正讓產出「有品味」的不是色碼，而是後半段的規則，例如 Linear 那份寫著：
「薰衣草藍要吝嗇使用 —— 只用在 logo、主 CTA、focus ring，絕不拿來裝飾」。

## 收錄的風格

| 風格 | 明暗 | 主色 | 適合的情境 |
| --- | --- | --- | --- |
| [`linear.app`](design-md/linear.app/DESIGN.md) | 深色 | `#5e6ad2` 薰衣草藍 | B2B SaaS 產品官網。近純黑底 + 四階表面層級，克制、緊緻、工程感 |
| [`vercel`](design-md/vercel/DESIGN.md) | 淺色 | `#171717` 純黑 | 開發者工具、技術文件。極簡黑白，唯一裝飾是 hero 的彩色 mesh gradient；最中性百搭 |
| [`stripe`](design-md/stripe/DESIGN.md) | 淺色 | `#533afd` 電光靛 | 金融 / 數據產品行銷頁。標誌性漸層天空、300 字重大標題、表格數字用 tabular figures |
| [`notion`](design-md/notion/DESIGN.md) | 淺色 | `#5645d4` 紫 | 內容 / 協作工具。插畫感、粉彩功能卡、四階定價表，親和不冰冷 |
| [`supabase`](design-md/supabase/DESIGN.md) | 淺色 | `#3ecf8e` 翡翠綠 | 開源 / 基礎建設產品。近乎單色的白底黑字，綠色是整頁唯一的色彩事件 |
| [`apple`](design-md/apple/DESIGN.md) | 明暗交替 | `#0066cc` Action Blue | 消費性硬體 / 精品產品頁。滿版攝影、巨大留白、UI 全面退讓給產品 |

挑選原則：一深（Linear）、四淺、一個明暗交替（Apple），涵蓋 開發者工具 / SaaS / 金融 / 內容 / 消費性產品，
且六份都是「規則寫得夠嚴」的版本 —— 約束越多，AI 產出的一致性越高。

## 範例：同一個頁面，六種設計語言

[`examples/software-store-six-styles.html`](examples/software-store-six-styles.html) — 直接用瀏覽器開啟。

一家虛構企業軟體轉售商的銷售頁，六個版本的**文案、結構、產品、價格一字不差**，只有 token 與規則在變。
上方標籤切換（或按 ← → / 1–6），每個版本都附了該設計語言的要點說明。

這是驗證 `DESIGN.md` 有沒有用的最快方式：如果六個版本只是換了顏色，代表規則沒被遵守；
真正生效時，改變的會是**字重、圓角、留白節奏、強調色能出現幾次**。幾個看得出差別的例子：

| 風格 | 同一個 CTA 按鈕 | 同一段大標 |
| --- | --- | --- |
| Linear | 8px 方角，紫色只留給 logo、主 CTA、精選方案 | 字距 -0.0375em，密到接近極限 |
| Vercel | 100px 膠囊，純黑 | 字距 -0.05em，價格改用等寬字 |
| Stripe | 膠囊，靛紫 | **字重 300** — 調到 400 編輯感就塌了 |
| Notion | 8px 方角，紫色 | 字重 600，配深藏青 hero 帶 |
| Supabase | 6px 方角，翡翠綠底 **近黑字** | 字重上限 500 |
| Apple | 膠囊，Action Blue | 全部置中，全站零陰影 |

字體以 Inter + Noto Sans TC 替代專有字體，但字重與大標字距照原文件設定；行高為了中文閱讀略為放寬。

## 範例：用 Notion 風格做的完整銷售首頁

[`examples/software-store-notion.html`](examples/software-store-notion.html) — 直接用瀏覽器開啟。

上面的對照頁是同一個版面換六種風格；這一頁則是只照 [`notion`](design-md/notion/DESIGN.md) 一份規範，從頭設計的首頁。
首屏可以挑軟體、調整人數、切換月繳或年繳，帳單會即時計算。

品牌、軟體、價格與服務條件皆為虛構。字體以 Inter + Noto Sans TC 替代 Notion Sans。

## 怎麼用

**1. 複製一份到專案根目錄**

```bash
cp design-md/linear.app/DESIGN.md ~/my-project/DESIGN.md
```

**2. 叫 agent 讀它**

```
請依照專案根目錄的 DESIGN.md，做一個 SaaS 產品的 landing page
（hero + 功能區塊 + 定價表）。
嚴格遵守裡面的 color tokens、字級階層與 Do's and Don'ts 章節。
```

Claude Code、Cursor、Google Stitch 都吃這套。

**3.（選用）讓它每次自動生效**

在專案的 `CLAUDE.md` 或 `AGENTS.md` 加一行：

```md
所有 UI 相關工作，一律先讀 `DESIGN.md` 並嚴格遵守其中的 token 與規則。
```

## 改成你自己的品牌

最省力的用法：**保留散文規則，只換 frontmatter 的色票與字體**。
等於借用這些網站的「結構嚴謹度」，套上自己的品牌色。

```yaml
colors:
  primary: "#5e6ad2"   # ← 換成你的品牌色
  canvas:  "#010102"   # ← 換成你的底色
```

改完可以用官方 linter 檢查格式：

```bash
npx @google/design.md lint DESIGN.md
```

## 已知限制

- **字體多半是專有的**（Linear Display、SF Pro、Söhne…）。多數檔案有
  `Note on Font Substitutes` 段落給開源替代方案（Notion 則直接寫在
  `Font Family` 裡），但視覺仍會有落差。
- **這是風格參考，不是品牌授權。** 這些檔案記錄的是公開可見的 CSS 值；
  用來做內部原型沒問題，做出一個看起來像某品牌官網的商業產品是另一回事。
  上游檔案的 `description` 刻意寫成 "Stripi"、"Supabaze" 這類變形拼法，
  就是在強調它們是 *inspired interpretation* 而非官方文件。
- **完整度不一致。** `linear.app`、`notion`、`apple` 結尾有 `Known Gaps`
  章節，誠實列出沒觀察到的部分（表單錯誤狀態、淺色模式等），值得先看一眼；
  另外三份沒有這節。`vercel` 也缺 `Responsive Behavior` 與 `Iteration Guide`，
  響應式行為要自己補。

## 來源與授權

- 上游：[VoltAgent/awesome-design-md](https://github.com/VoltAgent/awesome-design-md) @ `8147538`
- 授權：MIT（見 [LICENSE](LICENSE)，Copyright (c) 2026 VoltAgent）
- 完整的 74 個風格、以及淺／深色 `preview.html` 預覽，見上游 repo 與 [getdesign.md](https://getdesign.md)
- 想更新這份精選：`git clone --depth 1 https://github.com/VoltAgent/awesome-design-md` 後複製對應資料夾即可
