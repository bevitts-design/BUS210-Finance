# BUS210 Finance Notebook

Editable companion to the [handwritten PDF](../output/pdf/BUS210-Handwritten-Revision-Notes.pdf). The numbered sections follow the PDF pages.

## 1. Time Value of Money Overview

### BUS210 Finance Student Revision Notes

These notes cover the four topics on the BUS210 practice site. Start by identifying **what you need to find**, **when the money moves**, and **which rate belongs with those cash flows**. After calculating, write one sentence that explains the result in plain language.

| If you need to… | Start with… |
| --- | --- |
| Compare money received or paid on different dates | Time value of money |
| Price a loan that trades as a security or find its yield | Bond valuation |
| Estimate a share price or judge whether a return compensates for risk | Equity valuation, risk, and return |
| Decide whether a company project earns enough to justify its cost | Weighted average cost of capital |

### 1. Time Value of Money

Money available today can earn interest. **Time value of money (TVM)** lets you compare a payment today with payments later. Use it for decisions about savings, mortgages, leases, and payment offers.

### Key terms

- **Present value (PV)** is what a future amount or series of payments is worth today. Moving a cash flow backward in time is **discounting**.
- **Future value (FV)** is what an amount or series of payments will be worth at a later date. With **compound interest**, earlier interest earns interest too.
- An **annuity** is a fixed number of equal payments. An **ordinary annuity** pays at the end of each period. An **annuity due** pays at the beginning.
- A **perpetuity** pays indefinitely. **Principal** is the amount borrowed or still owed. **Amortization** is the gradual repayment of that principal.

> **Memory Trick** · Compare cash flows at the same date.

## 2. Time Value of Money Formulas

### Set up and calculate

1. **Draw the timeline.** Mark today as period 0 and place each cash flow on the date it occurs. Choose one date for the answer.
2. **Match the rate to the period.** Use `r` for the rate per period, `n` for the number of periods, and `m` for periods per year. When a quoted annual percentage rate (**APR**) compounds on the same schedule as the cash flows, `r = APR/m` and `n = years × m`. The **effective annual rate (EAR)** measures actual annual growth after compounding. Use `EAR = (1+APR/m)^m − 1`, or `r = (1+EAR)^(1/m) − 1` to work backward from EAR.
3. **Choose the formula.** Use opposite signs for money paid and money received. Label inputs in Excel, reference their cells in the final formula, and round only the displayed answer.

| Cash-flow pattern | Calculation |
| --- | --- |
| One deposit or payment | `FV = PV × (1+r)^n` or `PV = FV/(1+r)^n`. In Excel, use `FV` or `PV` with payment set to zero. Interest earned is `FV − PV`. |
| One amount growing to a target | `=RATE(nper,0,-initial_amount,target)` finds the rate per period. `=NPER(rate,0,-initial_amount,target)` finds the number of periods. |
| Equal payments that end after a fixed number of periods | Use `=PV(rate,nper,-payment,0,0)` or `=FV(rate,nper,-payment,0,0)` for an ordinary annuity. The ordinary-annuity formulas are `PV = C × [1−(1+r)^(-n)]/r` and `FV = C × [(1+r)^n−1]/r`, where `C` is each payment. Set `type` to `1` for beginning-of-period payments. |
| Uneven, delayed, or mixed payments | Move each cash flow to the answer date and add. An ordinary annuity’s PV falls **one period before its first payment**. Discount again if that date is in the future. Include a final lump sum or balloon payment at its own date. |
| Payments continuing forever | If the first payment `C₁` arrives one period after valuation, use `C₁/r` for level payments or `C₁/(r−g)` for payments growing at rate `g` each period. The growing formula requires `r > g`. |
| Level-payment loan | `=-PMT(rate,nper,loan_amount,0,0)` gives the positive payment amount. Interest = beginning balance × rate. Principal repaid = payment amount − interest. Ending balance = beginning balance − principal repaid. |

> **Common Mistake** · Match the interest rate to the payment period.

## 3. Time Value of Money Practice

### Worked example from class

The Excel `Annuity Due` sheet compares five $100 payments at 8% per year.

| First payment | Excel formula | Value today |
| --- | --- | --- |
| End     | `=PV(8%,5,-100,0,0)` | $399.27 |
| Today | `=PV(8%,5,-100,0,1)` | $431.21 |

The second schedule is worth more today because every payment arrives a year earlier. This is the same timing question you face when comparing lease payments that start today with payments that start next month.

### Summary

Compare cash flows at the same date and match the interest rate to the payment period. On a fixed-rate loan with equal payments, the interest portion falls as the balance falls. A longer term generally lowers each payment and raises total interest when the amount borrowed and rate are the same.

### Revision questions

1. How would you convert a quoted APR and a term in years into the two inputs needed for monthly mortgage payments?
2. If an ordinary annuity first pays at the end of year 4, at what date does its PV formula place the value? What do you do next to find today’s value?
3. Why does changing Excel’s `type` from `0` to `1` increase the present value in the class example?
4. How do you split a monthly loan payment into interest and principal? Which portion grows over time on a fixed-rate, level-payment loan?

**Class sources.** *Time Value of Money Equations-FA26-Student.xlsx*, especially `Annuity Due`, `EAR vs APR- Credit Card`, and `Amortization Schedule`. [Chapter 4 lesson](https://canva.link/w0e7dg01b5id3y5) · [Chapter 5 lesson](https://canva.link/u3wiih96bdzhsah) · [Chapter 4 Excel guide](../M02/bus210-m02-time-value-of-money-excel-reference.html) · [Chapter 5 Excel guide](../M03/bus210-m03-chapter-5-excel-reference.html)

**Cash-flow timeline**

```text
                          Compounding →
Today    0 ─────── 1 ─────── 2 ─────── 3 ─────── 4   period
                          ← Discounting
```

> **Exam Tip** · Check when the first payment arrives.

## 4. Bond Pricing

### 2. Bonds

A **bond** is a loan an investor makes to a company or government. Use bond valuation to judge a quoted price, compare borrowing costs, or estimate the return from selling before the loan comes due.

### Key terms

- **Face value**, or **par**, is the principal scheduled to be repaid at **maturity**, when the borrowing term ends.
- A **coupon** is the interest payment. The **coupon rate** is annual coupon dollars as a percentage of par. **Semiannual** means twice a year.
- A bond trades at a **premium** above par or a **discount** below par. A **credit spread** is the extra yield over a comparable Treasury, reflecting risks such as default.

### Price a fixed-rate bond

1. Calculate each coupon as `face value × annual coupon rate ÷ payments per year`. A zero-coupon bond has no interim payments.
2. Multiply years remaining by payments per year to count the periods. Divide the quoted nominal annual yield by payments per year to get the periodic discount rate.
3. Add the present value of the coupons to the present value of par. The last period includes both the final coupon and par. Just after a coupon date, use `=PV(rate_per_coupon,periods,-coupon,-face_value,0)`. If given a price quote such as 97.5% of par, multiply it by face value to get dollars.

**Worked example from class.** A three-year bond has $1,000 par, a 5% coupon paid semiannually, and a 3% nominal annual yield. The annual coupon is $50, so each payment is $25. There are six periods at 1.5% each. `=PV(3%/2,3*2,-25,-1000,0)` gives **$1,056.97**. Its promised coupon rate is higher than the market yield, so its price is above par.

**Bond cash flows**

```text
                 $25     $25     $25     $25     $25     $25 + $1,000
                  ↓       ↓       ↓       ↓       ↓          ↓
Coupon period     1 ───── 2 ───── 3 ───── 4 ───── 5 ──────── 6
Today         0 ──┘
```

> **Exam Tip** · The final cash flow includes coupon and par.

## 5. Bond Yields and Returns

### Pick the yield or return that answers the question

| Question | Measure and calculation |
| --- | --- |
| How much coupon income do I earn relative to today’s price? | **Current yield** = annual coupon dollars ÷ current price. |
| What yield is implied by the price and promised payments through maturity? | **Yield to maturity (YTM)**. `=RATE(periods,coupon,-price,face_value)` returns the periodic yield `r`. Multiply by payments per year `m` for the nominal quote, or use `(1+r)^m−1` for the effective annual yield. |
| What if the issuer redeems the bond early? | **Yield to call (YTC)** uses the periods to the call date and the call price in `RATE`. A conservative comparison uses the lowest yield across maturity and applicable call dates. |
| What did I earn during the time I held it? | **Holding-period return** = `(coupons received + sale price − purchase price)/purchase price`. Use the remaining cash flows and market yield at the sale date to estimate the sale price. |

### Apply the model to different bonds

- For a corporate bond, estimated required yield = comparable Treasury yield + credit spread. When the required yield rises, a fixed-rate bond’s price falls. The promised coupon stays the same. Longer maturities and smaller coupons generally make prices more sensitive to a change in yield.
- To compare a fully tax-exempt municipal bond with a comparable taxable bond, use `taxable yield × (1−investor tax rate)` for the after-tax taxable yield. The taxable-equivalent municipal yield is `muni yield/(1−investor tax rate)`. The tax rate that puts the two yields on equal footing is `1−muni yield/taxable yield`.
- For a Treasury Inflation-Protected Security (**TIPS**), calculate each coupon using the inflation-adjusted principal times the coupon rate per payment period.

> **Common Mistake** · Match nominal and periodic yields.

## 6. Bond Practice

### Summary

The coupon rate determines the cash payment. The market yield determines the discount rate used to price it. On a coupon date, coupon rate above YTM implies a premium, equality implies par, and coupon rate below YTM implies a discount.

### Revision questions

1. Write out the six cash flows in the class example. Why is the sixth payment larger?
2. If the price of an existing fixed-rate bond falls while the promised payments stay the same, what happens to current yield and YTM? Explain each.
3. Which two `RATE` inputs change when you estimate yield to call from a maturity setup?
4. How do you compare a taxable yield with a fully tax-exempt yield for an investor in a known tax bracket?

**Class sources.** *Bond Valuation - Fall 2026.xlsx*, especially `Bond Price Example`, `Current Yield and YTM`, `Callable Bond- find yield`, `Muni Yields`, and `TIPS Example`. [Chapter 7 lesson](https://canva.link/vpv4dhs6s53xqal)

**Fixed-rate bond price and required yield**

```text
Bond price
    ↑
    │  ╲
    │   ╲
    │     ╲__
    │        ╲___
    │            ╲______
    └─────────────────────→ Required yield
```

> **Memory Trick** · Higher required yield, lower fixed-rate price.

## 7. Equity Valuation

### 3. Equity Valuation, Risk, and Return

**Equity** is ownership in a company. A shareholder may receive **dividends**, or cash distributions, and may gain or lose money when selling. Valuation estimates what those future benefits are worth today. Risk analysis helps you decide what return you would require before buying.

### Value a share

In a **dividend discount model (DDM)**, the **required return** `r` is the rate used to discount expected dividends. `D₀` is the dividend just paid, `D₁` is the next expected dividend, `g` is the growth rate, and `P₀` is the value today.

| What you know | Model to use |
| --- | --- |
| Fixed preferred dividend continuing forever | `P₀ = D/r` if the next payment is one period away. |
| Dividend and sale price in one year | `P₀ = (D₁+P₁)/(1+r)`. With several years, discount each dividend and the sale price from its own date. |
| Dividends grow at a constant rate forever | **Gordon Growth** uses `P₀ = D₁/(r−g)` and requires `r > g`. If given `D₀`, calculate `D₁ = D₀ × (1+g)`. Use `r = D₁/P₀ + g` to estimate the return implied by a given share price. |
| Early growth differs from stable growth | Project dividends through year `N`. At year `N`, calculate the **terminal value**, the value there of later dividends, as `Dₙ₊₁/(r−g_stable)`. Discount that value and the earlier dividends to today. When using `NPV` on year-end flows, add terminal value to year `N`’s dividend. |
| The first dividend starts in a later year | If the first dividend is in year `k` and growth is constant thereafter, find the value at `k−1` using Gordon Growth, then discount it to today. |
| Comparable stock prices and earnings | **P/E** is price divided by earnings per share (**EPS**). Multiply a comparable P/E by the target’s EPS to estimate price. Match forward multiples with forecast EPS and trailing multiples with past EPS. Growth and risk can explain differences in multiples. |

**Worked examples from class.** Johnson & Johnson’s workbook inputs are $4.52 just paid, 5% dividend growth, and a 9% required return. First find the next dividend, `$4.52 × 1.05 = $4.746`. Then divide by `9%−5%` to get **$118.65** per share. In the delayed-dividend example, the first $0.50 payment is in year 4, with 8% growth and a 10% required return. Its value is `$0.50/(10%−8%) = $25.00` at year 3, or **$18.78** today after discounting three years. Compare the model value with the market price to judge potential undervaluation or overvaluation under those assumptions.

> **Memory Trick** · Use the next expected dividend.

## 8. Equity Risk and Return

### Calculate and interpret risk and return

| Concept | How to use it |
| --- | --- |
| **Realized return** is what the investor earned | Dollar return = dividend + ending price − beginning price. Divide by beginning price for percentage return. Across periods, multiply `(1+return)` factors and subtract 1. For the compound average, use `=PRODUCT(growth_factors)^(1/periods)-1`. |
| **Expected return** is what the investor forecasts | Multiply each possible return by its probability and add. Excel `SUMPRODUCT` does both steps. For expected portfolio return, weight each investment’s expected return by its share of portfolio market value. |
| **Volatility** is how widely returns vary | Measure it with standard deviation, such as `=STDEV.S(return_range)` for historical sample data. With scenarios, subtract expected return from each outcome, square each difference, weight by probability, add, and take the square root. |
| **Diversification** spreads exposure across holdings | **Correlation** measures how returns move together. Lower correlation generally helps reduce company-specific risk. With a correlation of −1, the right weights can eliminate volatility in a two-asset portfolio. A typical diversified stock portfolio still faces **systematic risk**, which affects the broad market. |
| **Beta** measures sensitivity to market movements | Beta above 1 means greater sensitivity than the market. A beta between 0 and 1 means lower sensitivity. For a portfolio, multiply each holding’s beta by its market-value weight and add. In historical data, estimate a stock’s beta with `=SLOPE(stock_returns,market_returns)` on matching dates. |

**CAPM in three steps.** The **Capital Asset Pricing Model (CAPM)** estimates the return required for taking market risk. In the class worksheet, subtract the 4.5% risk-free rate from the 11% expected market return to find the **market risk premium** of 6.5%. Multiply the premium by beta of 1.2, then add back 4.5% to get **12.30%**. If the premium is given directly, start with that number. Use the result as a hurdle for an independent forecast or as the discount rate in a DDM.

**CAPM in the class worksheet**

```text
Market risk premium     Multiply by beta      Add the risk-free rate
        6.5%         →        1.2          →          4.5%

                      Required return = 12.30%
```

> **Exam Tip** · Check whether the risk premium is already given.

## 9. Equity Practice

### Summary

Identify the dividend date before valuing a stock. Gordon Growth is especially sensitive when growth approaches the required return. Keep forecast, required, and realized returns distinct. Standard deviation measures total volatility, while beta measures sensitivity to market movements.

### Revision questions

1. In the Johnson & Johnson example, why does the numerator use $4.746? How would your setup change if $4.52 were the dividend expected next year?
2. Why does the delayed-dividend example produce a value at year 3 when the first payment comes in year 4?
3. Why should you pair a forward P/E with forecast EPS? How might two companies in the same industry have different multiples?
4. What risk can diversification reduce? Which measure would you use to estimate the market-risk input for CAPM?
5. Given the class CAPM inputs, show how you get the market risk premium and required return. How could you use that return in a valuation?

**Class sources.** *Equity Valuation Calculations.xlsx*, especially `Gordon Growth Model`, `Div Initiation`, `PE ratios`, `Exp Risk and Return`, `CAPM`, and `Portfolio Beta 1`. [Chapter 8 valuation](https://canva.link/euvt2twpf2loltn) · [Chapter 9 risk and return](https://canva.link/oa7g4xwna2qikit) · [Chapter 10 CAPM and beta](https://canva.link/uo2bqefcnwfw9xv)

**Delayed dividend**

```text
  $18.78                          $25.00      First $0.50
     ↓                               ↓             ↓
  Year 0 ──────────────────────── Year 3 ────── Year 4
     ←────── Discount three years ───┘
```

> **Common Mistake** · Check the date of the first dividend.

## 10. Weighted Average Cost of Capital

### 4. Weighted Average Cost of Capital

**Weighted average cost of capital (WACC)** combines the returns required by lenders, preferred shareholders, and common shareholders. It can serve as a **hurdle rate**, the minimum return used to screen a project of comparable risk using cash flows available to all capital providers. Use a project-specific hurdle when the project’s risk differs materially.

### Calculate WACC

1. **Find the financing weights.** For each source, multiply the current price by the number of bonds or shares outstanding to find market value. Divide by total market value, or use supplied target market weights. The weights must sum to 100%. An absent funding source gets a zero weight.
2. **Calculate the costs.** Use current borrowing yield or comparable YTM for debt. When the full **interest tax shield** applies, interest reduces corporate taxes, so multiply the pretax yield by `(1−marginal corporate tax rate)`. Preferred cost is annual dividend ÷ current preferred price. Common equity cost uses CAPM or `D₁/current share price + g` for a stable dividend payer. Blend the two estimates when the problem specifies a blend.
3. **Weight the costs and add.** Multiply each cost by its weight and sum the three contributions. In Excel, `=SUMPRODUCT(weights,component_costs)` works when the debt cost in the range is already after tax. If the firm only uses common equity, WACC equals its common equity cost.

If a new-issue question specifies the **net-proceeds approach**, **flotation costs** are fees paid to issue securities. Use the price after those fees in the preferred or dividend-growth formula. For a percentage fee, net proceeds per share are `price × (1−fee rate)`.

### Worked example from class

The WACC Explorer’s EMT baseline and the Bay State case use the same financing mix.

| Source | Weight | Component cost | Contribution to WACC |
| --- | --- | --- | --- |
| Debt | 30% | `6% × (1−25%) = 4.50%` | 1.35% |
| Preferred | 10% | `$4/$50 = 8.00%` | 0.80% |
| Common equity | 60% | Average of CAPM `4% + 1.2 × 5.5% = 10.60%` and DDM `$2/$25 + 2.4% = 10.40%`, giving 10.50% | 6.30% |
| Total | 100% | | **8.45%** |

> **Common Mistake** · Apply the debt tax adjustment once.

## 11. WACC and Project Decisions

### Use the hurdle in a project decision

- **Net present value (NPV)** is the value of future project cash flows today minus the initial cost. For regular end-of-period cash flows, use `=NPV(hurdle,future_cash_flows)+initial_cash_flow` with the initial outlay entered as a negative number. A positive NPV adds value, zero just earns the hurdle, and negative NPV falls short. For a same-risk acquisition with level cash flows forever starting in year 1, their PV is `annual cash flow/WACC` before subtracting the purchase price.
- **Internal rate of return (IRR)** is the discount rate that makes NPV zero. Enter the initial outlay and all later cash flows in `=IRR(all_cash_flows)`. For a conventional independent project with an initial outlay followed by inflows, IRR above the appropriate hurdle clears the screen.

### Summary

Use market values for weights and apply the tax adjustment to debt once. A higher hurdle lowers NPV when future cash inflows stay fixed. IRR stays the same because it comes from the cash flows. Using more lower-cost debt can reduce WACC if costs stay fixed. If increased borrowing raises investors’ required returns, recalculate both the weights and the costs.

### Revision questions

1. In the EMT example, why is the debt cost 4.50% before it goes into the weighted average? Why is its contribution 1.35%?
2. What would you recheck if the quoted market value of the common shares rose while the value of debt and preferred stayed fixed?
3. Why does the initial outlay sit outside Excel’s `NPV` function and inside its `IRR` function?
4. A project is riskier than the company’s usual projects. What should you reconsider before comparing its IRR with the company’s WACC?
5. If the discount rate rises while conventional project cash flows stay fixed, what happens to NPV and IRR?

**Class sources.** *Capital Budgeting.xlsx*, especially `Apple Slide Example`, `ADK Cost Only`, and `Project WACC`. [Chapter 11 lesson](https://canva.link/tto8fvgsdmbrghp) · [WACC Explorer](../activities/bus210-wacc-explorer.html) · [Bay State lab](../activities/bay-state-wacc/index.html) · [Capital Budgeting student workbook](../activities/bus210-capital-budgeting-student.xlsx)

**Project cash flows**

```text
  Initial outlay             Future cash flows
        ↓                     ↓       ↓       ↓
        0 ─────────────────── 1 ───── 2 ───── 3
        ←──────── Discount at the hurdle ────┘
```

> **Exam Tip** · IRR includes the initial outlay.
