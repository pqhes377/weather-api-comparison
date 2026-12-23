# Weather API: How to Pick the Right One — Weatherstack Plans and Pricing, Plus an Honest Comparison with the Big Free Options

Most "best weather API" lists read like they were written before the author checked a single price page. So let's do this differently. If you have a non-commercial project, the right answer today costs $0 and doesn't even need an API key — Open-Meteo will serve you 10,000 calls a day for free. But if you're building something commercial that needs a plain, predictable JSON weather feed with a cheap entry tier, that's where Weatherstack (an APILayer product, run from Vienna) keeps coming up — and where it makes sense to look closely at what each plan actually unlocks before you pick one.

This page covers all of it: the full current Weatherstack plan lineup with prices, what each tier does and doesn't include, the fine print that most reviews skip, and a fair comparison against Open-Meteo, OpenWeatherMap, WeatherAPI.com and Google's Weather API — including the scenarios where those competitors are simply the better pick.

## Weatherstack at a glance

Weatherstack is a REST API that returns real-time conditions, historical weather, forecasts, marine data and location autocomplete as plain JSON over HTTPS. It's operated by apilayer Data Products GmbH, an Austrian company registered in Vienna, and it's been selling under the Weatherstack name since 2016 as part of APILayer's catalog of utility APIs. The provider claims 99.9% average uptime over the past 12 months with a public status page, and says its data comes from some of the largest weather station networks and data providers in the world.

The pricing model is simple: you pick a monthly call volume, pay a flat price, and every endpoint has a plan threshold that decides whether you can call it. No usage-based surprises unless you go over your quota on a paid plan.

## Every Weatherstack plan, side by side

These are the plans as published on the official pricing page. Paid tiers get a discount when billed yearly.

| Plan | Price | Calls per month | What it adds | Get it |
| --- | --- | --- | --- | --- |
| Free | $0 / month | 100 | Real-time weather, HTTPS, location query — non-commercial only, no support | [Sign up free via APILayer](https://apilayer.com?fpr=li-5f6bd9) |
| Standard | $9.99 / month ($8.99 billed yearly) | 50,000 | Commercial use, location search & autocomplete, hourly data, full historical archive, marine data | [Start with Standard](https://apilayer.com?fpr=li-5f6bd9) |
| Professional | $49.99 / month ($43.99 billed yearly) | 300,000 | 7-day forecasts, 40+ languages, bulk queries | [Upgrade to Professional](https://apilayer.com?fpr=li-5f6bd9) |
| Business | $99.99 / month ($84.99 billed yearly) | 1,000,000 | 14-day forecasts, everything unlocked | [Go Business](https://apilayer.com?fpr=li-5f6bd9) |
| Enterprise | Custom quote | Custom | Custom SLAs and commercial terms | [Request Enterprise](https://apilayer.com?fpr=li-5f6bd9) |

Two things worth knowing before you commit:

- **Overage is billed, not blocked.** All paid tiers charge per call beyond the monthly quota — roughly $0.0008 per extra call on Standard. You'll get usage alerts at 75%, 90% and 100% of your allowance, which is a decent safety net.
- **Prices are in US dollars.** If you're budgeting in euros or pounds, your effective cost moves with the exchange rate.

If you already know Standard at $9.99 is what you need, you can grab a key right away: 👉 [get a Weatherstack API key on APILayer](https://apilayer.com?fpr=li-5f6bd9). The key lands in your dashboard and you can test every endpoint from the browser before writing any code.

## What each plan actually unlocks

The plan gates matter more than the call counts, because the endpoints are tiered:

- **/current** — real-time conditions for any location. Free and above.
- **/historical** — weather for specific dates or date ranges, going back to 2008 depending on plan. **Standard and higher only.**
- **/forecast** — multi-day forecasts. Professional and above (7 days at Professional, 14 at Business).
- **/marine** — tide and marine weather by coordinates. Standard and above.
- **/locations** — autocomplete by city name, region, ZIP code or IP address. Standard and above.

A few behavioral details from the official documentation that are easy to trip over:

- Each location/date pair in a bulk request consumes one API call, so a bulk query for 50 cities costs 50 calls, not one.
- Units are controlled with a `units` parameter (`m` metric, `s` scientific, `f` Fahrenheit).
- Localized weather descriptions come from a `language` parameter — but here's the quirk almost nobody mentions: leaving the parameter out gives you English, while explicitly setting `language=en` returns error 605. Small thing, but it will confuse you at 11 pm if you don't know it's coming.
- There's a debug mode (`format=1`) that pretty-prints JSON — useful while developing, worth disabling in production.
- The API supports a 40-language option, but multilingual descriptions only unlock at Professional.

## Who each plan is really for

The free tier gives you 100 calls a month. Let's be honest about that number: it's a demo allowance, not a working one. It exists so you can validate the response format and then upgrade. If your app does anything user-facing, 100 calls a month lasts about one afternoon.

**Standard ($9.99) is the plan most people should buy.** 50,000 calls a month with commercial rights, plus everything that makes the API actually useful in production: historical data, marine, location autocomplete. For a small commercial app or a site widget, this is the tier that justifies itself.

**Professional ($49.99) is where forecasts appear.** If your product needs a 7-day forecast, this is the floor. You also get bulk queries and the 40-language option here.

**Business ($99.99)** exists mainly for the 14-day forecast and the million-call volume. If you need both, the math works; if you only need one, check whether 300,000 calls at Professional covers you first.

## How it compares — fairly

No single weather API wins everything. Here's the landscape as it stands right now, with the trade-offs stated plainly.

**Open-Meteo — the best free option, full stop, for non-commercial use.** No API key, no signup, up to 10,000 free daily calls for non-commercial purposes, data under CC BY 4.0 (attribution required), aggregating 30+ weather models from ECMWF, NOAA, DWD, Météo-France and others at up to 1 km resolution. Its historical depth is unmatched: hourly ERA5 reanalysis data back to 1940, plus archives of past forecasts for machine-learning work. It's also open source under AGPLv3, so you can self-host for unlimited calls. **If your project is non-commercial, stop reading and use Open-Meteo.** Its model is different, though: commercial use or higher volumes require a subscription, and you're picking variables from a multi-model system rather than a single curated feed.

**WeatherAPI.com — the most generous free commercial tier.** 100,000 calls a month, no credit card, commercial use explicitly allowed, with a 3-day forecast on the free plan, historical data from 2010 onwards (full archive at Business), air quality, astronomy, alerts and even an official MCP server for AI integrations. Paid plans start at $7/month. Average response time is stated at around 200 ms with 99.99% uptime over the last 90 days. **If you want a broad feature set (radar, tides, sports events, IP lookup) with a real free tier, this beats Weatherstack on generosity.** Weatherstack's counterargument is price predictability and simplicity: flat tiers, one plain JSON format, no feature sprawl.

**OpenWeatherMap — the incumbent with the longest data history.** The One Call subscription bundles current conditions, short-term precipitation forecasts down to 1 minute, hourly timelines going back to 1979, daily forecasts up to 18 months ahead, and national weather alerts, with 1,000 free calls daily. Beyond One Call, its broader catalog quotes 10 million calls for $40 (about $0.000004 per request). **If you need very deep history (1979) or ultra-long-range daily forecasts, OpenWeatherMap has them; Weatherstack tops out at 2008 historical and 14-day forecasts.**

**Google Weather API — best when you're already inside Google Maps Platform.** It offers current conditions, hourly forecasts up to 240 hours, daily forecasts up to 10 days, a 24-hour lookback, and severe-weather alerts, queried by latitude/longitude. Note that it doesn't return air quality or PM2.5/PM10 — that lives in Google's separate Air Quality API. **It's a natural add-on for route weather overlays on top of Google Maps, but it's not a standalone weather data platform, and its history window is shallow (24 hours).**

### Quick decision table

| Your situation | Best pick |
| --- | --- |
| Non-commercial project, hobby or research | Open-Meteo (free, no key) |
| Commercial app, want free tier with real volume | WeatherAPI.com |
| Need history back to 1979 or 18-month daily forecasts | OpenWeatherMap |
| Building weather into Google Maps routes | Google Weather API |
| Commercial, want a cheap flat tier and dead-simple JSON | Weatherstack |

That last row is the honest case for Weatherstack: it doesn't win on free allowance or data depth, but at $9.99 a month for 50,000 commercial calls with historical and marine data included, its entry paid tier undercuts most of the market for straightforward commercial use — and the tier ladder up to 14-day forecasts at $99.99 is predictable, with no per-feature upsells beyond the endpoint gates.

## The renewal question, answered up front

Since this article contains affiliate links, here's exactly how that works: if you buy through the links here, I earn a commission. It doesn't change your price. And the reason I'm comfortable recommending Weatherstack despite the stronger free tiers elsewhere is that its pricing is flat and transparent — $9.99/$49.99/$99.99 month to month, or the discounted yearly equivalents ($8.99/$43.99/$84.99), with overage charged per call and alerts at 75/90/100% of quota. When your renewal bill arrives, it should match exactly what the table above showed you before you bought. If your usage grows past a tier's sweet spot, you upgrade in the dashboard; if it shrinks, you know precisely what you're paying for next cycle.

## Getting started

The whole flow takes minutes: sign up, grab your key from the dashboard, and test a request like this:


https://api.weatherstack.com/current?access_key=YOUR_KEY&query=London&units=m


You'll get current temperature, feels-like, wind, pressure, humidity and more as flat JSON — easy to parse in any language. One tip from the docs: skip the `language` parameter entirely if you want English responses, since explicitly setting `language=en` throws error 605.

Ready to pick a plan? 👉 [View Weatherstack's plans and get your API key on APILayer](https://apilayer.com?fpr=li-5f6bd9). Start on Free to validate the response format, then move to Standard the same day if you're going commercial — the key stays the same.
