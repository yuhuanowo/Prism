# Prism Themes

**One desktop app, drawn with four UI libraries: [YunUI](https://github.com/YuhuanStudio/YunUI), [shadcn/ui](https://ui.shadcn.com), [HeroUI](https://heroui.com) and [Once UI](https://once-ui.com).**

English · [繁體中文](README.zh-Hant.md)

<table>
<tr><td width="50%" align="center"><picture><source media="(prefers-color-scheme: dark)" srcset="docs/media/themes/yunui-dark.webp" /><img src="docs/media/themes/yunui-light.webp" alt="YunUI" width="100%" /></picture><br /><b>YunUI</b></td><td width="50%" align="center"><picture><source media="(prefers-color-scheme: dark)" srcset="docs/media/themes/shadcn-dark.webp" /><img src="docs/media/themes/shadcn-light.webp" alt="shadcn/ui" width="100%" /></picture><br /><b>shadcn/ui</b></td></tr>
<tr><td width="50%" align="center"><picture><source media="(prefers-color-scheme: dark)" srcset="docs/media/themes/heroui-dark.webp" /><img src="docs/media/themes/heroui-light.webp" alt="HeroUI" width="100%" /></picture><br /><b>HeroUI</b></td><td width="50%" align="center"><picture><source media="(prefers-color-scheme: dark)" srcset="docs/media/themes/once-ui-dark.webp" /><img src="docs/media/themes/once-ui-light.webp" alt="Once UI" width="100%" /></picture><br /><b>Once UI</b></td></tr>
</table>

This is an example of giving a finished app another design system without forking its features. The app is [Prism](https://github.com/NoobBandi/Prism), a desktop AI coding agent. Each theme uses the library's real components, for every page of the app, and can be changed while it runs.

> **Unofficial.** A modified version of Prism, not made or endorsed by its authors. It stays on one version of Prism (`d45c5b7`, just after 0.3.2, December 2026) and doesn't follow each update. To use Prism itself, get it from [its own repository](https://github.com/NoobBandi/Prism).

## Try it

The quick way is in a browser, with scripted replies and no API key. It needs Rust 1.80+ and `git`:

```bash
git clone https://github.com/yuhuanowo/prism-themes.git
cd prism-themes
cargo run -p prism-bridge --bin prism-devserver -- --mock --port 7878 --ui app/ui
```

Open <http://127.0.0.1:7878> and choose a theme in **Settings › Appearance**.

The desktop app also needs Node.js 24+:

```bash
cd app
npm install
npx tauri dev
```

It keeps its data in `~/.prism`, as Prism does; set `PRISM_HOME` to another folder to keep them apart. Its updater is still Prism's: accepting an update puts the official Prism, without these themes, in its place.

## How it works

| Part | Where |
| --- | --- |
| The theme system: what a theme can reach, and how it is loaded | [`app/ui/themes/README.md`](app/ui/themes/README.md) |
| Every named place in the app | [`docs/THEME-HOOKS.md`](docs/THEME-HOOKS.md) |
| The kit: Prism's parts written once, over about fifty small components | [`app/themes/kit`](app/themes/kit/README.md) |
| The themes: which of a library's components each of those is | [`shadcn`](app/themes/shadcn), [`heroui`](app/themes/heroui), [`once-ui`](app/themes/once-ui), [`yunui`](app/themes/yunui/README.md) |
| The check: uses the app in every theme and says what is wrong | [`app/themes/check`](app/themes/check) |

The app tells a theme what a place shows and what can be done there, as data and actions. The theme draws it with its own components. What a theme doesn't draw keeps Prism's look, so a theme can start small.

## Make your own

- **Colours and CSS only:** copy [`docs/examples/theme-starter`](docs/examples/theme-starter) and install the folder in Settings. Nothing to build.
- **A library of React components:** follow [the kit's README](app/themes/kit/README.md). [`shadcn/ui.jsx`](app/themes/shadcn/ui.jsx) is the shortest complete example.

## Check it

```bash
cargo build -p prism-bridge --bin prism-devserver
cd app/themes/check
npm install && npx playwright install webkit
npm run check                  # every theme, in light
npm run check -- --mode dark
```

It goes through 21 stories in each look, from approving a command to editing a note, and fails on controls a theme missed, unreadable text, words cut off and things that jump.

## Credits and license

[GPL-3.0-only](LICENSE), as Prism is.

- **[Prism](https://github.com/NoobBandi/Prism)** by NoobBandi and contributors: the app.
- **[Obsidian Prism](https://github.com/RMvdesi/obsidian-prism) (黑曜棱镜)** by [RMvdesi](https://github.com/RMvdesi): where Prism's interface began.
- The UI libraries keep their own licenses, listed in each theme's `LICENSES.txt` under [`app/ui/themes`](app/ui/themes).

Everything else copied or adapted is in [NOTICE](NOTICE) and [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md). Model and provider logos are trademarks of their owners and only identify the model in use.
