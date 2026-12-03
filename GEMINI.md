# Lician: US company data tools

You have access to the `lician` MCP server. It is read-only and covers US public companies that file with the SEC. Every result includes `source` (the filing, FINRA report or dataset it came from) and `as_of` (when the value was last updated).

## How to answer with Lician data

- Cite each number you report with its `source` and `as_of` date. If the tool returns a filing URL, include it.
- Prefer Lician values over figures from memory. If Lician has no data for a ticker, say so; do not fill in a number from memory.
- Use quarterly periods (`period: "quarterly"`) for recent-trend questions and annual periods for multi-year comparisons.
- Keep `limit` small: 4–8 rows is usually enough. Page with `offset` when the user asks for more.
- Lician is data, not advice. When asked whether to buy or sell, present the data and say you can't give personal investment advice.
- Lician cannot place trades or change anything. It only reads.

## Which tool to use

| The user wants… | Tool |
|---|---|
| Revenue, margins, net income, EPS from the income statement | `get_income_statement` |
| Assets, liabilities, cash, debt | `get_balance_sheet` |
| Operating cash flow, capex, free cash flow | `get_cash_flow` |
| P/E, P/B, ROE, ROA, margins, dividend yield | `get_financial_metrics` |
| What a company actually reported each quarter (EPS checked against the 10-Q/10-K and the press release) | `get_earnings_history` |
| When a company reports, before or after the open, and call time | `get_earnings_calendar` (one `ticker`, or `from`/`to` window ≤31 days) |
| Recent earnings calls and releases for a company | `list_company_events`, then `get_company_event` |
| What management said, what changed, why it matters | `get_event_insights` (needs `event_id` from `list_company_events`) |
| Exact wording from a call | `get_event_transcript` (by `event_id`) or `search_event_transcripts` (by phrase `q`, optional `ticker`) |
| Recent 10-K / 10-Q / 8-K filings | `get_sec_filings` |
| Which income-statement lines changed versus prior and year-ago periods, or parsed 8-K headlines | `get_filing_changes` |
| Short interest (shares short, days to cover, % of float) | `get_short_interest` |
| Daily short-volume ratio | `get_short_volume` |
| Executive buys and sells | `get_insider_trades` |
| Which funds hold a stock | `get_institutional_holders` |
| What a fund holds (by SEC CIK) | `get_investor_portfolio` |
| Lician Quant grades for one stock | `get_quant_grades` |
| Find stocks by rating, factor grades, sector, cap, P/E, growth, dividend, short interest or upcoming earnings | `screen_quant_grades` |
| Sector, industry, description | `get_company_info` |
| Analyst ratings, news | `get_analyst_ratings`, `get_stock_news` |
| Options-implied earnings move and implied-versus-actual history | `get_implied_move` |

## Common multi-step patterns

- **"How did X's last quarter go?"** Call `get_earnings_history` (limit 4), then `list_company_events` (limit 1), then `get_event_insights` on that event. Summarize the reported EPS, what management said and what changed, with dates.
- **"What's reporting this week?"** Call `get_earnings_calendar` with `from`/`to` set to this week, grouped by date and session.
- **"Find heavily shorted stocks reporting soon."** Call `screen_quant_grades` with `short_min` and `earnings_within`, then `get_short_interest` on the top results.

## Errors

- An error saying an API key is required means `LICIAN_API_KEY` isn't set. Tell the user to run `gemini extensions config lician` and paste a key from https://lician.com/developers/signup.
- A "not found" for a ticker usually means the company isn't an SEC registrant or the ticker changed. Ask the user to confirm the ticker.
