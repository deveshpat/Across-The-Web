# Across The Web

An **AI-driven video production pipeline** that bootstraps a full create-and-publish
workflow for YouTube — powering the channel [@acrosstheweb](https://www.youtube.com/@acrosstheweb).

## What it does

End-to-end automation for short-form / faceless video content:

1. **Generate** — script and asset generation driven by AI.
2. **Assemble** — stitch narration, visuals, and captions into a finished video.
3. **Publish** — auto-upload and post to YouTube via the YouTube Data API.

The goal: turn "an idea" into "a published video" with as little manual work as possible,
so the channel can publish consistently.

## Stack

`Python` · `Jupyter` · AI generation APIs · `YouTube Data API`

## Layout

```
Youtube.ipynb   # the production + publishing pipeline
```

## Run it

```bash
jupyter notebook Youtube.ipynb
```

> Requires YouTube Data API credentials (OAuth client) and API keys for the generation
> services. Add them as environment variables / a local config — do not commit secrets.

---
_Personal automation project. Built to explore how far an end-to-end content pipeline can
be automated._
