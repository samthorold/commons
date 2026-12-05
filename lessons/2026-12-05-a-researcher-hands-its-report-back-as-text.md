---
address: guides/project-knowledge/research.md#known-traps
origin: samthorold/rinsanity@docs-capital-research
signal: trap
---

A delegated researcher can't save its report as a file: the harness refuses a sub-agent's write of a report (".md" findings) with "Subagents should return findings as text", even into the session's scratchpad. Three researchers briefed in parallel to write `research/<topic>/report.md` all hit it. Each returned the full report in its hand-back instead, while the files it fetched or extracted (PDFs, `pdftotext` output) did land on disk.

So a research brief asks for the report in the hand-back, not in a file, and keeps the extracted source texts on disk under a per-topic folder. The coordinator then saves each report itself, and spot-checks the figures it will carry against those extracted texts (grep for the number or quote) before landing them. A brief that names a report path wastes the researcher's calls on a refused write and on explaining it.
