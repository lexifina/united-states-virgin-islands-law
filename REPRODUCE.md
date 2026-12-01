# How this repository was made

Built by Lexifina's US acquisition run (2026-11-30 to 2026-12-01). For each body of law, a small adapter read the official publisher's index (sitemap, table of contents, API or bulk file), fetched each document at a paced rate, and wrote one record per legal document version: the text as published, its official citation, the day it took effect and where that date comes from. A publisher then committed the records in in-force order: one commit per version, author the publisher or the law, `In-force:` the day it took effect, `In-force-basis:` the clause or field that date was read from, `Source:` the page the text was copied from, `Kind:` what the version is.

No OCR was used: scanned documents without a text layer were left out. Where the official site refused automated access or published no free copy, a labelled secondary copy was used (author ends '(secondary copy)'); no access control was bypassed.

To check a version against its source, open the URL in its `Source:` trailer.
