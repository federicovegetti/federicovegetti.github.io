# federicovegetti.github.io

Personal website, built by GitHub Pages with Jekyll.

## How it's organised

- English pages are in the main folder (`research.html`, `teaching.html`, `music.md`,
  `things.html`, `contacts.html`), Italian pages with the same file names in `it/`.
  A page and its translation are matched by file name.
- First visit: Italian browsers get the Italian pages, everyone else the English ones.
  ITA / ENG under the menu switches language and remembers the choice.
- Menu and short texts in both languages: `_data/i18n.yml`

## Where to edit things

- Publications: `_includes/publications.html` (shared by both research pages)
- Music page: `music.md` and `it/music.md`, plain Markdown. Embed players anywhere
  in the text (also in posts), each on a line of its own:
  `{% include bandcamp.html album="2716331669" %}` (or `track="..."` for one song;
  the number is in Bandcamp's Share / Embed code) and
  `{% include youtube.html id="https://www.youtube.com/watch?v=..." %}`
- Links on the contacts page: `_data/links.yml` (the email is in `_config.yml`)
- Pieces published elsewhere: `_data/elsewhere.yml`
- Course materials: `teaching/`, PDFs: `pdfs/`, images: `pics/`
- Styles: `css/main.css`; fonts (Space Grotesk for headings, IBM Plex Sans for text, both free under the SIL Open Font License) are in `fonts/`

## Writing a new piece

Add a Markdown file to `_posts/`, named `YYYY-MM-DD-short-title.md`, starting with:

```
---
title: "The title"
lang: en
---
```

Use `lang: it` for a piece in Italian, and add `math: true` if it has formulas.
It appears at `/things/short-title/` and in the list on the things page.

## Previewing locally

```
bundle install
bundle exec jekyll serve
```
