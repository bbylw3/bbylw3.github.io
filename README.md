# I/O

Personal site for an interaction designer & creative developer.

**Live → https://ion.ndjp.net/**

One page, no build step: a single self-contained `index.html` (≈216 KB) plus a favicon. The portraits, the grain, the motion — all drawn in the browser at load.

---

## What is on the page

| Section | What it does |
| --- | --- |
| **Hero** | A three-line headline that scrambles through four phrases every 5.2 s, and a portrait cut into vertical slats that ripple like a lenticular print. |
| **Selected work** | Four projects as list rows; hovering shifts the name and draws a hairline. |
| **The ensemble** | The four figures the site is played by, each on its own canvas. |
| **Studio** | What the practice does, in one paragraph and four capabilities. |
| **Notes** | Three writing samples. |
| **Contact** | Address, availability, and the shell of the page. |

## The portraits

Four chrome automatons generated for this site, each one an instrument wearing a face:

| # | Figure | 中文 | Reads as |
| --- | --- | --- | --- |
| 01 | The singer | 歌者 | a speaker for an ear |
| 02 | The meter | 表盘 | a dial for an eye |
| 03 | The horn | 号手 | a trumpet for a throat |
| 04 | The listener | 听者 | rings for a face, no eyes |

Each is painted into a `<canvas>` as a field of vertical slats: the source image is sampled column by column, alpha is keyed from luminance so the black field falls away, and every column frays into three staggered segments of different widths and opacities. The slat pitch tightens below 240 px of canvas width so the small ensemble thumbs stay legible. One `requestAnimationFrame` loop paints all five canvases.

## The sound

“Listen” builds a five-oscillator drone (A1–A3, sines and triangles through a lowpass and a slow LFO) with Web Audio — nothing is streamed or downloaded. The same `AnalyserNode` is read once per frame to drive the slat amplitude, so the portraits breathe with what you hear. Under `prefers-reduced-motion` the motion backs off but the audio still works.

## Bilingual

English is the default and lives in the HTML, so the page reads correctly with JavaScript off. Every translatable node carries a `data-zh` attribute; the EN / 中 toggle swaps `innerHTML` between the two, updates `<html lang>`, `<title>`, the meta description and the Listen label, and remembers the choice in `localStorage`.

`?lang=zh` or `?lang=en` deep-links a language for a single visit without touching the stored preference — useful for sharing the Chinese version. When the URL already carries `lang`, toggling updates it in place.

Chinese is not a text swap — it gets its own typography (`html:lang(zh)`: Noto Sans SC first, no negative tracking, looser leading on display sizes) and its own set of headline phrases, including a CJK scramble pool for the kinetic type.

## Running it

Static, so anything that serves a file will do:

```sh
# open the file directly
start index.html

# or serve it
npx serve .
python -m http.server 8080
```

The only external request is Google Fonts (Inter Tight, Noto Sans SC). Offline, it falls back to the system sans stack.

## Deploy

GitHub Pages, built from `main` — `.nojekyll` keeps Jekyll out of the way and `CNAME` points at the custom domain. Push, wait ~20 s, done.

```sh
git push origin main
```

## Files

```
index.html     the whole site — markup, styles, canvases, audio, i18n
favicon.svg    three-bar mark on a black rounded field
```

---

# 中文

交互设计师 / 创意开发者 I/O 的个人主页。**https://ion.ndjp.net/**

整站只有一个自包含的 `index.html`（约 216 KB）加一个 favicon，没有构建步骤；肖像、颗粒、动效都是页面加载时在浏览器里画出来的。

## 页面结构

- **首屏**：三行巨型标题，每 5.2 秒在四句文案之间「解码」切换；右侧肖像被切成竖向条带，像光栅印片一样起伏。
- **精选作品**：四个项目列表，悬停时名字位移、底线亮起。
- **合奏**：四个人物，各自一块画布。
- **工作室**：一段自述加四项能力。
- **笔记**：三篇写作。
- **联系**：邮箱、档期、页脚。

## 四人物

人物是为这个站点生成的铬金属机械体，每个都是「长着脸的乐器」：歌者（耳朵是一只扬声器）、表盘（眼睛是一个指针盘）、号手（喉咙是一只铜管）、听者（一张没有眼睛的环形脸）。

渲染方式：源图按列采样进 canvas，用亮度做 alpha 键控让黑色背景消失，每一列再错落成三段不同宽度、不同透明度的条带；画布小于 240 px 时自动收紧条带间距，保证小图仍然看得清。五个画布共用一条 `requestAnimationFrame` 循环。

## 声音

「听」按钮用 Web Audio 现场合成五个振荡器的持续音（A1–A3，正弦与三角波，过低通滤波器和慢速 LFO），不加载任何音频文件。同一个 `AnalyserNode` 每帧读一次频谱驱动条带振幅，所以肖像是跟着声音呼吸的。

## 中英双语

英文是默认语言且直接写在 HTML 里，关掉 JS 也能正常阅读。所有可翻译节点带 `data-zh`，右上角的 EN / 中 切换会替换文案，同时同步 `<html lang>`、`<title>`、meta 描述和「听 / 正在听」标签，选择记在 `localStorage`。

`?lang=zh` / `?lang=en` 可以给单次访问指定语言且不覆盖已存的偏好，方便把中文版直接发给别人；如果地址里已经带 `lang`，切换语言时会一并改写它。

中文不是简单的文字替换：它有自己的排版（`html:lang(zh)` 下优先 Noto Sans SC、去掉负字距、标题行高放宽到 1.16–1.24），标题也另有一组中文短句和一套汉字字池用于解码动效。

## 本地预览

```sh
npx serve .
# 或
python -m http.server 8080
```

唯一的对外请求是 Google Fonts（Inter Tight、Noto Sans SC），离线时回退到系统无衬线字体。

## 部署

GitHub Pages 从 `main` 构建，`.nojekyll` 跳过 Jekyll 处理，`CNAME` 指向自定义域名。推上去约 20 秒生效。

## 文件

```
index.html     整站：结构、样式、画布、音频、双语
favicon.svg    黑底圆角 + 三根竖条的品牌标记
```
