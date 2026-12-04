---
address: guides/project-knowledge/research.md
origin: samthorold/rinsanity#108
signal: trap
---

A public-data page rendered by script, such as a statistics agency's dashboard, returns no text to a fetch tool. A researcher then reports the source as unreachable and falls back to secondary write-ups. Such pages usually load from a data file that can be downloaded directly, and the file is the better primary source anyway: NOAA NCEI's billion-dollar disaster pages, for example, are built from a CSV served at a stable URL. When a data page comes back empty, look for its download or export link, or the file it loads, before falling back. Don't get around an access refusal by disguising the client, for example with a browser user-agent: a 403 is the site's decision, and the brief should say that.
