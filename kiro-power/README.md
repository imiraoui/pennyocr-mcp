# PennyOCR Kiro Power

Extract text and Markdown from PDF and image documents with cost estimates and spending limits.

## Install

In Kiro, open **Powers → Add Custom Power → Import power from GitHub**, enter the repository URL and select the `kiro-power` folder if prompted. To import locally, clone the repository and select that folder using **Import power from a folder**. The power connects to the hosted MCP service; it does not run a local server.

Create a PennyOCR API key in the dashboard and configure `PENNYOCR_API_KEY` as an approved environment variable in Kiro. The key is sent as a bearer header; never put it in a URL or chat. Document processing consumes credits.

After connecting, start a Kiro conversation about pennyocr and approve the relevant tool call. Access and billing follow the service's terms.

[Privacy policy](https://pennyocr.com/privacy/) · [Support](https://pennyocr.com/) · [Product](https://pennyocr.com/mcp/)
