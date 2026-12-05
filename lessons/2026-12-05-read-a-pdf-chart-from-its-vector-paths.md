---
address: guides/project-knowledge/research.md
origin: samthorold/rinsanity#143
signal: trap
---

A chart in a PDF (an analyst deck, an annual report) often prints no numbers, so text extraction finds none. A fetch tool's answer about the page, or a look at the rendered image, gives values only to a few points. If the chart is vector, `pdftocairo -svg` on that page exposes its line and bar paths. Reading their coordinates against the gridlines' gives values to about 0.1 point. In the case that taught this, it was the only way to get the key source's figures. Record in the evidence note that the values were read off the chart's geometry, and how precisely.
