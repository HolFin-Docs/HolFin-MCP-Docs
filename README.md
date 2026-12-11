# HolFin MCP Server

HolFin gives your AI assistant **read-only** access to the financial data behind [holfin.ai](https://holfin.ai): company fundamentals, earnings, dividends, SEC filings, insider and Congress trades, 13F institutional holdings, ETF holdings, Treasury rates and economic indicators.

- **Server URL:** `https://mcp.holfin.ai/mcp`
- **Transport:** Streamable HTTP
- **Authentication:** OAuth 2.1 with PKCE (Dynamic Client Registration)
- **Support:** support@holfin.ai

Nothing in your HolFin account can be changed through the assistant, and no orders, trades or transfers can be made. The data is for information only and is not investment advice.

## What you need

- An existing HolFin account with Pro access. Create one at [holfin.ai](https://holfin.ai).
- Sign-in uses the account's e-mail and password. If you signed up with Google or Notion, set a password first with "Forgot password" on the HolFin sign-in page.
- An assistant plan that allows custom connectors or apps.

## Connect

**Claude (claude.ai):** open the connector directory and search for "HolFin", or go to Settings, Connectors, add a custom connector, and enter `https://mcp.holfin.ai/mcp`. A HolFin sign-in window opens; sign in and allow access.

**ChatGPT:** open the app directory and search for "HolFin", or add a custom connector with the URL above. Sign in in the window that opens.

**Other assistants** that support remote MCP servers with OAuth: use the server URL above.

## Example questions

- "Compare the profit margins of Microsoft and Alphabet over the last five fiscal years."
- "Which ETFs hold the most Tesla?"
- "List Apple's most recent 10-K and 10-Q filings."
- "Which companies report earnings next week?"
- "What did Berkshire Hathaway hold at the end of last quarter?"

## Tools

| Tool | What it returns |
|---|---|
| `get_company_profile` | Profile, sector, last close |
| `get_stock_summary` | Price performance summary |
| `get_fundamentals` | Financial statement figures and ratios for one company |
| `get_financial_scores` | Altman Z, Piotroski and related scores |
| `compare_assets` | 2 to 8 stocks or ETFs side by side |
| `get_companies_by_fundamental_metric` | Companies ranked by one metric |
| `get_companies_by_sector_or_industry` | Top companies by market cap in a sector or industry |
| `get_index_constituents` | S&P 500, Nasdaq and Dow Jones members |
| `get_earnings` | Earnings history against estimates |
| `get_earnings_calendar` | Who reports earnings in a date range |
| `get_dividends` | Dividend history |
| `get_stock_splits` | Stock split history |
| `get_insider_trades` | Insider transactions |
| `get_congress_trades` | US House and Senate trades |
| `get_institutional_holders` | 13F holders of a stock |
| `get_manager_portfolio` | Positions of one 13F filer |
| `get_etf_metadata` | Issuer, expense ratio, AUM |
| `get_etf_holdings` | Holdings of an ETF |
| `get_etfs_holding_stock` | ETFs that hold a given stock |
| `get_treasury_rates` | US Treasury yield curve |
| `get_economic_indicator` | Macro indicators |
| `list_filings` | SEC filing index for a company |
| `get_filing_content` | Text of one SEC filing |
| `get_filing_form` | Form type of one SEC filing |

Every tool is read-only. HolFin also offers five catalog resources that describe the datasets, metric names and data freshness.

## Limits

- Prices are end-of-day closes, not real-time or intraday quotes.
- Company data focuses on US-listed companies and funds.
- SEC filings are available from 2020 onward, for companies with a ticker symbol.
- 13F data is filed 45 days after quarter end and covers US-listed long equity positions only.
- Requests are rate limited. If you see HTTP 429, wait a moment and retry.

## Privacy and access

- Your password goes from your browser to HolFin's account service. It never reaches the connector server.
- The connector issues its own access token, valid only for this server and only for reading data.
- The server reads your questions' parameters (for example a ticker symbol) to fetch data, plus your account's subscription status. It does not store conversation content.
- A connection lasts up to 30 days, then you sign in again. Ending a subscription or deleting an account can take up to 30 days to stop an existing connection.
- See and revoke connected assistants at <https://mcp.holfin.ai/account>.
- Privacy policy: <https://holfin.ai/legal>

## Troubleshooting

| Problem | What to do |
|---|---|
| Sign-in window shows "Pro required" | The account needs HolFin Pro access. |
| HTTP 401 or "authentication required" | Reconnect the connector and sign in again. |
| HTTP 429 | Too many requests; wait a few seconds. |
| A filing or ticker is "not found" | Filings start in 2020 and cover companies with a ticker symbol. |
| Connection stopped after about 30 days | Sign in again when the assistant asks. |

Anything else: support@holfin.ai
