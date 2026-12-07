---
name: banking-analysis
description: Benchmarks and checklist for analysing an Indian bank (PSU, large private, growth/retail-heavy private or small finance bank), e.g. SBI, HDFC Bank, ICICI, IDFC First, AU. Use with nbfc-analysis when a bank is discussed, for bank-specific metrics (CASA, PCR, CAR/CET1, slippage, credit-deposit ratio) and separate good/acceptable/concern ranges for public vs private banks. Not for NBFCs or brokers.
---

> Works alongside `.claude/skills/nbfc-analysis` (general lender basics). This guide adds bank-specific metrics and benchmark bands split by bank type.

# Banking Sector — Analysis Guide & Benchmarks (India)

> **Purpose:** A reusable framework for analysing any Indian bank stock. For each metric it gives what it means, how to calculate it, what "good" looks like, and what to watch out for.
> Benchmarks are split by bank type, **public sector vs private**, because the same number means different things for each.
> Benchmark bands are anchored to **industry data for FY26 (March 2026)** from the RBI Financial Stability Report (June 2026) and the BCG Banking Sector Roundup FY26. Tweak them to your own taste, and refresh the industry reference points once a year.

---

## 1. How a bank makes money (the big picture)

A bank takes in money cheaply (deposits from savers, plus some borrowings) and lends or invests it at a higher rate.

```
Interest earned on loans + bonds
 − Interest paid to depositors / lenders
 = Net Interest Income (NII)                → measured by NIM
 + Fee income (cards, processing, distribution)
 = Total (operating) income
 − Operating costs (salaries, rent, tech)   → measured by Cost-to-Income
 = Operating profit (PPOP)
 − Provisions for bad loans                 → measured by Credit Cost / PCR
 − Tax
 = Net profit                               → measured by ROA / ROE
```

Five questions to ask about any bank:

| # | Question | Metrics |
|---|---|---|
| 1 | Does it earn a good spread? | NIM, CASA ratio |
| 2 | Are its loans safe? | Gross NPA, Net NPA, PCR, Credit cost, Slippage, Loan mix |
| 3 | Can it absorb losses? | CAR (CRAR), CET1 |
| 4 | Is it profitable and efficient? | ROA, ROE, Cost-to-Income |
| 5 | Is the stock cheap or expensive? | Price-to-Book (P/B) |

> **Public and private banks are judged on different yardsticks. See Section 7 for the benchmark tables.**

---

## 2. Margins

### 2.1 Net Interest Margin (NIM)

**What it is:** The bank's core profit spread on the money it has put to work.

**Formula:**
```
NIM = (Interest earned − Interest paid) / Average interest-earning assets
```
- *Interest earned* = interest on loans **plus** interest on investments (mostly government bonds).
- *Interest paid* = interest on savings accounts and FDs **and** on the bank's own borrowings.
- *Interest-earning assets* = loans + investments (bonds). Cash, branches and buildings are **not** included.

**Example:** The bank has ₹100 working (₹70 loans + ₹30 government bonds). It earns ₹9 and pays out ₹6. NIM = ₹3 / ₹100 = **3%**.

> **Why banks hold bonds:** the RBI requires banks to keep a minimum share of deposits in government securities, called the **SLR (Statutory Liquidity Ratio)**. These bonds are the bank's own investment, and their interest counts in NIM.

> **Watch the denominator:** banks usually report NIM on *interest-earning assets*. Industry studies (such as BCG's) often show NIM on *total assets*, which comes out about 0.2–0.4 percentage points lower. Compare like with like.

**How to read it:** Higher is better, **but** a very high NIM often means lending to riskier borrowers at high rates. Always read NIM together with NPAs and credit cost.

---

### 2.2 CASA Ratio

**What it is:** The share of total deposits held in **C**urrent **A**ccounts and **S**avings **A**ccounts. This is the bank's cheapest money.

**Formula:**
```
CASA ratio = (Current account + Savings account deposits) / Total deposits
```

| Deposit type | Typical cost to the bank |
|---|---|
| Current account | ~0% |
| Savings account | ~2.5–3% |
| Fixed deposit (FD) | ~6–7% |

**Example:** Two banks each have ₹100 of deposits.
- Bank A: ₹40 in CASA and ₹60 in FDs, so its CASA ratio is **40%**.
- Bank B: ₹20 in CASA and ₹80 in FDs, so its CASA ratio is **20%**.

If both lend at the same rate, Bank A pays far less interest and keeps a bigger margin.

**How to read it:** Higher is better, because it feeds directly into NIM. Watch for one-offs: if a bank raises a lot of term or foreign-currency deposits in one quarter, its CASA % dips even though CASA balances grew.

---

## 3. Asset quality

### 3.1 Gross NPA and Net NPA

**What it is:** A loan becomes a **Non-Performing Asset (NPA)** when the borrower hasn't paid interest or principal for **90 days**.

**Formulas:**
```
Gross NPA % = Bad loans / Total gross loans
Net NPA %   = (Bad loans − Provisions set aside for them) / Net loans
```

**Example:** The bank lent ₹100 and ₹3 has gone bad, so **Gross NPA = 3%**. It has already set aside ₹2, leaving ₹1 uncovered, so **Net NPA ≈ 1%**.

**How to read it:** Lower is better. Gross NPA shows **the size of the problem**. Net NPA shows **what's still uncovered**.

---

### 3.2 Provision Coverage Ratio (PCR)

**What it is:** How much of its bad loans the bank has already covered by setting money aside (provisions).

**Formula:**
```
PCR = Provisions held against NPAs / Gross NPAs
```
Some banks, especially PSU banks, also report **PCR including technically written-off accounts**. That figure is much higher and shows the total clean-up done so far.

**Example:** The bank has ₹10 of bad loans and has set aside ₹7, so **PCR = 70%**. If those loans are never repaid, only ₹3 of loss is left to hit future profits.

**How provisioning flows through the accounts:**
- **P&L (each quarter):** a new provision is booked as an **expense** in the quarter it's made. It reduces that quarter's profit even though the loan isn't written off yet. Very large provisions can turn a profit into a loss, which happened to many PSU banks during the 2015–18 bad-loan clean-up.
- **Balance sheet (cumulative):** provisions against bad loans are **subtracted from loans** on the assets side. Gross loans of ₹100 minus provisions of ₹7 show up as **net advances of ₹93**. Provisions on healthy loans ("standard asset provisions") sit under *Other liabilities and provisions*.
- **If the borrower later repays:** the provision is **written back** and shows up as extra profit.

**How NPA, Net NPA and PCR relate:**
- NPA tells you how big the problem is. PCR tells you how well protected the bank is against it. **They don't move together automatically.** Two banks with the same 3% Gross NPA can be very different: one that has set aside ₹2.5 is much safer than one that has set aside ₹1.
- **Net NPA and PCR usually move in opposite directions**, because the same provisions drive both. More provisioning means a higher PCR and a lower Net NPA, *as long as Gross NPA is stable*.
- **Exception:** when Gross NPA jumps (a new wave of bad loans), Net NPA can rise even while PCR rises, because bad loans grow faster than provisions. Early in a stress cycle, PCR often **falls** first and catches up later.
- **Rule:** read Gross NPA, Net NPA and PCR **together**, and look at the trend over 4–8 quarters.

> **Red flag:** high NPAs combined with a low PCR.

---

### 3.3 Credit Cost and Slippage Ratio

**Credit cost** is the provisions made in a period as a % of average loans. It is the annual "cost" of bad loans.
```
Credit cost = Provisions for the period (annualised) / Average loans
```

**Slippage ratio** is the share of healthy loans that turned into NPAs during the period. It's the inflow of new bad loans, and an early warning before NPAs and credit cost rise.
```
Slippage ratio = Fresh NPAs during the period / Standard (healthy) loans at the start
```
Industry reference: the annual slippage ratio for all scheduled commercial banks fell to about **1.2% in FY26**.

**How to read it:** Credit cost is the other side of a high NIM. A bank with a 6% NIM and a 1.5% credit cost may end up no more profitable than one with a 3% NIM and a 0.3% credit cost. *(To be covered in more depth later.)*

Also watch **SMA (Special Mention Accounts)**, which are loans overdue by 1–90 days. Today's SMA is tomorrow's NPA.

---

### 3.4 Loan mix (who the borrowers are)

| Segment | Examples | Risk |
|---|---|---|
| **Retail – secured** | Home loans, loan against property, car and two-wheeler loans, gold loans | Low (home loans are the safest) |
| **Retail – unsecured** | Personal loans, credit cards, consumer durables | High |
| **Agriculture** | Crop loans, Kisan Credit Cards, microfinance | High: droughts, loan waivers. Industry agri GNPA was ~5.1% in March 2026, the highest of any sector |
| **MSME / SME** | Loans to small and mid-sized businesses | Medium to high; hit hard in downturns |
| **Corporate / wholesale** | Large companies (steel, power, infrastructure, NBFCs) | Lumpy. India's 2015–18 NPA crisis came mostly from here |

**How to read it:** The loan mix explains NIM, NPA and credit cost.
- Retail/unsecured-heavy → higher NIM, higher credit cost.
- Corporate-heavy → lower NIM, and lumpy NPAs that arrive in waves with the business cycle.
- Agri-heavy → higher NPAs and policy risk (loan waivers).

Banks classify segments differently, so read the segment definitions in the investor presentation before comparing.

---

## 4. Capital

### 4.1 Capital Adequacy Ratio (CAR / CRAR) and CET1

**What it is:** The bank's **own money** (capital), as a cushion against losses, compared with how risky its loans are.

**Formula:**
```
CAR  = Capital (Tier 1 + Tier 2) / Risk-Weighted Assets (RWA)
CET1 = Core equity capital / RWA      (the highest-quality part of Tier 1)
```

- **Capital** = what shareholders invested **plus** the profits kept over the years instead of being paid as dividends. It's the bank's **net worth** (everything it owns minus everything it owes). It is *not* cash lying in an account.
- **Risk-Weighted Assets** count each loan or investment according to how risky it is:
  - Government bonds: ~0%
  - Home loans: ~35% (for lower loan-to-value loans)
  - Corporate loans: depends on the borrower's rating
  - Unsecured personal loans and cards: 100–125% or more

**Simple story:** You start a bank with ₹15 of your own money. Your neighbours deposit ₹85. You lend out ₹100. If ₹10 of loans go bad, the loss comes out of **your ₹15 first**, and the depositors still get their ₹85 back. CAR = ₹15 / ₹100 = **15%**.

**Who takes the hit:** Shareholders take losses first, because their capital absorbs them. Depositors are hit only if the capital runs out. So a low CAR is bad news for shareholders well before it becomes a problem for depositors.

**The capital cycle:** Capital lets the bank lend, lending earns profit, and retained profit adds to capital. When loans grow faster than retained profits, the bank has to **raise fresh equity**, which dilutes existing shareholders.

**Regulatory minimum (RBI, Basel III):**

| Component | Minimum |
|---|---|
| Total capital | 9% |
| + Capital conservation buffer | 2.5% |
| **= Effective minimum CAR** | **11.5%** |
| CET1 (including buffer) | 8% |
| D-SIB surcharge (banks that are "too big to fail") | +0.2% to +0.8% extra CET1, depending on the bucket |
| Small finance banks | 15% minimum CAR |

If a bank falls below the minimum, the RBI can restrict its **dividends** and **loan growth**.

**Real example: Yes Bank (2020).** The bank grew fast by lending large amounts to risky borrowers (DHFL, IL&FS, Cox & Kings and others). When those loans went bad, the losses ate its capital and its CAR fell below the minimum. It couldn't raise fresh money, and depositors panicked. In March 2020 the RBI imposed a moratorium that capped withdrawals at ₹50,000, and SBI-led banks injected capital. Shareholders lost more than 90% from the peak, were heavily diluted, and had much of their holding locked in for 3 years.

**Lesson:** A **falling CAR is an early warning**. If it drifts towards the minimum, expect either a dilutive share issue or slower loan growth.

---

## 5. Returns and efficiency

### 5.1 Return on Assets (ROA)

**What it is:** The profit made on everything the bank has lent out and invested.

```
ROA = Net profit / Average total assets
```

**Example:** ₹100 is lent out. The bank earns ₹9 of interest and pays ₹6 to depositors, ₹1.5 for salaries and rent, and ₹0.5 in provisions. That leaves ₹1 of profit, so **ROA = 1%**.

This looks tiny because banks run mostly on other people's (depositors') money.

---

### 5.2 Return on Equity (ROE)

**What it is:** The profit made on **only the shareholders' own money**.

```
ROE = Net profit / Average shareholders' equity
ROE ≈ ROA × Leverage, where Leverage = Assets / Equity
```

**Example:** You put in ₹10, depositors put in ₹90, you lend ₹100 and make ₹1 of profit.
- ROA = ₹1 / ₹100 = **1%**
- ROE = ₹1 / ₹10 = **10%**

**Caution:** ROE rises when the bank uses **less** of its own money (more leverage). A thin capital cushion can produce a flattering ROE while making the bank riskier, as in the Yes Bank case. In the other direction, a bank that has just raised a lot of capital will show a temporarily low ROE.
- **High ROE that comes from a strong ROA** is good quality.
- **High ROE that comes from thin capital (low CAR)** is poor quality.
- Always check ROE together with **ROA and CAR**.

---

### 5.3 Cost-to-Income Ratio

**What it is:** The share of income spent on running the bank: salaries, rent, branches and technology.

```
Cost-to-Income = Operating expenses / (Net interest income + Other income)
```

**Example:**
- Interest earned ₹9 − interest paid ₹6 = ₹3 of NII
- Plus ₹1 of fee income gives **total income of ₹4** (this is *before* salaries)
- Salaries, rent and electricity cost ₹2
- Cost-to-Income = ₹2 / ₹4 = **50%**

**Caveats:** A bank that's expanding fast (opening many branches) runs a high ratio for a while, so judge the **trend**. PSU banks carry large staff and pension costs, and one-off wage or pension provisions can swing a single quarter.

---

## 6. Valuation

### 6.1 Price-to-Book (P/B)

```
Book value per share = Shareholders' equity (capital + retained profits) / Number of shares
P/B = Share price / Book value per share    (= Market cap / Total book value)
```

**What book value is:** Roughly what shareholders would be left with if the bank sold everything it owns and repaid every depositor and lender **at the values in its accounts**. It's the same "own money" cushion used in CAR.

**Example:** Book value is ₹100 per share and the share trades at ₹200, so **P/B = 2x**. Investors are paying ₹100 extra for the profits they expect the bank to earn in future.

**Why banks are valued on book:** Their assets are mostly money (loans and bonds), so book value is a fair starting picture of what the bank is worth.

**Why a P/B below 1 is usually a warning, not a bargain:**
Book value is only what the *accounts* say the loans are worth. If the market suspects loans are quietly going bad, it believes the real value is lower.
- The books show ₹100, but the market suspects ₹30 of loans won't be repaid. The real worth is about ₹70, so the share trades at **0.7x book**.
- A low ROE also pushes P/B down: if the bank's money earns little, investors won't pay more than book for it.
- Many PSU banks traded below 1x book during 2016–2020, the bad-loan crisis. A P/B below 1x is sometimes a genuine bargain, but only if you're confident the NPAs are fully recognised and ROE will recover.

### 6.2 What P/B is "fair"? Link it to ROE

A standard way to work out a justified P/B for a bank:

```
Justified P/B ≈ (ROE − g) / (Cost of equity − g)
  g = long-term growth rate of earnings / book value
  Cost of equity for Indian banks ≈ 12–14%
```

| Sustainable ROE | Cost of equity | Growth (g) | Justified P/B |
|---|---|---|---|
| 18% | 13% | 10% | (18−10)/(13−10) ≈ **2.7x** |
| 16% | 13% | 10% | (16−10)/(13−10) ≈ **2.0x** |
| 13% | 13% | 10% | ≈ **1.0x** |
| 11% | 13% | 9% | (11−9)/(13−9) ≈ **0.5x** |

**Rule:** A bank only deserves to trade above book if its **sustainable ROE is above its cost of equity (~12–14%)**. A bank with an ROE below its cost of equity *should* trade below book.

Tips:
- Use **adjusted book value (ABV) = Book value − Net NPAs** for a stricter view.
- For banks with valuable listed subsidiaries (insurance, cards, mutual funds), value the bank and the subsidiaries separately ("sum of the parts").

---

## 7. Benchmarks — public sector vs private banks

### 7.1 Why they differ

| Factor | Public sector (PSU) banks | Private banks |
|---|---|---|
| Ownership | Government owns the majority | Promoters, institutions and the public |
| Safety perception | Implicit government backing, so depositors trust them | Must earn trust; a failure can trigger a run (Yes Bank 2020) |
| Lending | More corporate, agri, priority-sector and policy-driven lending | Choose their own mix; more retail and more unsecured |
| Costs | Large branch network, staff, wage revisions, pensions | Leaner, more digital |
| Capital | Government recapitalises in a crisis, which dilutes minority holders | Raise money from the market; need bigger buffers |
| Valuation | Usually at a discount | Usually at a premium |

**Judge a PSU bank against other PSU banks, and a private bank against private peers.** For private banks, also separate **large established banks** from **growth / retail-heavy / small finance banks**, because their business models differ.

### 7.2 Industry reference points (FY26 / March 2026)

These are the averages the benchmark bands below are built around.

| Metric | PSU banks | Private banks (new) | Private banks (old) | Small finance banks | All banks |
|---|---|---|---|---|---|
| NIM (on total assets)¹ | 2.4% | 3.5% | 3.1% | 5.8% | 2.9% |
| ROA | 1.1% | 1.6% | 1.3% | 1.1% | 1.3% |
| Cost-to-Income | 50.0% | 46.5% (all private) | 46.5% (all private) | 63.9% | 48.6% |
| Credit cost | 0.3% | 0.6% | 0.4% | 1.3% | 0.4% |
| Gross NPA (Mar 2026)² | 2.1% | 1.5% (all private) | 1.5% (all private) | — | 1.8% |
| Net NPA (Mar 2026)² | 0.4% | 0.4% (all private) | 0.4% (all private) | — | 0.4% |
| PCR | 90%+ (incl. write-offs) | 67–99% range | 67–99% range | — | — |
| CRAR / CET1 | — | — | — | min 15% CRAR | 17.7% / 15.3% |
| CASA ratio | — | — | — | — | 37.6% |
| Credit-deposit ratio | 80% | 89% (all private) | 89% (all private) | — | 83% |
| Loan growth (FY26) | 16% | 15% | 15% | 19% | ~15–16% |
| Slippage ratio (FY26) | — | — | — | — | 1.2% |

¹ BCG reports NIM on average total assets. Bank-reported NIM (on interest-earning assets) is usually 0.2–0.4 percentage points higher.
² RBI data via CareEdge. "—" means the group-level figure wasn't available.

### 7.3 Benchmark bands — PSU banks

| Metric | Strong | Acceptable | Concern |
|---|---|---|---|
| NIM (bank-reported) | > 3.0% | 2.7–3.0% | < 2.6% |
| CASA ratio | > 40% | 35–40% | < 32% |
| Gross NPA | < 2% | 2–3.5% | > 5% |
| Net NPA | < 0.5% | 0.5–1% | > 1.5% |
| PCR (excl. write-offs) | > 75% | 65–75% | < 60% |
| Credit cost | < 0.4% | 0.4–0.8% | > 1% |
| Slippage ratio | < 1% | 1–1.5% | > 2% |
| CAR / CET1 | > 16% / > 13% | 14–16% / 11.5–13% | < 13% / < 10.5% |
| ROA | ≥ 1.1% | 0.8–1.1% | < 0.7% |
| ROE | ≥ 15% | 12–15% | < 11% |
| Cost-to-Income | < 47% | 47–53% | > 55% |
| Credit-deposit ratio | 70–80% | 80–85% | > 90% |
| Loan growth | ≥ industry, with stable slippage | Slightly below industry | Far below industry, or fast growth with rising slippage |
| P/B | Justified by ROE (often 1.2–1.8x for the best PSUs) | 0.9–1.2x | < 0.8x (the market doubts the book) |

**Extra things to check for PSU banks:**
1. **Government stake and recapitalisation risk:** fresh equity, QIPs or government infusions dilute minority shareholders.
2. **Wage revisions and pension provisions:** these can hit costs in lumps, so check for one-offs in cost-to-income.
3. **PCR including technically written-off accounts:** PSU banks disclose both figures; the "including write-offs" one shows the total clean-up.
4. **Corporate and infrastructure exposure:** NPAs come in waves with the capex cycle.
5. **Policy lending:** agri loan waivers, government-directed lending, priority-sector targets.
6. **Treasury sensitivity:** PSU banks hold large bond books, so profits swing with bond yields.
7. **Subsidiary value:** for some PSU banks, a big part of the stock's value sits in listed subsidiaries.
8. **Dividend payout:** the government relies on PSU dividends, which affects how much capital is retained.

### 7.4 Benchmark bands — Private banks

**A. Large / established private banks**

| Metric | Strong | Acceptable | Concern |
|---|---|---|---|
| NIM (bank-reported) | > 3.8% | 3.3–3.8% | < 3.0% |
| CASA ratio | > 42% | 35–42% | < 30% |
| Gross NPA | < 1.5% | 1.5–2.5% | > 3.5% |
| Net NPA | < 0.4% | 0.4–0.8% | > 1.2% |
| PCR | > 75% | 65–75% | < 60% |
| Credit cost | < 0.6% | 0.6–1.0% | > 1.2% |
| Slippage ratio | < 1.5% | 1.5–2% | > 2.5% |
| CAR / CET1 | > 17% / > 14% | 15–17% / 12.5–14% | < 14% / < 11.5% |
| ROA | ≥ 1.7% | 1.3–1.7% | < 1.2% |
| ROE | ≥ 16% | 13–16% | < 12% |
| Cost-to-Income | < 42% | 42–48% | > 50% |
| Credit-deposit ratio | 80–88% | 88–92% | > 95% |
| Loan growth | 1.2–1.5x industry, with stable asset quality | ≈ industry | Below industry for a long time, or very fast with rising slippage |
| P/B | Justified by ROE (often 2–3.5x for ROE ≥ 16%) | 1.5–2x | Premium valuation while ROE falls |

**B. Growth / retail-heavy private banks and small finance banks**

| Metric | Strong | Acceptable | Concern |
|---|---|---|---|
| NIM (bank-reported) | > 5.5% | 4.5–5.5% | < 4.0% |
| CASA ratio | > 40% | 30–40% | < 25% |
| Gross NPA | < 2% | 2–3.5% | > 4% |
| Net NPA | < 0.7% | 0.7–1.2% | > 1.5% |
| PCR | > 70% | 60–70% | < 55% |
| Credit cost | < 1.3% | 1.3–2% | > 2.5% |
| CAR / CET1 | > 17% / > 13.5% | 15–17% / 12–13.5% | < 15% / < 11% (SFB minimum is 15%) |
| ROA | ≥ 1.4% | 1.0–1.4% | < 0.8% |
| ROE | ≥ 15% | 11–15% | < 10% |
| Cost-to-Income | < 58% and falling | 58–65% | > 68%, or not falling |
| Loan growth | 20–25% with stable asset quality | 15–20% | > 30% with rising slippage / SMA |
| P/B | Justified by the ROE trajectory | — | Premium without ROE improving |

**Extra things to check for private banks:**
1. **Management and governance:** CEO succession, RBI actions, accounting surprises. Private bank blow-ups usually start here (Yes Bank in 2020; IndusInd Bank's derivative-accounting issue in 2025).
2. **Unsecured share and how fast it's growing:** personal loans, cards, microfinance. Fast growth here means higher credit costs later.
3. **Deposit quality:** retail vs bulk deposits, and the **credit-deposit ratio**. Above ~90% means funding is tight.
4. **Deposit growth vs loan growth:** if loans grow much faster than deposits, the bank is forced into costlier funding.
5. **Cost of funds trend:** especially for younger banks that are replacing old borrowings with deposits.
6. **Operating leverage (growth banks):** is cost-to-income falling as the bank scales? For these banks, that's the core of the investment case.
7. **SMA and slippage trends:** early-warning loans that become NPAs next.
8. **Promoter holding and RBI ownership caps:** these can force stake sales, which weigh on the stock.

---

## 8. Analysis checklist (use for any bank)

0. **Classify the bank:** PSU, large private, or growth/retail-heavy private/SFB. Use the matching benchmark table in Section 7.
1. **Loan mix:** what share is home loans, unsecured retail, agri, MSME and corporate? Is the riskiest part growing fastest?
2. **NIM:** level and trend. Is it high because of risky lending?
3. **CASA:** level and trend. Is a one-off deposit drive distorting it?
4. **Gross NPA, Net NPA, PCR:** read together over 4–8 quarters. Red flag: rising NPAs with a falling PCR.
5. **Slippage, SMA and credit cost:** are new bad loans rising? Does the high NIM survive after credit costs?
6. **CAR / CET1:** is there a comfortable buffer above the minimum? Is an equity raise (dilution) likely?
7. **ROA:** compare it with the right peer group.
8. **ROE:** is it above the cost of equity (~12–14%)? Is it driven by ROA (good) or by thin capital (bad)?
9. **Cost-to-Income:** is it efficient for its type? If it's high, is it falling?
10. **Credit-deposit ratio and deposit growth:** can funding keep up with loan growth?
11. **Valuation (P/B):** is the P/B justified by sustainable ROE (Section 6.2)?
12. **Type-specific checks:** the PSU or private bank extras in Section 7.

**Metric pairs to always read together:**
- NIM ↔ NPA / credit cost
- Gross NPA ↔ Net NPA ↔ PCR
- ROE ↔ ROA ↔ CAR
- Cost-to-Income ↔ growth phase
- P/B ↔ sustainable ROE

---

## 9. Background notes

- **How new banks fund themselves:** (1) the promoters' capital (the RBI requires about ₹1,000 crore for a new universal bank); (2) deposits, where new banks often pay higher FD rates to attract savers; (3) borrowings: interbank loans, bonds, certificates of deposit, and refinance from NABARD or SIDBI. Many recent Indian banks were converted lenders (for example, NBFCs or microfinance lenders that became banks). They started with a loan book and gradually replaced costly borrowings with cheaper deposits, which is why their CASA and margins take years to improve.
- **Where to find the data:** the bank's quarterly **investor presentation** and **press release** (NIM, CASA, NPA, PCR, CAR, ROA/ROE, cost-to-income, loan mix); **earnings call transcripts** for guidance; the **RBI Financial Stability Report** (June and December) and the **RBI Report on Trend and Progress of Banking** for industry averages.

---

## Sources for industry benchmarks

- RBI, [Financial Stability Report, June 2026 — Chapter II](https://rbi.org.in/scripts/PublicationReportDetails.aspx?ID=1325): system GNPA 1.8% (March 2026), slippage ratio 1.2% (FY26), agri GNPA 5.1%, credit growth 14.5%.
- BCG, [Banking Sector Roundup FY26 (June 2026)](https://web-assets.bcg.com/06/7f/70f806544c07b132cefa7424acbb/banking-sector-roundup-fy26.pdf): NIM, ROA, cost-to-income, credit cost, PCR range, credit-deposit ratio and loan growth by bank group; industry CASA 37.6%.
- CareEdge Ratings, [Indian Banking Sector: Resilience to Continue in FY27](https://www.careratings.com/uploads/newsfiles/1784288089_Indian%20Banking%20Sector%20Resilience%20to%20Continue%20in%20FY27.pdf): GNPA and NNPA for PSU and private banks (March 2026), system CRAR 17.7%.
- EY, [Private Credit in India: H1 2026 Update](https://www.ey.com/content/dam/ey-unified-site/ey-com/en-in/insights/strategy-transactions/documents/2026/ey-private-credit-in-india-h1-2026-update.pdf): system CRAR 17.7% and CET1 15.3% (March 2026).

*The benchmark bands are rules of thumb built around these industry averages. They are a starting point for your own judgement, not investment advice. Tweak them as you see fit.*
