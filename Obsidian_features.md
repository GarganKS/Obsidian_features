---
text: just text
aliases:
  - Obsidian Features
  - Style Example
tags:
  - tag
list:
  - list item
  - list item
number: 1
checkbox: true
date: 2026-12-07
datetime: 2026-12-07T12:00
links:
  - "[[Embed_note]]"
  - "[[Obsidian_features]]"
---
# Obsidian features

This file was *partially* created by **AI**

- - - 

[[#1. Basic formatting]] · [[#2. Lists and tasks]] · [[#3. Code]] · [[#4. Links]] · [[#5. Embeds]] · [[#6. Callouts]] · [[#7. Tables and structure]] · [[#8. Metadata and tags]] · [[#9. Diagrams and math]] · [[#10. Additional]]

---

## 1. Basic formatting

### Paragraphs

This is the first paragraph.

This is the second paragraph.

Multiple          adjacent          spaces and

multiple newlines collapse.

Multiple&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;preserved&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;spaces
<br>
<br>
and forced new lines.

A very, very, very, very, very, very, very, very, very, very, very, very, very, very, very, very, very, very, very long line (checking for line breaks)

### Heading levels

# Heading 1

## Heading 2

### Heading 3

#### Heading 4

##### Heading 5

###### Heading 6

### Text styles

**Bold text** and __bold with underscores__

*Italic text* and _italic with underscores_

***Bold and italic text*** and ___bold and italic with underscores___

**Bold text and _nested italic_ text**

~~Strikethrough text~~

==Highlighted text==

==🔴Highlighting text in different colors==

==🟠Highlighting text in different colors==

==🟡Highlighting text in different colors==

==🟢Highlighting text in different colors==

==🔵Highlighting text in different colors==

==🟣Highlighting text in different colors==

Inline `code` and inline ``code with a backtick ` inside``

### Quotes

> Human beings face ever more complex and urgent problems, and their effectiveness in dealing with these problems is a matter that is critical to the stability and continued progress of society.
>
> — Doug Engelbart, 1961

> Level 1
>> Level 2
>>> Level 3

### Horizontal rules

***

---

___

* * *

### Escaped characters

\*Not italic\*
\_Not italic\_
\# Not a heading
\[Not a link\]
\`Not code\`
\~\~Not strikethrough\~\~
\==Not highlighted\==

### HTML

H<sub>2</sub>O · E = mc<sup>2</sup> · <kbd>Ctrl</kbd> + <kbd>P</kbd> · <mark>Marked text</mark> · <u>Underlined text</u> · <small>Small text</small> · <abbr title="HyperText Markup Language">HTML</abbr>

<details>
<summary>Expandable HTML details</summary>

<span>Hidden content inside details.</span>

</details>

<div style="padding: 8px; border: 1px solid gray; border-radius: 6px;">Styled HTML block</div>

---

## 2. Lists and tasks

### Unordered lists

- Item with a hyphen
* Item with an asterisk
+ Item with a plus

### Ordered lists

1. First item
2. Second item
3. Third item

### Nested lists

1. First item
   2. Ordered nested item
   3. Another ordered nested item
4. Second item
   - Unordered nested item
     - Deeper nested item
       - Deepest nested item

### Task lists

- [x] Completed task
- [ ] Incomplete task
- [x] Completed task with **bold** and [[Embed_note|a link]]
  - [ ] Nested incomplete task
  - [x] Nested completed task

### Custom task symbols

- [ ] Incomplete
- [x] Complete
- [/] In progress
- [-] Cancelled
- [>] Rescheduled
- [<] Scheduled
- [?] Question
- [!] Important
- [*] Star
- ["] Quote
- [l] Location
- [b] Bookmark
- [i] Information
- [S] Savings
- [I] Idea
- [p] Pros
- [c] Cons
- [f] Fire
- [k] Key
- [w] Win
- [u] Up
- [d] Down

---

## 3. Code

### Plain block

```
cd ~/Desktop
ls -la
```

### Indented block

    cd ~/Desktop
    echo "indented code block"

### Syntax highlighting

```js
function fancyAlert(arg) {
  if (arg) {
    console.log(`Alert: ${arg}`);
  }
}
```

```python
def greet(name: str) -> str:
    return f"Hello, {name}!"

print(greet("Obsidian"))
```

```json
{
  "name": "obsidian",
  "tags": ["notes", "markdown"],
  "version": 1,
  "active": true
}
```

```bash
#!/bin/bash
for file in *.md; do
  echo "$file"
done
```

```css
.feature-test h1 {
  color: #7c3aed;
  font-weight: 700;
}
```

```yaml
title: Example
list:
  - one
  - two
```

````
```
A code block that contains a code block
```
````

---

## 4. Links

### External links

[Obsidian Help](https://help.obsidian.md)

<https://obsidian.md>

[Obsidian URI](obsidian://open?vault=MainVault&file=Note.md)

[URL with escaped spaces](obsidian://open?vault=MainVault&file=My%20Note.md)

[URL with angle brackets](<obsidian://open?vault=MainVault&file=My Note.md>)

### Internal links

[[Embed_note]]

[[Embed_note|Link]]

[[Embed_note#Section A]]

[[Embed_note#Section A|Link to a heading with an alias]]

[[Embed_note#^block-id]]

[[#Heading levels]]

[[#^main-block]]

[[Nonexistent Note]]

[[Obsidian_features#Text styles|Link to a heading of this note]]

[Markdown-style internal link](Embed_note.md)

[Markdown-style internal link to a heading](Embed_note.md#Section%20A)

[[Test Canvas.canvas]] · [[Test Base.base]] · [[sample.pdf]] · [[fletcher-pride-liMvhbUq4Xg-unsplash.jpg]]

### Block reference target

This paragraph has a block ID. ^main-block

- A list item with a block ID ^list-block

### External images

![Transparency demonstration](https://upload.wikimedia.org/wikipedia/commons/4/47/PNG_transparency_demonstration_1.png)

![Transparency demonstration|150](https://upload.wikimedia.org/wikipedia/commons/4/47/PNG_transparency_demonstration_1.png)

---

## 5. Embeds

### Embedded note

![[Embed_note]]

### Embedded heading

![[Embed_note#Section A]]

### Embedded block

![[Embed_note#^block-id]]

### Embedded image

![[fletcher-pride-liMvhbUq4Xg-unsplash.jpg]]

![[fletcher-pride-liMvhbUq4Xg-unsplash.jpg|300]]

![[fletcher-pride-liMvhbUq4Xg-unsplash.jpg|200x100]]

![image.jpg|150](fletcher-pride-liMvhbUq4Xg-unsplash.jpg)
[Link to the image source](https://unsplash.com/photos/shallow-focus-photo-of-rubiks-cubes-liMvhbUq4Xg)

### Embedded PDF

![[sample.pdf]]

![[sample.pdf#page=2&height=250]]

### Embedded audio and video

You can also embed *audio* and *video* files

### Embedded search results

```query
tag:#tag
```

---

## 6. Callouts

> [!note]
> Note callout

> [!abstract]
> Abstract callout

> [!summary]
> Summary callout

> [!tldr]
> TLDR callout

> [!info]
> Info callout

> [!todo]
> Todo callout

> [!tip]
> Tip callout

> [!hint]
> Hint callout

> [!important]
> Important callout

> [!success]
> Success callout

> [!check]
> Check callout

> [!done]
> Done callout

> [!question]
> Question callout

> [!help]
> Help callout

> [!faq]
> FAQ callout

> [!warning]
> Warning callout

> [!caution]
> Caution callout

> [!attention]
> Attention callout

> [!failure]
> Failure callout

> [!fail]
> Fail callout

> [!missing]
> Missing callout

> [!danger]
> Danger callout

> [!error]
> Error callout

> [!bug]
> Bug callout

> [!example]
> Example callout

> [!quote]
> Quote callout

> [!cite]
> Cite callout

### Custom title

> [!tip] Custom title
> Callout with a custom title.

> [!info]
> Callout without extra title. Second line.

> [!note] Title only

### Foldable

> [!faq]- Collapsed by default
> Hidden content that appears after expanding.

> [!faq]+ Expanded by default
> Visible content that can be collapsed.

### Nested

> [!question] Outer callout
> Outer content
> > [!todo] Inner callout
> > Inner content
> > > [!example] Innermost callout
> > > Innermost content

### Formatting inside a callout

> [!note] Rich content
> **Bold**, *italic*, ==highlight==, `code`, [[Embed_note|a link]]
>
> - List item one
> - List item two
>
> ```js
> console.log("code inside a callout");
> ```
>
> | A | B |
> | - | - |
> | 1 | 2 |

### Unknown type

> [!custom-type] Unknown type falls back to the default style
> Content of a custom callout type.

---

## 7. Tables and structure

### Basic table

| First name | Last name |
| ---------- | --------- |
| Max        | Planck    |
| Marie      | Curie     |

### Table without outer pipes

First name | Last name
-- | --
Max | Planck
Marie | Curie

### Alignment

| Left-aligned | Center-aligned | Right-aligned |
| :----------- | :------------: | ------------: |
| Content      |    Content     |       Content |
| Longer content here | Centered | 123 |

### Formatting inside a table

| Feature         | Result                                                |
| --------------- | ----------------------------------------------------- |
| Link            | [[Embed_note]]                                        |
| Alias with pipe | [[Embed_note\|Alias]]                                 |
| Styles          | **Bold**, *italic*, ~~strike~~, ==highlight==, `code` |
| Image with pipe | ![[fletcher-pride-liMvhbUq4Xg-unsplash.jpg\|60]]      |
| Line break      | First<br>Second                                       |

### Footnotes

A simple footnote.[^1] A named footnote.[^note] An inline footnote.^[This is an inline footnote.]

### Comments

Visible text %%hidden inline comment%% visible text.

%%
Hidden block comment.
%%

Visible text after the block comment.

---

## 8. Metadata and tags

### Inline tags

#tag · #universal/tag-separators_tag · #2026

### Properties

```YAML
---
text: just text
aliases:
  - Feature Test
  - Obsidian Test
tags:
  - tag
list:
  - list item
  - list item
number: 1
checkbox: true
date: 2026-12-07
datetime: 2026-12-07T12:00
links:
  - "[[Embed Note]]"
  - "[[Obsidian features]]"
---
```

### Heading with tags

#### Heading with a tag #tag

---

## 9. Diagrams and math

### Flowchart

```mermaid
graph TD
    A[Start] --> B{Decision}
    B -->|Yes| C[Result 1]
    B -->|No| D[Result 2]
    C --> E[End]
    D --> E
```

### Sequence diagram

```mermaid
sequenceDiagram
    Alice->>+John: Hello John, how are you?
    Alice->>+John: John, can you hear me?
    John-->>-Alice: Hi Alice, I can hear you!
    John-->>-Alice: I feel great!
```

### Class diagram

```mermaid
classDiagram
    Animal <|-- Duck
    Animal <|-- Fish
    Animal : +int age
    Animal : +isMammal()
    Duck : +swim()
    Fish : +canEat()
```

### State diagram

```mermaid
stateDiagram-v2
    [*] --> Draft
    Draft --> Review
    Review --> Published
    Review --> Draft
    Published --> [*]
```

### Gantt chart

```mermaid
gantt
    title Project plan
    dateFormat YYYY-MM-DD
    section Design
    Research :a1, 2026-12-01, 5d
    Mockups  :after a1, 4d
    section Build
    Implementation :2026-12-10, 7d
```

### Pie chart

```mermaid
pie title Pets
    "Dogs" : 45
    "Cats" : 35
    "Birds" : 20
```

### Timeline

```mermaid
timeline
    title History
    2001 : Event A
    2010 : Event B
    2026 : Event C
```

### Diagram with internal links

```mermaid
graph TD
    Embed_Note[Embed Note] --> Feature_Test[Obsidian features]
    class Embed_Note,Feature_Test internal-link;
```

### Inline math

This is an inline expression: $e^{2i\pi} = 1$, and another: $\frac{a}{b} + \sqrt{x^2 + y^2}$.

### Block math

$$
\begin{vmatrix}a & b\\
c & d
\end{vmatrix}=ad-bc
$$

$$
\int_{-\infty}^{\infty} e^{-x^2}\,dx = \sqrt{\pi}
$$

$$
\sum_{n=1}^{\infty} \frac{1}{n^2} = \frac{\pi^2}{6}
$$

$$
\begin{aligned}
f(x) &= (x+1)^2 \\
     &= x^2 + 2x + 1
\end{aligned}
$$

$$
\mathbf{A} = \begin{pmatrix} 1 & 2 \\ 3 & 4 \end{pmatrix}, \quad \alpha, \beta, \gamma, \Omega
$$

---

## 10. Additional

### Embedded Canvas

![[Test Canvas.canvas]]

### Embedded Base

![[Test Base.base]]

### Backlinks and graph

The note [[Embed_note]] links back to this note, so it appears in this note's backlinks and in the graph view.

An unlinked mention of Embed Note appears in this sentence.

### Outgoing links

This note links to [[Embed_note]], [[Test Canvas.canvas]], [[Test Base.base]], and a nonexistent note [[Nonexistent Note]].

[^1]: This is a footnote.
[^note]: This is a named footnote.
    It spans multiple lines.
