<div align="center">

# 💎 Obsidian Features

**A hands-on tour of everything Obsidian's Markdown can do — formatting, links, embeds, callouts, diagrams, math, and more.**

[![Obsidian](https://img.shields.io/badge/Obsidian-7C3AED?style=for-the-badge&logo=obsidian&logoColor=white)](https://obsidian.md)
[![Markdown](https://img.shields.io/badge/Markdown-000000?style=for-the-badge&logo=markdown&logoColor=white)](https://daringfireball.net/projects/markdown/)
[![GitHub stars](https://img.shields.io/github/stars/glukkluk/Obsidian_features?style=for-the-badge)](https://github.com/glukkluk/Obsidian_features/stargazers)
[![AI-assisted](https://img.shields.io/badge/Created%20with-AI%20assistance-0EA5E9?style=for-the-badge&logo=openai&logoColor=white)](https://obsidian.md)

</div>

> [!TIP]
> **Best experienced in [Obsidian](https://obsidian.md).** Clone this repo, open it as a vault, and explore [`Obsidian_features.md`](Obsidian_features.md) — every feature below is live, clickable, and editable. On GitHub you still get the full tour; you just miss the graph view magic. ✨

---

## 📖 About

This repository is a living showcase of [Obsidian](https://obsidian.md/)'s capabilities when working with **Markdown** files. Instead of a dry list of syntax rules, each feature is demonstrated _in action_ inside a real note — so you can see exactly how it renders, then peek at the source to learn how it was written.

> [!NOTE]
> This repo was _partially_ created by **AI** — the demos were generated, then hand-tuned and verified in Obsidian.

---

## 🗂️ What's inside

The main note, [`Obsidian_features.md`](Obsidian_features.md), is organized into ten sections:

|  #  | Section                                                             | Highlights                                               |
| :-: | ------------------------------------------------------------------- | -------------------------------------------------------- |
|  1  | [Basic formatting](Obsidian_features.md#1-basic-formatting)         | Headings, text styles, highlights, quotes, HTML, escapes |
|  2  | [Lists and tasks](Obsidian_features.md#2-lists-and-tasks)           | Nested lists, task lists, 20+ custom task symbols        |
|  3  | [Code](Obsidian_features.md#3-code)                                 | Syntax highlighting in 6+ languages, nested code blocks  |
|  4  | [Links](Obsidian_features.md#4-links)                               | Wikilinks, heading & block links, external URIs          |
|  5  | [Embeds](Obsidian_features.md#5-embeds)                             | Notes, headings, blocks, images, PDFs, search results    |
|  6  | [Callouts](Obsidian_features.md#6-callouts)                         | 30+ built-in types, custom titles, foldable & nested     |
|  7  | [Tables and structure](Obsidian_features.md#7-tables-and-structure) | Alignment, rich formatting in cells, footnotes, comments |
|  8  | [Metadata and tags](Obsidian_features.md#8-metadata-and-tags)       | YAML properties, aliases, nested tags                    |
|  9  | [Diagrams and math](Obsidian_features.md#9-diagrams-and-math)       | 8 Mermaid diagram types, LaTeX inline & block math       |
| 10  | [Additional](Obsidian_features.md#10-additional)                    | Canvas, Bases, backlinks, graph view, outgoing links     |

Supporting demo files:

- [`Embed_note.md`](Embed_note.md) — target for embeds, heading links, and block references
- [`Test Canvas.canvas`](Test%20Canvas.canvas) — an [Obsidian Canvas](https://help.obsidian.md/Plugins/Canvas) with grouped nodes and edges
- [`Test Base.base`](Test%20Base.base) — an [Obsidian Bases](https://help.obsidian.md/bases) table/cards view over the vault
- `image.jpg`, `sample.pdf` — media embed examples

---

## 🚀 Get started

1. **Clone or download** this repository:

   ```bash
   git clone https://github.com/glukkluk/Obsidian_features.git
   ```

2. **Open it as a vault** in [Obsidian](https://obsidian.md): _Open folder as vault_ → select the cloned folder.

3. **Open [`Obsidian_features.md`](Obsidian_features.md)** and start clicking around — follow links, expand callouts, toggle tasks, and check the graph view (`Ctrl/Cmd + G`).

> [!IMPORTANT]
> Some features (wikilinks, embeds, callouts, Canvas, Bases) only shine inside Obsidian. On GitHub they degrade gracefully to plain Markdown — still readable, just less alive.

---

## ✨ A taste of what's inside

### Callouts

> [!TIP]
> Callouts support **bold**, _italic_, `code`, lists, tables — even nested callouts and foldable sections. This very README uses GitHub-compatible callouts that render in both GitHub and Obsidian.

### Diagrams

```mermaid
graph TD
    A[Start] --> B{Decision}
    B -->|Yes| C[Result 1]
    B -->|No| D[Result 2]
    C --> E[End]
    D --> E
```

### Math

Inline math like $e^{2i\pi} = 1$ and block equations:

$$
\int_{-\infty}^{\infty} e^{-x^2}\,dx = \sqrt{\pi}
$$

### Tasks

- [x] Read the showcase note
- [ ] Try every custom task symbol
- [ ] Break something in the graph view

---

## 🌳 Repository structure

```
Obsidian_features/
├── Obsidian_features.md   ← the main showcase note (10 sections)
├── Embed_note.md          ← embed / link / block-reference target
├── Test Canvas.canvas     ← Obsidian Canvas demo
├── Test Base.base         ← Obsidian Bases demo
├── image.jpg              ← image embed demo
├── sample.pdf             ← PDF embed demo
└── README.md              ← you are here
```

---

## 🤝 Contributing

Found a feature Obsidian supports that isn't demonstrated yet? Open an issue or a pull request — new demos are welcome. Keep examples minimal, visual, and _live_ (rendered, not just described).

---

<div align="center">

**Built with [Obsidian](https://obsidian.md) · Partially created by AI**

[⬆ Back to top](#-obsidian-features)

</div>
