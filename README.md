# Best Financial Data APIs for Developers in 2027

A practical comparison of 8 financial data APIs for fintech applications, research platforms, financial dashboards, data pipelines, and AI agents. It covers real-time and historical market prices, global stocks, ETFs and mutual funds, company financial statements, fund holdings, SEC filings, integration methods, pricing, and commercial data-use requirements.

**Maintained by [FinImpulse](https://finimpulse.com/).** FinImpulse is one of the providers included in this comparison. The guide uses published product documentation and pricing rather than independent performance benchmarks. Providers are listed alphabetically, not ranked by an overall score. Competitor sources were reviewed on December 10, 2026; consult the linked pages for current terms and availability.

## Contents

- [Financial data APIs at a glance](#financial-data-apis-at-a-glance)
- [Market data and asset coverage](#market-data-and-asset-coverage)
- [Fundamentals, funds, and regulatory data](#fundamentals-funds-and-regulatory-data)
- [Pricing and free API access](#pricing-and-free-api-access)
- [Provider profiles](#provider-profiles)
- [Which financial data API should you choose?](#which-financial-data-api-should-you-choose)
- [Developer evaluation checklist](#developer-evaluation-checklist)
- [Commercial use and data licensing](#commercial-use-and-data-licensing)
- [Frequently asked questions](#frequently-asked-questions)

## Financial data APIs at a glance

| Provider | Use cases to evaluate | Documented access methods | API documentation |
| --- | --- | --- | --- |
| Alpha Vantage | Time series, technical indicators, stock fundamentals, lightweight applications | HTTP API, MCP, spreadsheet integrations | [Docs](https://www.alphavantage.co/documentation/) |
| EODHD | International prices, long historical series, fundamentals | REST, WebSocket, MCP, SDKs | [Docs](https://eodhd.com/financial-apis/) |
| FinancialData.net | Stock financials, international prices, broader datasets in a compact subscription offering | REST, MCP, Python SDK, Excel | [Docs](https://financialdata.net/documentation) |
| Financial Modeling Prep (FMP) | Financial statements, ratios, estimates, company profiles | REST, MCP | [Docs](https://site.financialmodelingprep.com/developer/docs) |
| FinImpulse | Global stocks, ETFs, mutual funds, cross-dataset financial event research, AI agents | REST, MCP, n8n, Make | [Docs](https://developers.finimpulse.com/) |
| Finnhub | Market prices, global company information, news, earnings and fund data | REST, WebSocket, MCP | [Docs](https://finnhub.io/docs/api) |
| Massive (formerly Polygon.io) | US market data, trades, quotes, intraday bars, options | REST, WebSocket, flat files, MCP | [Docs](https://massive.com/docs/rest/stocks/overview) |
| Twelve Data | Global time series, multi-asset prices, streaming and charting | REST, WebSocket, MCP, spreadsheets | [Docs](https://twelvedata.com/docs/) |

All eight providers have documented MCP offerings. The availability of an MCP server does not establish that every REST endpoint is exposed as an MCP tool. Check tool coverage, authentication, quotas, and supported deployment methods separately.

## Market data and asset coverage

The table describes documented dataset families rather than uniform coverage across all exchanges. **Yes** means an offering was identified; **Selected** indicates limited or market-specific scope; **Check** means the required scope or plan was not established in this review. A Check entry does not mean the provider lacks the feature.

| Provider | International stock prices | US real-time prices | Intraday stock bars | ETF data | Mutual fund-specific data |
| --- | --- | --- | --- | --- | --- |
| Alpha Vantage | Yes | Yes, entitlement-dependent | Yes | Yes | Check |
| EODHD | Yes | Yes, feed-dependent | Yes | Yes | Yes, US fund fundamentals |
| FinancialData.net | Yes | Yes, Premium | Yes | Yes | Yes |
| FMP | Yes | Yes, plan-dependent | Yes | Yes | Yes |
| FinImpulse | Yes | Yes, US trades and quotes | Yes, current and historical US OHLCV | Yes | Yes |
| Finnhub | Yes | Yes, plan-dependent | Yes | Yes | Yes |
| Massive | Selected; US stock coverage is the core offering | Yes, feed-dependent | Yes | US-listed ETF market data | Check |
| Twelve Data | Yes | Yes, plan-dependent | Yes | Yes | Yes |

Sources: provider documentation linked in the overview and the individual profiles below. The comparison does not assume equivalent price sources, exchange coverage, latency, adjustment methodology, or historical depth. Real-time prices may be exchange-derived, venue-specific, consolidated, or indicative; verify the actual feed and rights.

## Fundamentals, funds, and regulatory data

| Provider | Company financials | ETF holdings | Mutual fund holdings or composition | SEC / US ownership-related data |
| --- | --- | --- | --- | --- |
| Alpha Vantage | Yes | ETF profile with holdings | Check | Insider transactions; check form-level coverage |
| EODHD | Yes | Yes | Fund fundamentals; check holdings scope | Form 4, 8-K, 10-K, 10-Q |
| FinancialData.net | Yes | Yes | Check exact fund fields | Insider and institutional records |
| FMP | Yes | Yes | Fund holdings offering; verify asset coverage | SEC filings, insider and institutional data |
| FinImpulse | Yes | Yes, including historical snapshots | Yes | CIK, filing events, Form 4, 13F, 8-K, 10-K/10-Q revenue segments, 13D/13G |
| Finnhub | Yes | Yes | Yes | Filings, insider and ownership data |
| Massive | Yes | Check portfolio holdings scope | Check | Company filings and ownership-related products; verify plan |
| Twelve Data | Yes | Fund holdings offerings; check plan | Fund data; check composition scope | Check required forms |

Fund holdings, ownership by issuer, and SEC Form 13F manager portfolios are different datasets. An ETF holdings API does not automatically provide historical snapshots, and financial statement data is not equivalent to a parsed SEC filing.

## Pricing and free API access

Compare billing units, request limits, dataset access, and commercial data-use requirements for your workload. Consult each provider's current pricing page for subscription fees and free access limits.

| Provider | Billing model / key consideration | Official pricing |
| --- | --- | --- |
| Alpha Vantage | Rate-based plans | [Pricing](https://www.alphavantage.co/premium/) |
| EODHD | Weighted calls and dataset packages | [Pricing](https://eodhd.com/pricing/) |
| FinancialData.net | Subscriptions and request limits | [Pricing](https://financialdata.net/pricing) |
| FMP | Request and bandwidth limits | [Pricing](https://site.financialmodelingprep.com/pricing-plans) |
| FinImpulse | Monthly request allowances and dataset access | [Pricing](https://finimpulse.com/api/pricing/) |
| Finnhub | Dataset packages and rate limits | [Pricing](https://finnhub.io/pricing) |
| Massive | Asset-class subscriptions and business entitlements | [Pricing](https://massive.com/pricing) |
| Twelve Data | Weighted API credits and separate streaming credits | [Pricing](https://twelvedata.com/pricing) / [Business](https://twelvedata.com/pricing-business) |

## Provider profiles

### Alpha Vantage

Alpha Vantage offers historical and intraday stock time series, FX, digital assets, company financials, options, news and sentiment, and technical indicators. Its function-based HTTP API is suitable for prototypes, indicator-based applications, research notebooks, and smaller integrations. It also offers an official MCP server.

**Evaluate:** Premium endpoint access, exchange entitlements, history depth, rate limits, and commercial use requirements. The free daily quota can be restrictive for recurring multi-symbol workflows.

[API documentation](https://www.alphavantage.co/documentation/) · [Premium plans](https://www.alphavantage.co/premium/) · [MCP](https://mcp.alphavantage.co/)

### EODHD

EODHD combines international end-of-day and intraday prices with company fundamentals, ETF data, US fund fundamentals, corporate events, and other datasets. It offers a useful starting point for historical databases and international asset research. Separate packages let developers select historical market data, fundamentals, or a broader combined offering.

**Evaluate:** Weighted endpoint consumption, exchange-specific history, fund coverage, live-feed methodology, and separate commercial data-display arrangements.

[API documentation](https://eodhd.com/financial-apis/) · [Fundamental data](https://eodhd.com/financial-apis/stock-etfs-fundamental-data-feeds) · [Pricing](https://eodhd.com/pricing/) · [MCP](https://eodhd.com/lp/eodhd-mcp-server/)

### FinancialData.net

FinancialData.net provides REST endpoints for domestic and international stock prices, financial reports, ratios, economic indicators, and other market datasets. Its higher tier includes ETF and mutual fund data as well as insider and institutional records. An MCP server, Python SDK, and Excel integration extend access beyond direct HTTP requests.

**Evaluate:** International coverage, plan access, fund composition fields, historical availability, and contractual rights for production-facing applications.

[API documentation](https://financialdata.net/documentation) · [Pricing](https://financialdata.net/pricing)

### Financial Modeling Prep (FMP)

FMP offers a wide range of company-centric endpoints, including standardized financial statements, ratios, profiles, analyst estimates, market data, corporate events, and ownership. Its Stable API also documents ETF and mutual fund-related endpoints. It is a useful candidate for financial analysis tools and company research applications.

**Evaluate:** Geographic and dataset restrictions by plan, the rolling bandwidth allowance, fund holdings snapshot availability, and the separate data display and licensing agreement required for displaying or redistributing FMP data.

[API documentation](https://site.financialmodelingprep.com/developer/docs) · [Pricing](https://site.financialmodelingprep.com/pricing-plans) · [MCP](https://site.financialmodelingprep.com/developer/docs/mcp-server) · [FAQ](https://site.financialmodelingprep.com/faqs)

### FinImpulse

[FinImpulse](https://finimpulse.com/) is a financial data API and data layer for AI agents and developers. It combines global market data, company fundamentals, fund holdings, ownership, regulatory disclosures, financial news, and macroeconomic indicators through REST API and MCP.

FinImpulse supports stocks, ETFs, mutual funds, market indices, and currency pairs across 97 markets and 59 countries. Historical prices extend back up to 56 years for selected assets. Coverage and history vary by instrument, market, and dataset.

#### Market data

- Real-time US stock trades, quotes, and OHLCV.
- Historical US intraday OHLCV. Supported intervals and lookback depend on the endpoint.

| US market data endpoint | API path |
| --- | --- |
| Real-time trades | `/v1/us-stocks/trades` |
| Real-time quotes | `/v1/us-stocks/quotes` |
| Real-time OHLCV | `/v1/us-stocks/ohlcv` |
| Historical intraday OHLCV | `/v1/us-stocks/ohlcv/history` |

US market coverage spans 15 exchanges and one alternative trading system (ATS): Nasdaq, Nasdaq Texas, Nasdaq PSX, NYSE, NYSE Arca, NYSE American, NYSE Texas, NYSE National, Cboe EDGA, Cboe EDGX, Cboe BZX, Cboe BYX, MEMX, MIAX Pearl Equities, IEX, and Blue Ocean ATS. Trading venue coverage is distinct from primary listing coverage.

- US exchange-data delivery latency of up to one second; this refers to the exchange-data delivery stage, not measured end-to-end REST API response latency.
- Global market prices are delayed by up to one hour, where supported.
- Global price snapshots, daily historical OHLCV, corporate actions, market indices, and historical exchange rates.
- Asset search and standardized profiles across supported instrument types.

#### Company fundamentals, fund data, and ownership

- Annual and quarterly financial statements, TTM metrics, valuation history, earnings data, and analyst estimates.
- ETF and mutual fund profiles, holdings, allocation data, and fund performance and risk metrics.
- Historical ETF holdings and available reporting dates, allowing comparison of portfolio composition across snapshots.
- Institutional holders, fund holders, insider activity, corporate events, financial news, and economic data.

#### SEC EDGAR APIs

FinImpulse combines filing discovery with structured data extracted from selected SEC forms. The following endpoints support workflows that connect company and filer identifiers, filing references, reported transactions, and financial disclosures:

| Dataset | What it provides | Documentation |
| --- | --- | --- |
| SEC CIK Search | Search for SEC filers and their Central Index Keys | [CIK Search API](https://developers.finimpulse.com/v1/sec-filings/cik/) |
| SEC Filings & Events | Discover filing dates, forms, accession numbers, and original SEC document references | [SEC Filings API](https://developers.finimpulse.com/v1/sec-filings/events/) |
| Form 4 | Reported insider transactions and holdings, including transaction codes and ownership information | [Insider Transactions API](https://developers.finimpulse.com/v1/sec-filings/insider-transactions/) |
| Form 13F | Reported institutional manager portfolio positions | [Institutional Holdings API](https://developers.finimpulse.com/v1/sec-filings/institutional-holdings/) |
| Form 8-K | Current reports, including disclosed item text | [Current Reports API](https://developers.finimpulse.com/v1/sec-filings/current-reports/) |
| Forms 10-K and 10-Q | Reported revenue and operating income by product, segment, or geography where available | [Revenue Segments API](https://developers.finimpulse.com/v1/sec-filings/revenue-segments/) |
| Schedules 13D and 13G | Reported beneficial ownership positions and related disclosure fields | [Beneficial Ownership API](https://developers.finimpulse.com/v1/sec-filings/beneficial-ownership/) |

The SEC datasets above have a different purpose from general company-level ownership or standardized financial statements. A filing accession number can be used to locate the relevant document and retrieve supported structured records. Coverage depends on what the filer reported and the endpoint's documented scope.

#### Integration methods

- REST API with JSON responses and a sandbox for testing.
- Hosted and self-hosted MCP for compatible AI clients, including ChatGPT, Claude, Cursor, and VS Code.
- n8n and Make integrations for automated data workflows.
- Market Dashboard for exploring datasets and researching assets manually.

**Evaluate:** Exact asset-level coverage, reporting dates for fund and regulatory data, plan-level access, market-specific delays, and applicable third-party data rights. Global market prices should not be assumed to have the same latency as US stock prices.

Standard FinImpulse API access grants rights to use its platform, software, and technology services. It does not grant exchange or third-party market-data rights. Internal business use and permitted display inside the customer's own commercial application are subject to the Terms of Service, plan restrictions, and applicable third-party requirements. Raw redistribution and customer-facing API resale require separate authorization as applicable.

[Website](https://finimpulse.com/) · [API documentation](https://developers.finimpulse.com/) · [Historical prices](https://developers.finimpulse.com/v1/histories/) · [Historical ETF holdings](https://developers.finimpulse.com/v1/holdings/history/) · [MCP](https://finimpulse.com/mcp-server/) · [Pricing](https://finimpulse.com/api/pricing/) · [Terms of Service](https://finimpulse.com/terms-of-service/)

### Finnhub

Finnhub provides market prices, company profiles, financial statements, earnings, corporate news, alternative datasets, and fund information. It documents global financial datasets and supports WebSocket streaming as well as hosted MCP access. It is relevant to event-driven applications and international fundamental-data research.

**Evaluate:** The scope of free versus paid data, geographic coverage for financial statements, fund holdings availability, and commercial terms. Some datasets are sold separately or through enterprise arrangements.

[API documentation](https://finnhub.io/docs/api) · [Pricing](https://finnhub.io/pricing) · [MCP setup](https://finnhub.io/static/finnhub-how-to-connect-mcp-server.html)

### Massive (formerly Polygon.io)

Massive specializes in detailed market-data delivery, particularly US stocks and options, with aggregates, trades, quotes, snapshots, reference records, and historical flat files. Its other product lines include futures, indices, currencies, and crypto. Company financials and ratios are also available.

**Evaluate:** Which feed is included, whether the application requires consolidated or venue-specific trades and quotes, and whether additional asset-class subscriptions or business entitlements are necessary. ETF prices and constituent portfolios are separate requirements.

[Stocks documentation](https://massive.com/docs/rest/stocks/overview) · [Historical stock coverage](https://massive.com/knowledge-base/article/how-much-historical-stock-data-does-massive-have) · [Pricing](https://massive.com/pricing) · [MCP](https://massive.com/docs/ai-tools/quickstart)

### Twelve Data

Twelve Data covers international time series across equities, ETFs, funds, FX, digital assets, and other asset classes. Its REST and WebSocket interfaces support charting, market monitoring, technical indicators, and fundamental-data workflows. Mutual fund NAV and ETF-related datasets are available under relevant plans.

**Evaluate:** Credit weights per endpoint and symbol, streaming limits, geographic and exchange coverage, fund data depth, and business-plan requirements for customer-facing display.

[API documentation](https://twelvedata.com/docs/) · [Business pricing](https://twelvedata.com/pricing-business) · [Commercial and personal usage](https://support.twelvedata.com/en/articles/5332349-commercial-and-personal-usage)

## Which financial data API should you choose?

Use this shortlist as a starting point for evaluation, not a ranking or a substitute for endpoint tests. Providers are grouped by the documented fit of their dataset families.

| Project requirement | Providers to evaluate | Key test |
| --- | --- | --- |
| Real-time US stock quotes and intraday charting | Massive, Twelve Data, EODHD, FinImpulse, FMP | Feed type, latency, supported intervals, history and rights |
| Real-time US trades and quotes | FinImpulse, Massive and other specialized exchange-data vendors | Required trade/quote feed, timestamps, delivery method and entitlement |
| International daily price history | EODHD, FinImpulse, Twelve Data, FMP | Exact exchanges, adjusted prices, delisted symbols and history |
| Company financial statements and analyst research | FMP, Finnhub, FinImpulse | Periods, restatements, statement definitions, estimates and reporting currency |
| ETF and mutual fund analytics | FinImpulse, EODHD, FMP, Finnhub, Twelve Data | Fund identifiers, NAV, holdings completeness, dates and historical snapshots |
| SEC filings and ownership research | FinImpulse, FMP, Finnhub | Individual forms, CIK mapping, accession numbers and normalized fields |
| Financial data for AI agents | All eight providers in this guide | MCP tools, authentication, REST access, tool-output validation and plan limits |
| Technical indicators or lightweight prototypes | Alpha Vantage, Twelve Data, FinancialData.net | Free quota, API functions and upgrade cost |
| No-code financial data workflows | FinImpulse and providers with suitable automation integrations | Native actions, scheduling, pagination, cost and authentication |

### Example: Building a financial research agent

A research agent investigating an earnings release may need a corporate calendar, financial statements, analyst expectations, SEC filing references, reported revenue segments, news, and stock prices around the event. A provider that returns only a price snapshot cannot supply all of this context.

For a FinImpulse-based workflow, the application can use the [SEC filing search](https://developers.finimpulse.com/v1/sec-filings/events/) to identify relevant documents, retrieve [revenue segments](https://developers.finimpulse.com/v1/sec-filings/revenue-segments/) or [8-K current reports](https://developers.finimpulse.com/v1/sec-filings/current-reports/), and combine those records with [financial statements](https://developers.finimpulse.com/financial-statements/) and [price history](https://developers.finimpulse.com/v1/histories/).

The same data platform is accessible through REST and MCP. If exact numerical consistency matters, developers can validate an agent's output programmatically against the corresponding REST API data, taking into account timestamps, currencies, reporting periods, and any calculations performed by the agent. MCP access alone does not guarantee that an AI-generated answer is numerically accurate.

### Example: Comparing ETF holdings over time

An ETF research application needs portfolio snapshots at two distinct reporting dates, rather than a single current holdings list. Retrieve the available snapshot dates, request the composition for both dates, and compare security identifiers and weights. Differences between snapshots represent changes in reported holdings; they do not necessarily identify the date or cause of an actual transaction.

FinImpulse documents a [holdings dates endpoint](https://developers.finimpulse.com/v1/holdings/history/dates/) and [historical ETF holdings endpoint](https://developers.finimpulse.com/v1/holdings/history/). Comparable workflows with other providers should be tested using the same funds and reporting dates.

## Developer evaluation checklist

Before choosing a financial data API, test an identical workload with each shortlisted provider. For example, select several US and non-US equities, an ETF, a mutual fund, and a filer identified by CIK. Keep the request parameters, date ranges, and required fields consistent.

| Dimension | What to verify |
| --- | --- |
| Asset identification | Symbol, exchange, currency, share class, identifiers and duplicate listings |
| Market data | Feed source, timestamps, delays, adjusted prices, intraday intervals and market-session handling |
| Historical coverage | Earliest accessible date per asset, missing dates, corporate actions and delisted assets |
| Fundamentals | Fiscal period, reported vs standardized values, units, restatements and missing fields |
| Fund composition | Full vs top holdings, reporting dates, identifiers, historical snapshots and NAV |
| Regulatory records | Form type, accession number, CIK, original document, filing date and parsed fields |
| API behavior | Authentication, schema consistency, pagination, error responses, concurrency and rate-limit headers |
| AI integration | MCP tool coverage, authentication, API quotas, citations and numerical verification |
| Cost | Request weights, bandwidth, additional usage, streaming quotas and data-specific fees |
| Licensing | Internal use, external display, redistribution, caching, AI use and required exchange or vendor rights |

Measure actual response latency and completeness in your environment. A provider's stated delivery latency, historical depth, or number of endpoints is not a performance benchmark for your application.

## Commercial use and data licensing

There are at least three separate issues to evaluate when using financial data in a production application:

1. **Platform access:** The contractual right to call the API and use the provider's software or technology services.
2. **Market-data rights:** Any applicable exchange, vendor, publisher, fund administrator, or other third-party entitlements.
3. **Delivery to other users:** Permission to display data in a product, redistribute raw data, expose a customer-facing API, or use data for other restricted purposes.

A public monthly subscription should not be interpreted as automatically granting all three. The provider may permit display under its own terms while separate source-specific rights still apply. Confirm the contractual and licensing requirements of your own implementation before deployment. Pricing tables in this guide do not certify that an application is compliant.

## Frequently asked questions

### What are the best financial data APIs for developers in 2027?

Alpha Vantage, EODHD, FinancialData.net, FMP, FinImpulse, Finnhub, Massive, and Twelve Data are candidates for different development requirements. Compare specific datasets, asset coverage, integration methods, and commercial rights instead of relying on an overall ranking.

### Which API provides global stocks, ETFs, and mutual funds?

FinImpulse, EODHD, FMP, Finnhub, and Twelve Data document coverage across these instrument categories, and FinancialData.net also offers fund datasets. Coverage does not imply identical NAV, holdings, financial statement, or history availability for every asset.

### Which financial data APIs offer real-time US stock prices and intraday history?

Massive, Twelve Data, EODHD, FinImpulse, FMP, Finnhub, and Alpha Vantage document real-time or intraday offerings; consult their specific price and history products. Check the actual feed, entitlement, quote or trade type, bar intervals, and historical lookback before implementation.

### Which API provides historical ETF holdings?

FinImpulse documents separate endpoints for available ETF holdings snapshot dates and historical holdings. Other providers should be checked for date-specific snapshots rather than only current fund composition or institutional Form 13F holdings.

### Which financial data APIs provide SEC EDGAR data?

FinImpulse, FMP, EODHD, Finnhub, and Massive offer filing or SEC-derived data in different forms. FinImpulse includes filing discovery, CIK search, Form 4, Form 13F, Form 8-K, 10-K/10-Q revenue segments, and Schedules 13D/13G. Evaluate the exact form and required parsed fields. For direct public filing access, see the [SEC EDGAR APIs](https://www.sec.gov/search-filings/edgar-application-programming-interfaces).

### Can I connect a financial data API to ChatGPT, Claude, or another AI client?

Yes. Providers in this comparison document MCP offerings, which allow compatible AI clients to request supported financial data using tools. Authentication, endpoint coverage, and available client features vary. A REST API remains useful for programmatic validation and custom applications.

### What is the difference between real-time prices and intraday OHLCV?

Real-time prices describe how recently the latest market value is delivered. Intraday OHLCV describes aggregated open, high, low, close, and volume records within a trading day. A provider may deliver both, but bar intervals, feed delays, history, and access rights must be checked independently.

### Can I use a free financial data API in a commercial application?

It depends on the provider's terms, dataset restrictions, and applicable third-party rights. Some free plans are expressly limited to non-commercial use. Even when the platform permits commercial display, the developer may need separate market-data entitlements. Verify the requirements for the specific application.

## Maintaining this comparison

This guide is maintained by FinImpulse. Corrections and updates can be proposed through GitHub issues or pull requests with links to official documentation. Updates should identify the affected provider, dataset or plan, and the date the source was checked. Reported product capabilities are not independently measured unless a reproducible test and its results are included.

For FinImpulse API documentation and integration guides, visit [developers.finimpulse.com](https://developers.finimpulse.com/).

For a comparison of MCP servers, see the companion guide: [Best Financial Data MCP Servers for AI Agents in 2027](https://github.com/finimpulse/financial-data-mcp-servers-comparison).
