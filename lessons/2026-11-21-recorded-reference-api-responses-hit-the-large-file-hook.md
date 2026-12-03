---
address: guides/global/written-files.md
origin: samthorold/go-slow#376
signal: trap
---

Re-addressed by the 2026-12-03 Sweep from the Model calls Guide's recording file: nothing in it is about a model call, and the Global Guide's written-files Convention ("files a program writes and checks back are written as the hooks would leave them") is where recorded fixtures already meet the hooks. Nothing of it landed in the Model calls Guide.

Recording a reference API's responses verbatim as fixtures (a knowledge base's items, say, for an act's look-ups) can produce files of megabytes each (an item for a country), past `check-added-large-files`' 500 KB limit, and a set too large to commit. Keep each response as given except the fields the adapter never reads, and add a test that the adapter reads the same values from a trimmed response as from the full one, so the trim can't drop something the code later starts to read.
