---
name: stockbroking-analysis
description: Framework, benchmark ranges and checklist for analysing an Indian stockbroker or capital-markets intermediary — discount/digital brokers (Groww, Angel One, 5paisa) and full-service/diversified brokers (Motilal Oswal, IIFL Capital, Nuvama, Anand Rathi, Geojit). Use when a broker is discussed or broker metrics come up (active clients, ARPU, F&O dependence, MTF book, partner payout, client funds). Not for banks, NBFCs or AMCs.
---

# Stockbroking Sector — Analysis Guide & Benchmarks (India)

> **Purpose:** A reusable framework for analysing any listed Indian stockbroker. For each metric it explains what it means, how to calculate it, what "good" looks like, and what to watch out for.
> Benchmarks are split by **broker type**: **discount / digital brokers** vs **full-service / diversified brokers**. Their business models differ, so the same number means different things for each.
> The bands are anchored to industry data from ICRA, CRISIL and CareEdge reports (FY24–FY26) and to brokers' own guidance. The cut-offs are judgement calls; tweak them to your taste.

---

## 1. How a broker makes money (the big picture)

A broker is the middleman between investors and the stock exchanges (NSE, BSE, MCX). It earns from:

| # | Revenue stream | What it is | Stability |
|---|---|---|---|
| 1 | **Brokerage — F&O** | Per-order fee (often flat ~₹20) on futures & options trades | Volatile; highly exposed to SEBI rules |
| 2 | **Brokerage — cash / delivery / commodities** | Fees on buying and selling shares and commodities (delivery is often free at discount brokers) | Medium |
| 3 | **Interest income — MTF (Margin Trading Facility)** | Lending clients money to buy shares, at ~15–18% a year, with the shares held as security | Fairly steady; adds credit and funding risk |
| 4 | **Interest income — float** | Interest earned on client cash and margin parked with exchanges or in FDs | Steady; depends on interest rates |
| 5 | **Distribution** | Commissions from selling mutual funds, insurance, loans and IPO applications | Steady, growing |
| 6 | **Other** | Depository (demat) fees, subscriptions, wealth/asset management | Steady |

```
Gross revenue (all streams above)
 − Fees & commission paid to partners (authorised persons / sub-brokers)
 − Finance cost (interest on money borrowed to fund MTF)
 = Net revenue (Net operating income)
 − Employee cost, marketing / client acquisition, technology, other opex
 = Operating profit (EBDAT / EBITDA)
 − Depreciation, tax
 = Net profit
```

### Two business models

| | Discount / digital brokers | Full-service / diversified brokers |
|---|---|---|
| Examples (listed) | Groww (Billionbrains Garage Ventures), Angel One, 5paisa | Motilal Oswal, IIFL Capital, Anand Rathi Share & Stock Brokers, Geojit, Nuvama, Choice International, Share India, Monarch Networth |
| Not listed | Zerodha, Upstox, Dhan | ICICI Securities and Kotak Securities (now inside their parent banks) |
| How they win clients | App, digital marketing, referrals | Branches, relationship managers, partner networks |
| Pricing | Flat low fee; free delivery | % of trade value; higher |
| Revenue mix | Heavy on F&O and MTF | Spread across broking, wealth, asset management, investment banking, lending |
| Cost structure | Mostly fixed (tech); high operating leverage | People-heavy; high cost-to-income |
| Sensitivity to F&O rules | High | Lower |

> **Proprietary traders** (who trade their own money) are a separate category. They make up about 60% of market volumes but are a different business, so this guide doesn't cover them.

---

## 2. Key regulatory and market dependencies

1. **SEBI's F&O rules (late 2024 onwards):** bigger minimum contract sizes, one weekly expiry per exchange, upfront collection of option premium, and removal of calendar-spread benefits on expiry day. SEBI's own studies found about 9 in 10 individual F&O traders lose money. Average daily options contracts fell from about 70 crore (Q2 FY2025) to 21 crore (Q1 FY2026), then partly recovered.
2. **"True to label" exchange charges:** exchanges must charge every broker the same fee. This ended the volume-slab rebates that brokers used to keep as income.
3. **STT increases** on F&O raise traders' costs and reduce volumes.
4. **Rules on client money:** brokers can't use client cash for themselves, and must pass idle client funds back regularly ("running account settlement"). This limits float income.
5. **Market cycle:** retail activity rises in bull markets and falls sharply in corrections. NSE active clients fell from 4.92 crore (FY25) to 4.57 crore (FY26) before recovering.
6. **Interest rates:** these affect both MTF yields and funding costs, and float income.
7. **MTF funding:** brokers fund MTF mainly with commercial paper and bank loans. If money markets tighten, funding costs rise.

**ICRA's sensitivity estimate (October 2024):** a ~30% fall in F&O volumes after the SEBI measures "cannot be ruled out", and brokers would need roughly a **25% hike in F&O pricing** to offset it. Brokers with a diversified mix earn **10–20% of income from F&O**, so they would be hit less.

---

## 3. Client metrics

### 3.1 Active clients and market share

**What it is:** Clients who traded at least once in the last 12 months (NSE's definition), not just accounts opened. NSE publishes broker-wise active clients every month.

```
Active client market share = Broker's NSE active clients / Total NSE active clients
```

**Example:** Total NSE active clients are 4.6 crore and a broker has 70 lakh, so its market share is about 15%.

**How to read it:**
- Look at the **trend month to month**. Gaining share is the best sign that a broker is winning.
- Active clients fall quickly in weak markets, so compare share, not just absolute numbers.
- The market is concentrated: the top 3 brokers hold about 59% of active clients, and the top 5 discount brokers about 65%.

### 3.2 Activation rate

**What it is:** The share of registered or total users who are actually active.

```
Activation rate = NSE active clients / Total registered clients
```

**Example:** 4 crore registered users and 70 lakh active clients means about 17.5% activation. Most sign-ups never trade or go dormant.

**How to read it:** Higher is better. A broker adding lots of accounts while its active clients fall is buying "optical" growth. Watch whether new clients actually start trading.

### 3.3 Client acquisition cost (CAC) and payback

**What it is:** What the broker spends (ads, referral rewards, partner payouts) to win one new client.

```
CAC = Marketing + acquisition spend / New clients acquired
Payback period = CAC / Monthly revenue per new client
```

**Example:** CAC of ₹1,000 and monthly revenue of ₹100 per client means the cost is paid back in 10 months.

**How to read it:** Lower CAC and faster payback are better. Brokers that grow mainly through their app and word of mouth have structurally lower CAC.

---

## 4. Revenue quality

### 4.1 ARPU (Average Revenue Per User)

**What it is:** How much a broker earns from one active client in a year.

```
ARPU = Total revenue (annual) / Average active clients
```

**Example:** ₹100 crore of revenue from 10 lakh active clients gives an ARPU of ₹1,000 per client per year.

**How to read it:**
- Shows the **quality of customers**. A smaller broker with high-value clients can out-earn a bigger one.
- Check **where ARPU comes from**. A high ARPU driven by F&O can fall fast when the rules change; ARPU from MTF, distribution and wealth is steadier.
- Falling ARPU means clients are trading less or fees are being pushed down.
- Compare ARPU only between brokers with a similar model, and track the trend.

### 4.2 Revenue mix and F&O dependence

**What it is:** How much of total revenue comes from F&O broking vs steadier sources.

```
F&O dependence = F&O broking revenue / Total gross revenue
```

**Example:** Out of ₹100 of revenue, ₹70 from F&O and ₹30 from MTF interest, distribution and other services means F&O dependence of 70%. A broker at 40% is much safer.

**How to read it:** Lower is safer. A **rising share** from MTF interest, distribution and wealth products is a good sign. Watch how companies define "broking"; some only give F&O's share *within* broking, so convert it to a share of total revenue.

### 4.3 Partner payout (fees & commission expense)

**What it is:** The share of brokerage paid out to authorised persons (sub-brokers) who bring in and service clients. Partners typically keep 50–70% of the brokerage their clients pay, for as long as those clients trade.

```
Partner payout ratio = Fees & commission expense / Gross broking revenue
Net broking revenue  = Gross broking revenue − Fees & commission expense
```

**Example:** Gross broking revenue of ₹100 with ₹25 paid to partners leaves ₹75 of net broking revenue.

**Accounting:** The full brokerage is booked as revenue, and the partner's share appears as an **expense** ("fees and commission expense"). Companies usually don't split this line further.

**How to read it:** Lower is leaner. A high payout isn't automatically bad if partners reach clients (for example in small towns) that the app can't, or if the company uses them to sell extra products. Look at the trend in the direct vs assisted share of net broking revenue.

---

## 5. Profitability and efficiency

### 5.1 Operating (EBDAT / EBITDA) margin

**What it is:** The share of revenue left after running costs (staff, tech, marketing, partner payouts), before depreciation and tax.

```
Operating margin = Operating profit (EBDAT) / Total revenue
```

**Example:** ₹100 of revenue minus ₹55 of costs leaves ₹45, so the margin is 45%.

**How to read it:** Discount brokers run high margins because most costs are fixed: adding one more app user costs very little. That **operating leverage cuts both ways**: when revenue falls, profit falls much faster. Watch for one-off costs (for example big sports sponsorships) and for "new business" losses.

### 5.2 Cost-to-income ratio

```
Cost-to-income = Operating expenses / Net revenue
```

The inverse view of operating margin. Full-service brokers run much higher ratios because of their people and branch costs.

### 5.3 Net profit margin (PAT / Net operating income)

```
PAT margin = Net profit / Net operating income
```

**Industry reference (ICRA):** PAT/NOI was **46% in FY2024** (a record, against a 5-year average of 39%), **36% in FY2025** (against a 5-year average of 34%), and contracted by ~500 bps in H1 FY2026.

### 5.4 Return on Equity (ROE)

```
ROE = Net profit / Average shareholders' equity (net worth)
```

**Industry reference (ICRA):** industry ROE was **29% in FY2024**, a record year. Asset-light discount brokers earn the highest ROEs. Brokers that hold lots of capital (for lending or regulatory reasons) earn less.

**Caution:** ROE can be boosted by borrowing heavily to fund MTF. Check it together with the gearing in Section 6.

---

## 6. Balance sheet

### 6.1 Own cash vs client money

**What it is:** A broker's balance sheet shows large cash and bank balances, but a big part of that is **client money** (cash parked by clients and margin placed at exchanges), not the broker's own spare cash.

**How to separate them:**
- **Trade payables / amounts owed to clients** ≈ client money.
- **Own free cash** ≈ cash and bank balances − client money. Some brokers report their own "cash balance" separately in shareholder letters.
- Bank balances "other than cash and cash equivalents" are mostly FDs, often pledged with exchanges as margin.

**How to read it:** Look at **own free cash and net worth** to judge strength, not the headline bank balance.

### 6.2 Client funds / assets under custody (AUC)

**What it is:** The total value of cash and securities that clients hold with the broker.

**How to read it:** Rising client funds means customers trust the broker and are staying, even in quarters when trading slows. It also means more float income and more cross-sell potential (MTF, mutual funds, wealth products).

### 6.3 MTF book, yield and gearing

**What it is:** The loan book of margin funding to clients.

```
MTF yield  = MTF interest income / Average MTF book       (typically ~15–18%)
MTF spread = MTF yield − Cost of borrowing
Gearing    = Total borrowings / Net worth
```

**Example:** An MTF book of ₹100 earning 16% and funded at 9% gives a spread of 7%.

**Industry reference:** the industry's gross MTF book grew 5.7x between March 2021 and March 2025 and reached a new high of ₹1.16 lakh crore by November 2025. The top 15 players hold over 90% of it, and commercial paper is the main funding source (ICRA, June 2026).

**How to read it:**
- MTF adds steady interest income and reduces F&O dependence, but turns the broker partly into a lender, with **funding and credit risk**.
- The shares held as collateral protect the loan, but a sharp market crash can cause shortfalls.
- Watch gearing and the funding mix. Heavy reliance on short-term commercial paper is a risk if money markets tighten.

---

## 7. Valuation

### 7.1 P/E

```
P/E = Share price / Earnings per share (trailing twelve months)
```

Brokers are cyclical. Earnings peak in bull markets, so **P/E looks cheapest at the top of the cycle**, which is often the worst time to buy. Use average or "normalised" earnings across a cycle where possible.

**Trailing vs forward P/E:**
- **Trailing P/E** uses the last twelve months' actual profit (what most websites show).
- **Forward P/E** uses next year's *expected* profit. For a fast grower it is much lower. Example: trailing P/E 52 with 40% expected profit growth → forward P/E ≈ 52 / 1.4 ≈ 37.
- Analysts usually value brokers on forward earnings 1–2 years out (e.g. "22x FY28E EPS").

#### Suggested P/E ranges for Indian brokers (trailing, unless stated)

| Broker type | Cheap | Fair | Expensive | Notes |
|---|---|---|---|---|
| Full-service / diversified (Motilal Oswal, IIFL Capital, Anand Rathi, Geojit) | < 15x | 15–25x | > 30x | Pay more only if wealth / AMC is a large, growing share of profit |
| Established discount broker (Angel One type, EPS growth ~15–25%) | < 18x | 18–28x | > 35x | Compare with its own 5-year average P/E |
| High-growth discount leader (Groww type, EPS growth 30%+) | Forward < 22x | Forward 22–32x | Forward > 40x, or PEG > 2 | Judge on forward P/E and PEG; a trailing 50x+ only works if growth delivers |

How these ranges were set (judgement anchored to data, not a rule):
- **Angel One:** 5-year average trailing P/E ~21.7; forward P/E based on analyst estimates ~24 (Trendlyne, late 2026). Ten-year range swung from ~6x (FY21 earnings boom) to ~60x+ (weak-earnings years), which shows how cyclical earnings distort P/E.
- **Motilal Oswal:** year-end trailing P/E of roughly 7–15x through FY20–FY25, ~20x at FY26 end (pocketful, Value Research).
- **Analysts' target multiples for Groww:** Motilal Oswal ~22–28x FY28E EPS; Jefferies 33x Dec-2027E EPS — both framed as a discount to Robinhood (~40x).
- **Peer median trailing P/E** for listed brokers around 25x (Value Research, Nov–Dec 2026).

**Rules of thumb:**
1. Buy cyclical brokers when trailing P/E is **at or below their 5-year average** *and* earnings are not at a cyclical peak.
2. Use **PEG ≤ 1.5** as the comfort zone for high-growth brokers.
3. A premium P/E is justified only by **higher growth + higher margins + lower F&O dependence**. If any of these weakens, expect the multiple to fall (de-rating), even if profits hold.
4. Watch regulatory news: one SEBI circular can cut earnings estimates by 20–30% overnight, so a high-P/E broker has more room to fall.

#### P/E snapshot — December 2026 (dated; refresh before use)

| Company | Type | Trailing P/E (approx.) | Context |
|---|---|---|---|
| Groww (Billionbrains) | High-growth discount | ~50–70x (sites differ) | Near 52-week high; reached ~75–95x after its Mar-2026 results rally; analysts value it at ~22–33x 2027–28 earnings |
| Angel One | Established discount | ~27–36x | Above its 5-year average (~22x); forward ~24x |
| Motilal Oswal | Full-service / diversified | ~27x | Well above its historical 7–15x; re-rated on wealth/AMC growth |
| Nuvama Wealth | Wealth-led full-service | ~28–30x | Wealth business commands a premium |
| IIFL Capital | Full-service | ~18x | Cheapest of the larger listed brokers |
| Anand Rathi Share & Stock Brokers | Full-service | ~21–28x | |
| Choice International | Full-service, small | ~60–75x | Expensive vs peers |

**Reading the snapshot (Dec 2026):** most listed brokers are trading **above their own long-term averages** after a strong 2026 rally, so the margin of safety is thinner. Groww's premium rests on continued 30%+ earnings growth.

### 7.2 PEG

```
PEG = P/E / Expected annual earnings growth (as a plain number)
```

**Example:** P/E 50 with 25% growth gives a PEG of 2. P/E 20 with 5% growth gives a PEG of 4. So the first is cheaper for the growth you get.

Around 1 is fair, below 1 is cheap, and above 2 is expensive. The growth figure is a forecast, so check which period a source uses.

### 7.3 P/B

Useful for brokers with large lending books or proprietary investments. Asset-light discount brokers trade at very high P/B because their ROE is high; P/B tells you less for them.

---

## 8. Benchmark bands

### 8.1 Industry reference points

| Metric | Reference | Source |
|---|---|---|
| Industry PAT / NOI | 46% (FY24 record); 36% (FY25); 5-year average ~34–39%; down ~500 bps in H1 FY26 | ICRA |
| Industry ROE | 29% (FY24, a record year) | ICRA |
| Industry net operating income growth | ~20% (FY25); revenue down ~6% (H1 FY26); ~10% expected (FY27) | ICRA, CRISIL |
| F&O share for diversified brokers | 10–20% of income | ICRA |
| Revenue from non-broking activities (diversified players) | ~two-thirds | CRISIL |
| MTF share of revenue | Up ~400 bps year on year (FY25) | CRISIL |
| Industry MTF book | ₹1.16 lakh crore (November 2025) | ICRA |
| NSE active clients | 4.92 crore (FY25) → 4.57 crore (FY26) | NSE data |
| Concentration | Top 3 brokers ~59% of active clients | NSE data |
| Full-service cost-to-income (example of a traditional broker) | ~75% | CRISIL rating report |

### 8.2 Benchmark bands — Discount / digital brokers

| Metric | Strong | Acceptable | Concern |
|---|---|---|---|
| Active client market share | > 15% and rising | 5–15%, stable | Falling for several months |
| Activation rate (active / registered) | > 30% | 15–30% | < 15%, or falling while sign-ups rise |
| CAC payback | < 12 months | 12–24 months | > 24 months |
| ARPU trend | Rising, driven by MTF / distribution | Stable | Falling for several quarters |
| F&O share of total revenue | < 35% | 35–55% | > 55% |
| Non-broking revenue (MTF + distribution + other) | > 40% | 25–40% | < 25% |
| Partner payout / gross broking | < 10% | 10–25% | > 30% |
| Operating (EBDAT) margin | > 50% | 40–50% | < 35% |
| Cost-to-income | < 50% | 50–60% | > 65% |
| PAT margin | > 40% | 30–40% | < 25% |
| ROE | > 25% | 18–25% | < 15% |
| Gearing (borrowings / net worth) | < 1x | 1–2x | > 2.5x |
| Client funds / AUC growth | Faster than revenue growth | ≈ revenue growth | Falling |
| PEG | < 1.5 | 1.5–2.5 | > 2.5 |

### 8.3 Benchmark bands — Full-service / diversified brokers

| Metric | Strong | Acceptable | Concern |
|---|---|---|---|
| F&O share of total revenue | < 15% | 15–25% | > 30% |
| Non-broking revenue (wealth, AMC, IB, distribution, MTF) | > 60% | 40–60% | < 40% |
| Cost-to-income | < 60% | 60–75% | > 80% |
| Operating margin | > 35% | 25–35% | < 20% |
| PAT margin | > 25% | 15–25% | < 12% |
| ROE | > 20% | 14–20% | < 12% |
| Gearing (borrowings / net worth) | < 1.5x | 1.5–3x | > 3x |
| Wealth / AMC assets growth | > 20% a year | 10–20% | < 10% |
| Client funds / AUC growth | Faster than revenue growth | ≈ revenue growth | Falling |
| PEG | < 1.5 | 1.5–2.5 | > 2.5 |

**Extra things to check for discount brokers:**
1. **SEBI risk:** any new F&O rule is the biggest single risk. Check the F&O share each quarter.
2. **Activation vs sign-ups:** are new users actually trading?
3. **MTF growth and funding:** how fast is the book growing, and how is it funded?
4. **One-off costs:** large sponsorships and new-business losses can distort margins.
5. **Founder / promoter holding and lock-in expiries** for recently listed brokers.

**Extra things to check for full-service brokers:**
1. **Wealth and asset-management growth:** this is what makes them less cyclical.
2. **Proprietary investment gains:** these swing profits with the market. Strip them out to see the core business.
3. **Group structure:** housing finance, NBFC or investment banking arms can add risk or value.
4. **Relationship-manager attrition and productivity.**

---

## 9. Analysis checklist (use for any broker)

0. **Classify the broker:** discount/digital or full-service/diversified. Use the matching bands in Section 8.
1. **Active clients and market share:** trend over 6–12 months from NSE data.
2. **Activation and CAC:** is growth real and cheap?
3. **ARPU:** level, trend and source.
4. **Revenue mix:** F&O share vs MTF, distribution and wealth. Is it diversifying?
5. **Partner payout:** what share of broking goes to partners, and is it changing?
6. **Operating margin and cost-to-income:** compared with the right peer group; strip out one-offs.
7. **PAT margin and ROE:** compared with industry levels and the broker's own cycle history.
8. **Balance sheet:** separate own cash from client money; check net worth.
9. **MTF book, yield, gearing and funding mix.**
10. **Client funds / AUC growth.**
11. **Regulatory pipeline:** any pending SEBI consultation papers on F&O, MTF or client funds.
12. **Valuation:** P/E against normalised earnings, PEG, and P/B for lending-heavy brokers.

**Metric pairs to always read together:**
- Active clients ↔ activation rate
- ARPU ↔ F&O dependence
- Operating margin ↔ revenue trend (operating leverage)
- ROE ↔ gearing / MTF book
- Cash balance ↔ client money

---

## 10. Listed brokers in India (for further study)

**Discount / digital:** Groww (Billionbrains Garage Ventures), Angel One, 5paisa Capital.
**Full-service / diversified:** Motilal Oswal Financial Services, IIFL Capital Services, Nuvama Wealth, Anand Rathi Share & Stock Brokers, Geojit Financial Services, Choice International, Share India Securities, Monarch Networth Capital, Aditya Birla Money, Arihant Capital.
**Not listed (track via NSE data and news):** Zerodha, Upstox, Dhan, ICICI Securities and Kotak Securities (both now inside their parent banks).

---

## Sources

- P/E history and snapshot: [Trendlyne — Angel One PE vs 5-year average](https://trendlyne.com/tools/buy-sell-zone/300864/ANGELONE/angel-one-ltd/); [Wisesheets — Angel One historical PE](https://www.wisesheets.io/pe-ratio/ANGELBRKG.NS); [Value Research — Motilal Oswal](https://www.valueresearchonline.com/stocks/43363/motilal-oswal-financial-services-ltd/) and [Angel One](https://www.valueresearchonline.com/stocks/45738/angel-one-ltd/); [Pocketful — Motilal Oswal PE trend](https://www.pocketful.in/stocks/motilal-oswal-financial-services-ltd/ratios/price-to-earnings-ratio); [Univest — Nuvama, IIFL Capital, Choice (Nov 2026)](https://univest.in/blogs/stock-broking-stocks-to-watch-in-2027-2); Groww/Anand Rathi peer pages on groww.in.
- Analyst target multiples for Groww: [MOFSL (Business Today, Jan 2026)](https://www.businesstoday.in/markets/stocks/story/groww-shares-buy-billionbrains-garage-ventures-for-19-upside-says-mofsl-509548-2026-01-06); [Jefferies (Business Today, Dec 2025)](https://www.businesstoday.in/markets/stocks/story/groww-indias-answer-to-robinhood-jefferies-initiates-stock-coverage-with-buy-507429-2025-12-19).
- ICRA, [Securities Broking Industry — December 2025](https://www.icra.in/Rating/DownloadResearchSummaryReport?id=6716): PAT/NOI 36% (FY25) vs 34% 5-year average; ~500 bps margin contraction in H1 FY26; ~10% NOI growth expected in FY27; MTF book ₹1.16 lakh crore; options contracts trend.
- ICRA, [Securities Broking Industry — December 2024](https://www.icra.in/Rating/DownloadResearchSummaryReport?id=6088): FY24 PAT/NOI 46% (5-year average 39%), ROE 29%.
- ICRA, [Securities Broking Industry — October 2024](https://www.icra.in/Rating/DownloadResearchSpecialCommentReport?id=5964): ~30% F&O volume dip possible; ~25% F&O price hike needed to offset; diversified brokers earn 10–20% from F&O.
- ICRA, [Securities Broking — June 2026](https://www.icra.in/Rating/DownloadResearchSpecialCommentReportViewer/6979): top 15 players hold 90%+ of MTF exposure; commercial paper as the main funding source.
- CRISIL Ratings, [For broking firms, diversification the key to shield from policy shifts (February 2026)](https://coalitiongreenwichuat.crisil.com/content/crisilratings/en/home/newsroom/press-releases/2026/02/for-broking-firms-diversification-the-key-to-shield-from-policy-shifts.html): diversified players earn ~two-thirds from non-broking; MTF revenue share up ~400 bps in FY25; industry revenue down 6% in H1 FY26.
- CRISIL Ratings, [Anand Rathi Share and Stock Brokers rating rationale (June 2026)](https://www.crisil.com/mnt/winshare/Ratings/RatingList/RatingDocs/AnandRathiShareandStockBrokersLimited_June%2005_%202026_RR_397690.html): full-service cost-to-income ~75%.
- CareEdge Ratings, [Stockbrokers' net margins to fall by 400 bps in FY25](https://www.careratings.com/uploads/newsfiles/1738760878_Stockbrokers’%20Net%20Margins%20to%20Fall%20by%20400%20bps%20in%20FY25%20Due%20to%20Regulatory%20Changes.pdf): MTF as the main diversification lever.
- NSE active-client data via [comparebroker.info](https://comparebroker.info/data/) and [Wright Research](https://www.wrightresearch.in/blog/top-10-stock-brokers-in-india-with-highest-customers/): concentration and the FY25–FY26 active-client trend.

*The benchmark bands are rules of thumb built around these industry figures and brokers' own guidance. They are a starting point for your own judgement, not investment advice. Tweak them as you see fit.*
