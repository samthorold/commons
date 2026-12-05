---
address: guides/project-knowledge/research.md
origin: samthorold/rinsanity#131
signal: trap
---

Investor-relations PDFs often vanish from the publisher's site after a few years. In the case that taught this, a decade of annual accounts had gone from the site but were all in the Internet Archive. Its CDX index lists every capture under a host, filtered by a pattern in the URL: `web.archive.org/cdx/search/cdx?url=<host>/*&filter=urlkey:.*<word>.*`. The `id_` form of a snapshot URL (`web.archive.org/web/<timestamp>id_/<url>`) downloads the raw file, without the Archive's wrapper. Cite the snapshot URL, so a reader can reach the same copy. A research brief that needs old reports could point here before the researcher writes the years off as unsourced.

A follow-up (samthorold/rinsanity#148) found a trap in this route. The CDX API can return the Archive's "Temporarily Offline" page for a query with a regex filter (`filter=urlkey:.*annual.*`), while simple prefix queries and ordinary captures still work. One agent took that page to mean the whole Archive was down and gave up. What worked instead: query by domain filtered by mimetype, or start from a dated capture of the site's home page and walk its archived HTML to the report links, then download each with `id_`.
