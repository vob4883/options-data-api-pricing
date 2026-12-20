# Cheapest Options Data API: Is $12 a Month Enough, Why Do Big Chains Cost More, and Which Plan Fits Your Project? (All Six Plans Compared)

MarketData.app's Starter plan, at **$12/month billed annually ($144/year)**, is the least expensive plan I could verify that returns current-chain implied volatility and full Greeks. Trader costs $360/year ($30/month) and adds real-time option chains for non-professionals. The part that surprises people is the billing: MarketData.app charges by the contract returned, not by the request, so a 500-contract SPY expiry costs 500 credits while a dated historical pull of the same size costs about one. That single rule decides whether the cheap plan is genuinely cheap for your workload.

Below: every plan on the pricing page, the credit math done out loud, the annual-versus-monthly gap, and the cases where a different vendor is the better buy.

## Quick picks for three kinds of reader

> **Just need chains with Greeks for research, and 15-minute delay is fine** → Starter, $12/mo billed annually.
> **Need live chains for a trading bot or an intraday screen** → Trader, $360/yr ($30/mo) or $75 month to month.
> **Pulling bulk data all day, or reselling/displaying the data** → Quant at $125/mo or Prime at $250/mo for throughput; Commercial from $333/mo if the data leaves your own desk.

👉 [Compare all six plans and current prices](https://www.marketdata.app/marketdata/aff/go/frvpsa)

## All MarketData.app plans, as listed on the pricing page

| Plan | Price and billing | Credit allowance | Data and history | Sign up |
| --- | --- | --- | --- | --- |
| **Free** | $0 | 100 credits/day | 1 year history, options delayed 24h, standard endpoints | [ Free tier](https://www.marketdata.app/marketdata/aff/go/frvpsa) |
| **Starter** | $12/mo billed annually ($144/yr) | 10,000 credits/day | 5 years history, options delayed 15 min, real-time stock prices, premium endpoints | [ Starter annual](https://www.marketdata.app/marketdata/aff/go/frvpsa) |
| **Trader** | $75/mo, or $360/yr ($30/mo) | 100,000 credits/day | No limit on historical data, real-time options for non-professionals | [ Trader](https://www.marketdata.app/marketdata/aff/go/frvpsa) |
| **Quant** | $125/mo, monthly only | 10,000 credits per minute | No limit on history, real-time, internal use, 7-day support | [ Quant](https://www.marketdata.app/marketdata/aff/go/frvpsa) |
| **Prime** | $250/mo, monthly only | 100,000 credits per minute | No limit on history, real-time, internal use, 7-day support | [ Prime](https://www.marketdata.app/marketdata/aff/go/frvpsa) |
| **Commercial** | $333/mo billed quarterly for 6 months, $666/mo for the next 6, then $999/mo | Not published | Public display rights, 14-day free trial | [ Commercial](https://www.marketdata.app/marketdata/aff/go/frvpsa) |

Two footnotes matter. MarketData.app publishes Starter as an annual rate; the monthly figure wasn't listed on the pages I checked. Quant and Prime have no annual option at all, so there is no discount to chase on those two. The Google Sheets add-on works on every tier, including Free with 100 formulas a day.

A detail worth flagging before you compare: directories that list MarketData.app as "from $30/mo" are quoting the Trader annual rate divided by twelve. That is not the entry price. The entry price is $12/mo on an annual commitment, or $75/mo on Trader if you pay monthly.

## Why "cheapest" is really three different questions

The lowest monthly sticker, the lowest annual outlay, and the cheapest plan that includes recorded bid/ask quotes produce three different answers, and most comparison lists blend them.

**Cheapest monthly sticker.** MarketData.app Starter at $12/mo annual, then Massive's Options Starter at $29/mo (15-minute delayed snapshots, current Greeks and IV, no call metering on paid plans), then ThetaData Options Value at $40/mo.

**Cheapest plan with real recorded quotes.** ThetaData's Options Standard at $80/mo is where "every NBBO quote reported by OPRA" appears; Massive puts quotes on Options Advanced at $199/mo. If your backtest asks whether a spread would have filled, the cheaper tiers can't answer it, because they sell snapshots or model prices rather than both sides of the quote.

**Cheapest in practice for your request pattern.** This is where MarketData.app differs from the flat-rate vendors. Massive's paid plans and ThetaData don't meter requests, they cap requests per minute or concurrency (2, 4 and 8 parallel requests across ThetaData's three tiers). MarketData.app meters credits, which rewards small, filtered requests and punishes full-chain scans.

A worked example from a third-party test shows why the time convention matters as much as the price: on one QQQ spread configuration, pricing fills at the mid produced a profitable result, and repricing the same trades at the bid/ask turned it into a loss. Cheap data that can't express the spread can still produce an expensive conclusion.

## The credit math, spelled out

MarketData.app's own documentation and a third-party trial record give enough detail to model your bill:

- **Current chain: 1 credit per contract returned.** A 200-contract expiry costs 200 credits. Trader's 100,000 daily credits cover roughly 500 full chains of that size per day, or five chains if each one runs 20,000 contracts.
- **Dated (historical) request: 1 credit per 1,000 contracts.** On December 10, 2026, a dated 30,366-contract SPX chain cost 31 credits in a third-party test. The same request against the current chain would have cost 30,366.
- **The `columns` parameter changes the bill.** Dropping `bid`, `ask`, `mid` and `last` took a 10-contract current chain from 10 credits to 1 in the same test. If you only need IV and Greeks, you can cut a current-chain pull by an order of magnitude.
- **Cached mode returns a whole chain for 1 credit**, and it is a paid-plan feature. It was refused during the trial.
- **Multiple tickers in one request cost one credit each**, so batching symbols doesn't reduce the count.

The practical reading: current-chain work is the expensive mode, historical work is cheap. A screen that refreshes 50 symbols with 300 contracts each every minute is 15,000 credits a minute, which no self-service tier absorbs. A nightly job pulling dated chains for 200 symbols at 500 contracts each is 100 credits for the entire run.

👉 [Start on Starter if your chains are small and your pulls are dated](https://www.marketdata.app/marketdata/aff/go/frvpsa)

## What the free tier actually covers

Free is 100 credits a day with options delayed 24 hours and one year of history. Run it through the rules above and you get two very different capacities:

- Current chain, full columns: **100 contracts per day.** That is one modest expiry, once.
- Dated chain, filtered columns: **up to 100,000 contracts per day** in theory, though the one-year history cap and the 24-hour delay limit what you can ask.

So Free is a shape-testing tier. It answers "does this API return the fields I need in the format I want" and not much else. If your project needs a daily scan of a 500-name universe, Free runs out on the first name.

## Annual versus monthly, and what happens in year two

Trader is the clearest case. Paying monthly costs $75 × 12 = **$900** over a year. The annual rate is **$360**, or $30/mo. That is $540 saved, and it's the difference between a plan that looks mid-priced and one that undercuts ThetaData's $40/mo entry tier.

Starter's annual rate of $12/mo comes to $144 for the year, which is less than four months of Trader at the monthly rate.

The renewal story is straightforward: the discount is attached to annual billing, not to a first-year promotion, so year two costs the same as year one. No teaser rate that doubles at renewal. Quant and Prime go the other way and offer no annual billing, so their $125 and $250 monthly figures are what you pay every month.

Refunds and trials are handled differently by plan type. Self-service plans come with a free trial that excludes real-time data, because exchange rules block real-time access for non-professional trial users. The pricing FAQ offers a full refund if you cancel a monthly subscription within two weeks. Commercial has its own 14-day trial.

👉 [Check Trader's annual rate against the monthly price](https://www.marketdata.app/marketdata/aff/go/frvpsa)

## How the alternatives stack up

| Vendor | Entry paid plan | Price | What that tier includes | Where recorded quotes start |
| --- | --- | --- | --- | --- |
| Massive | Options Starter | $29/mo ($288/yr) | 15-min delayed snapshots, current Greeks and IV, no call metering | Options Advanced, $199/mo |
| ThetaData | Options Value | $40/mo ($384/yr) | Real-time snapshots, 1-minute bars from Jan 2020, no Greeks, no streaming, Terminal required | Options Standard, $80/mo |
| ORATS | Delayed Data API | $199/mo | 15-min delayed, daily history from 2007, Greeks and IV from a smoothed surface, 20,000 requests/mo | Not sold as raw quote history |
| Databento | OPRA Standard | $199/mo | 1 year of L1 top-of-book, institutional format; Plus at $1,500/mo and Unlimited at $4,000/mo are annual contracts | L1 from Standard, or pay-as-you-go |
| Alpha Vantage | Premium | $49.99/mo | 75 requests/min, full chains with Greeks back to 2008 | Included |

Two billing quirks in that table are easy to miss. Databento's streaming pulls are billed per outbound byte, while batch downloads are charged once and can be re-downloaded for 30 days. ORATS collects its end-of-day data 14 minutes before the close and smooths it to avoid wide spreads, which means its "EOD" is not the closing quote. Neither is wrong; both change what your backtest means.

ThetaData's Greeks come from per-contract Black-Scholes with dividends ignored unless you supply them, and SOFR as the default rate. ORATS derives its Greeks from a smoothed, arbitrage-free surface across every strike. If you're comparing IV across strikes, those two methods won't agree, and price isn't the reason.

## Who shouldn't buy MarketData.app

**Tick-level NBBO replay.** ThetaData Standard at $80/mo is the cheapest verified route to recorded quotes with first-order Greeks, and Pro at $160/mo adds second- and third-order Greeks plus history back to June 2012. MarketData.app's historical Greeks are built from the 4:00 PM ET closing mid, which is a different object from a recorded quote stream.

**A cleaned volatility surface going back to 2007.** ORATS starts at $199/mo and includes forecasts and earnings analytics that MarketData.app doesn't sell.

**Institutional OPRA depth.** Databento's Standard plan is the entry point there, and full-depth history sits behind annual Plus or Unlimited contracts.

**Redistribution or public display.** Free, Starter, Trader, Quant and Prime are all licensed for internal use. The Commercial ladder starts at $333/mo billed quarterly, steps to $666/mo for the second half-year, then $999/mo.

## Before you check out

**Test historical Greeks with a dated request, not a current one.** A third-party trial on November 24, 2026 returned null Greeks on dated requests. By December 10 the same request type returned data, and the November 30 changelog says historical Greeks are now calculated from each session's 4:00 PM closing chain back to July 1, 2010, included on every plan as far as that plan's history reaches. That last clause is the catch: reaching 2010 requires Trader or above, since Starter stops at five years and Free at one. Paid plans can also switch between Bjerksund-Stensland, Black-Scholes-Merton, Cox-Ross-Rubinstein and Barone-Adesi-Whaley.

**Confirm the licence covers your use.** Internal use only on every self-service tier. If a chart, dashboard or client report leaves your machine, you need Commercial.

**Budget the trial correctly.** Real-time data is excluded from self-service trials, so a trial tells you about field coverage, history depth and credit consumption, not about live latency.

👉 [Open a trial and run one dated chain before paying](https://www.marketdata.app/marketdata/aff/go/frvpsa)

## The decision rule

Free if you're checking response shapes and need fewer than 100 contracts a day. Starter at $12/mo annual if you want five years of history, current Greeks and IV, and can live with a 15-minute delay on options. Trader at $360/yr if you need live chains and unlimited history and your daily pulls stay under 100,000 contracts. Quant or Prime if your bottleneck is credits per minute rather than credits per day, and accept that neither offers an annual discount. Commercial the moment the data is shown to anyone outside your team.

For most solo projects the answer sits between Starter and Trader, and the deciding question is whether 15 minutes of delay breaks the thing you're building. If it doesn't, $144 a year buys the same Greeks and IV that the $75 monthly plan returns.

👉 [Pick your plan on MarketData.app](https://www.marketdata.app/marketdata/aff/go/frvpsa)
