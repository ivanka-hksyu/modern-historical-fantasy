# Modern Historical Fantasy in English

A research project by an English Literature undergraduate at Hong Kong Shue Yan University, using GitHub to learn version control, organise university writing, and build a personal portfolio.

## Research question

How do modern English-language novels use fantasy to rewrite history — and what does the fantasy change about how history is told?

## What this project is

- A structured dataset of modern historical fantasy novels (`books.csv`)
- One structured review per book (`reviews/`), in English, 800–1200 words each
- A timeline of the genre's development (`timeline.md`)
- Short thematic essays (`themes/`)

## What this project is not

- It does not reproduce copyrighted novels. Only metadata, short quotations for criticism, summaries, and analysis are included, with full citations.
- It is learning / personal portfolio work, not a commercial product.

## Method

Each review follows the same template (`reviews/TEMPLATE.md`):
1. What history is being used, and how faithfully?
2. What does the fantasy mechanism do to that history?
3. Narrative voice, language, and structure
4. Where the book sits in the genre's development

## The website

`docs/index.html` is a self-contained, deployable front end for the project — no build step, no external dependencies, no keys:

- Book explorer: search and filter the 8-book dataset by era
- Interactive development timeline
- Silver-Working Lab: an interactive demo of *Babel*'s match-pair magic, with six curated word pairs
- Ask the Archive: an on-device retrieval demo that answers questions from the project's own reviews, timeline, and book notes — the prototype for a hosted AI service

Deploy with GitHub Pages (Settings → Pages → deploy from branch `main`, folder `/docs`), or any static host such as Cloudflare Pages. The $100 Azure student credit would fund the next step: hosting the archive search as a real language-model service on Azure.

## Starting list

See `books.csv`. First review done: R. F. Kuang, *Babel* (2022) — see `reviews/babel.md`.
