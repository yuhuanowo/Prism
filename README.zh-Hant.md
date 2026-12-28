# Prism Themes

**同一個桌面 app，用四套 UI 函式庫各畫一次：[YunUI](https://github.com/YuhuanStudio/YunUI)、[shadcn/ui](https://ui.shadcn.com)、[HeroUI](https://heroui.com)、[Once UI](https://once-ui.com)。**

[English](README.md) · 繁體中文

<table>
<tr><td width="50%" align="center"><picture><source media="(prefers-color-scheme: dark)" srcset="docs/media/themes/yunui-dark.webp" /><img src="docs/media/themes/yunui-light.webp" alt="YunUI" width="100%" /></picture><br /><b>YunUI</b></td><td width="50%" align="center"><picture><source media="(prefers-color-scheme: dark)" srcset="docs/media/themes/shadcn-dark.webp" /><img src="docs/media/themes/shadcn-light.webp" alt="shadcn/ui" width="100%" /></picture><br /><b>shadcn/ui</b></td></tr>
<tr><td width="50%" align="center"><picture><source media="(prefers-color-scheme: dark)" srcset="docs/media/themes/heroui-dark.webp" /><img src="docs/media/themes/heroui-light.webp" alt="HeroUI" width="100%" /></picture><br /><b>HeroUI</b></td><td width="50%" align="center"><picture><source media="(prefers-color-scheme: dark)" srcset="docs/media/themes/once-ui-dark.webp" /><img src="docs/media/themes/once-ui-light.webp" alt="Once UI" width="100%" /></picture><br /><b>Once UI</b></td></tr>
</table>

這是一個範例：怎麼替一個已經做好的 app 換上另一套設計系統，又不必把功能重寫一份。用的 app 是桌面 AI coding agent [Prism](https://github.com/NoobBandi/Prism)。每個主題都用該函式庫真正的元件畫出 app 的每一頁，執行中就能切換。

> **非官方。** 這是 Prism 的修改版，不是原作者製作，也未經他們背書。它固定在 Prism 的一個版本（`d45c5b7`，0.3.2 之後不久，2026 年 12 月），不會跟著每次更新。想使用 Prism 本身，請到[它的 repository](https://github.com/NoobBandi/Prism)。

## 試試看

最快的方式是在瀏覽器裡看，回覆是預先寫好的，不需要 API 金鑰。需要 Rust 1.80+ 和 `git`：

```bash
git clone https://github.com/yuhuanowo/prism-themes.git
cd prism-themes
cargo run -p prism-bridge --bin prism-devserver -- --mock --port 7878 --ui app/ui
```

打開 <http://127.0.0.1:7878>，在 **設定 › 外觀** 選主題。

桌面版另外需要 Node.js 24+：

```bash
cd app
npm install
npx tauri dev
```

它和 Prism 一樣把資料放在 `~/.prism`；想分開的話，把 `PRISM_HOME` 設成別的資料夾。更新功能仍然是 Prism 的：接受更新後，會換成沒有這些主題的官方 Prism。

## 怎麼做到的

| 部分 | 位置 |
| --- | --- |
| 主題系統：主題能改什麼、怎麼載入 | [`app/ui/themes/README.md`](app/ui/themes/README.md) |
| app 裡每個有名字的位置 | [`docs/THEME-HOOKS.md`](docs/THEME-HOOKS.md) |
| 轉接工具：Prism 的各部分只寫一次，建立在約五十個小元件上 | [`app/themes/kit`](app/themes/kit/README.md) |
| 各主題：那些小元件各對應函式庫的哪個元件 | [`shadcn`](app/themes/shadcn)、[`heroui`](app/themes/heroui)、[`once-ui`](app/themes/once-ui)、[`yunui`](app/themes/yunui/README.md) |
| 檢查工具：在每個主題裡實際操作 app，指出哪裡不對 | [`app/themes/check`](app/themes/check) |

app 把每個位置要顯示什麼、能做什麼，用資料和動作告訴主題，由主題用自己的元件畫出來。主題沒畫的部分會維持 Prism 的樣子，所以可以從一小塊開始做。

## 做自己的主題

- **只改顏色和 CSS：** 複製 [`docs/examples/theme-starter`](docs/examples/theme-starter)，在設定裡安裝那個資料夾，不用建置。
- **接一套 React 元件庫：** 照[轉接工具的說明](app/themes/kit/README.md)做。[`shadcn/ui.jsx`](app/themes/shadcn/ui.jsx) 是最短的完整範例。

## 檢查

```bash
cargo build -p prism-bridge --bin prism-devserver
cd app/themes/check
npm install && npx playwright install webkit
npm run check                  # 所有主題，淺色
npm run check -- --mode dark
```

它會在每種外觀裡走過 21 個情境，從批准指令到編輯筆記；有主題漏掉的控制項、看不清的字、被切掉的字，或會跳動的畫面，就會失敗。

## 致謝與授權

和 Prism 一樣採用 [GPL-3.0-only](LICENSE)。

- **[Prism](https://github.com/NoobBandi/Prism)**，NoobBandi 與貢獻者：這個 app 本身。
- **[Obsidian Prism](https://github.com/RMvdesi/obsidian-prism)（黑曜棱镜）**，[RMvdesi](https://github.com/RMvdesi)：Prism 介面的起點。
- 各 UI 函式庫保留自己的授權，列在 [`app/ui/themes`](app/ui/themes) 各主題的 `LICENSES.txt`。

其他複製或改寫的內容列在 [NOTICE](NOTICE) 和 [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md)。模型與服務商的標誌是其所有者的商標，只用來標示使用中的模型。
