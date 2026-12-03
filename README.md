# Lician extension for Gemini CLI

Read-only US company data for Gemini CLI, from [Lician](https://lician.com). Every result comes with the source it was taken from (an SEC filing or a FINRA report) and an `as_of` timestamp.

- **Financial statements:** income statement, balance sheet and cash flow, derived from SEC EDGAR for 6,600+ registrants, plus key ratios.
- **Verified earnings:** reported EPS checked against the 10-Q/10-K and the company's press release.
- **Earnings calendar:** report date, before- or after-market session, and scheduled call time.
- **Earnings calls:** machine (Whisper) transcripts, transcript search, and takeaways on what was said, what changed and why it matters.
- **SEC filings and filing changes:** recent 10-K, 10-Q and 8-K filings, and which lines changed versus prior periods.
- **Short data:** FINRA short interest and daily short volume.
- **Ownership:** Form 4 insider trades and 13F holders and portfolios.
- **Lician Quant:** sector-relative factor grades and a screener.

The extension connects to Lician's remote MCP server at `https://lician.com/mcp`, which has 25 read-only tools. It installs nothing locally.

## Install

```bash
gemini extensions install https://github.com/SebastianBO/lician-gemini-extension
```

During install, Gemini CLI asks for your **Lician API key**, which it stores in your system keychain. If you don't have a key, create one at https://lician.com/developers/signup.

To change the key later:

```bash
gemini extensions config lician
```

To get updates:

```bash
gemini extensions update lician
```

## Try it

```text
> Compare NVIDIA's and AMD's revenue and operating income for the last four quarters, with sources.
> Which companies report earnings next week before the open, and when are their calls?
> Summarize what Microsoft's management said on its latest earnings call.
> How has short interest in Tesla changed over the last six FINRA reports?
> Find Lician Quant A-rated technology stocks reporting within 14 days.
```

## What's in this repo

| File | Purpose |
|---|---|
| `gemini-extension.json` | Extension manifest. Points at the remote MCP server (`httpUrl`) and sends your key as the `X-API-Key` header. |
| `GEMINI.md` | Context loaded into Gemini: which tool to use for which question, citation rules, and error handling. |
| `LICENSE` | MIT. |

## Data, privacy and limits

- All tools are read-only. Lician cannot place trades or change anything.
- Lician receives only the tool name and its arguments (for example, a ticker), never your conversation. See the [privacy policy](https://lician.com/privacy).
- Rate limits and history depth depend on your Lician plan. See the [API docs](https://lician.com/docs/api).
- Lician provides data, not investment advice.

## Support

Email hello@lician.com, or open an issue in this repository.

## License

MIT. See [LICENSE](LICENSE). The license covers the files in this repository. Data returned by the Lician API is governed by the [Lician terms](https://lician.com/terms).
