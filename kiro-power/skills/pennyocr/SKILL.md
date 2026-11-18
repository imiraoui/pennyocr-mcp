---
name: pennyocr
description: Extract text and Markdown from PDF and image documents with cost estimates and spending limits.
---

# PennyOCR

Use PennyOCR to extract text or Markdown from a PDF or image when the user has provided or authorized the document URL. Document content is sent to PennyOCR for processing; consult its privacy policy before working with sensitive material. Never put API keys or private links in a chat transcript or a URL query.

Use `estimate_cost` before a billable `read_document` call when the page count or cost is uncertain. State the estimate and obtain the user's approval for spending when appropriate. Set `max_pages` and `max_cost_usd` to the user's limits; do not guess limits or exceed an approved budget. Report the actual page count, returned cost and citations when available. The live tool list is authoritative.
