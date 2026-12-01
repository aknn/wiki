# LLM Research Wiki

A public research wiki and digital garden for connected notes on large language
models, intelligence, AI alignment, consciousness, program synthesis, and
related ideas.

**[Browse the published wiki](https://aknn.github.io/wiki/)**

The wiki turns readings and research notes into a browsable graph: concept pages
capture recurring ideas, people pages track researchers and thinkers, and theme
pages connect notes across sources. Notes are expected to evolve as the research
develops.

## Where to start

- [Research Wiki Index](content/index.md) — the main map of documents, concepts, people, and themes
- [`content/`](content/) — all published notes
- [`content/concepts/`](content/concepts/) — definitions and explanations of recurring concepts
- [`content/people/`](content/people/) — profiles of researchers and thinkers
- [`content/themes/`](content/themes/) — topic-level syntheses

On the published site, use search, backlinks, and the graph view to follow
connections between notes.

## Local development

The site is generated with [Quartz](https://quartz.jzhao.xyz/). With Node.js and
npm installed:

```sh
npm ci
npx quartz build --serve
```

Changes pushed to `main` are built and published to GitHub Pages by the
[deployment workflow](.github/workflows/deploy.yml).
