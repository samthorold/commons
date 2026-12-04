---
address: guides/project-knowledge/research.md
origin: samthorold/rinsanity#73
signal: gap
---

The Known trap on PDFs covers a fetch tool that returns a PDF as binary. It misses a second failure: the fetch tool refuses a file over its size limit (WebFetch's `maxContentLength`, 10 MB) and saves nothing. Annual reports and similar primary sources are often larger than that. What worked was downloading the file with `curl` into the scratchpad and running `pdftotext -layout` on it, keeping the file in its own directory as untrusted data. The trap could cover both failures, and a brief that expects large PDFs could name the workaround.
