# BUS210 Finance Review

Use this guide with the **TVM**, **Bonds**, **Equities**, and **WACC** tabs on the BUS210 practice site. For each question, name what you are solving for, label the cash flows and dates, choose the rate and formula, and explain what your result means. In Excel, put inputs in labeled cells, reference those cells in your formulas, and round only the displayed result.

## 1. Time Value of Money

**Why it matters.** Money available today can earn a return. A cash-flow timeline lets you compare offers, choose between payment plans, or find how much to save or borrow. Move the cash flows to the **same date** before adding or comparing them.

**Set up the timeline.** Mark today as period 0. Identify when each cash flow arrives, how often interest compounds, and whether you are finding a value today or at a future date. Use `r` for the rate per period, `n` for the number of periods, and `C` for a level payment. If a nominal APR compounds `m` times per year and cash-flow periods match, use `r = APR/m` and `n = years × m`. If given an effective annual rate (EAR), use `r = (1 + EAR)^(1/m) − 1`. To compare annual growth across compounding frequencies, use `EAR = (1 + APR/m)^m − 1`.

| When the problem gives you… | Calculation and Excel setup |
| --- | --- |
| One deposit or future payment | `FV = PV × (1+r)^n` and `PV = FV/(1+r)^n`. Use `=FV(rate,nper,0,-present_amount)` to grow a deposit or `=PV(rate,nper,0,-future_amount)` to find today’s value as a positive amount. Interest earned is `FV − PV`. |
| One amount growing to a target | Use `=RATE(nper,0,-initial_amount,target)` for the rate or `=NPER(rate,0,-initial_amount,target)` for the number of periods. |
| Equal payments at the end of each period | This is an ordinary annuity. `PV = C × [1 − (1+r)^(-n)]/r` and `FV = C × [(1+r)^n − 1]/r`. Use `=PV(rate,nper,-payment,0,0)` or `=FV(rate,nper,-payment,0,0)`. |
| Equal payments starting immediately | This is an annuity due. Set the final `type` argument to `1`. At the same valuation date, multiply the comparable ordinary-annuity value by `1+r`. |
| Uneven, delayed, or mixed cash flows | Move each cash flow to the target date and add the results. An ordinary annuity formula first values the stream **one period before its first payment**. Discount again if that date is in the future. For a balloon, buyout, or ending savings goal, include that lump sum at its own date. |
| Payments continuing forever | For the first payment one period after the valuation date, use `PV = C₁/r` for level cash flows or `PV = C₁/(r−g)` for constant growth. The growing formula requires `r > g`, and `g` must use the same period as `r`. |
| A level-payment loan | Use `=PMT(rate,nper,loan_amount,0,0)` for a negative payment from the borrower’s perspective. Use `=-PMT(rate,nper,loan_amount,0,0)` to display the positive payment amount. For each payment, interest = beginning balance × periodic rate, principal repaid = payment amount − interest, and ending balance = beginning balance − principal repaid. |

**Class example.** The `Annuity Due` worksheet uses five $100 payments and an 8% annual rate. End-of-year payments are worth `=PV(8%,5,-100,0,0)`, or **$399.27** today. Starting today moves every payment one year earlier, giving `=PV(8%,5,-100,0,1)`, or **$431.21**. This is why the first-payment date matters when comparing leases or other payment plans.

**Before answering.** Ask whether the first payment is today or one period from now, and whether the answer should be in dollars, a rate, or a number of periods. For TVM functions, cash paid and cash received have opposite signs. For a fixed-rate loan with level payments, a longer term typically lowers each payment and increases total interest. As the balance falls, less of each payment goes to interest and more goes to principal.

Course materials — [Chapter 4 lesson](https://canva.link/w0e7dg01b5id3y5), [Chapter 5 lesson](https://canva.link/u3wiih96bdzhsah), [Chapter 4 Excel guide](../M02/bus210-m02-time-value-of-money-excel-reference.html), [Chapter 5 Excel guide](../M03/bus210-m03-chapter-5-excel-reference.html), and *Time Value of Money Equations-FA26-Student.xlsx* (`Model Example`, `Annuity Due`, `EAR vs APR- Credit Card`, and `Amortization Schedule`).

## 2. Bonds

**Why it matters.** A bond is a loan to an issuer. Valuation puts a price on the promised coupons and principal at the return investors currently require. Investors use it to judge a quoted price, compare yields across bonds, or estimate the gain or loss if they sell early. Issuers use market yields to estimate what comparable borrowing would cost today.

**Price the bond on a coupon date.** Let `F` be face value, `m` the number of coupons per year, `C = F × annual coupon rate/m`, `r = nominal annual YTM/m`, and `n = years remaining × m`. Bond price is the PV of the coupon annuity plus the PV of `F`. The last cash flow is `C+F`. In Excel, use `=PV(rate_per_coupon,periods,-coupon_per_period,-face_value,0)`. For a zero-coupon bond, set the coupon to zero. Convert a quote such as 97.5% of par to dollars by multiplying by face value.

**Class example.** The `Bond Price Example` worksheet starts with $1,000 face value, three years to maturity, a 5% annual coupon paid semiannually, and 3% nominal annual YTM. Each coupon is $25, there are six periods, and the rate is 1.5% per period. `=PV(3%/2,3*2,-25,-1000,0)` gives **$1,056.97**. The bond trades at a premium because its coupon rate exceeds its required yield.

| Measure | How to calculate and use it |
| --- | --- |
| Coupon rate | Annual coupon dollars ÷ face value. Use it to calculate the contractual payment on a fixed-rate bond. |
| Current yield | Annual coupon dollars ÷ current price. Use it to measure annual coupon income relative to the purchase price. |
| Yield to maturity (YTM) | The discount rate that makes promised coupons and maturity principal equal today’s price. Use `=coupons_per_year*RATE(periods,coupon_per_period,-price,face_value)` for the quoted nominal annual yield. If asked for the effective annual yield, compound the periodic result as `(1+r)^m − 1`. |
| Yield to call (YTC) | Use the same `RATE` setup with the periods to call and the call price as redemption value. For a conservative yield comparison, use the lowest modeled yield among maturity and applicable call dates. A call lets the issuer redeem early and may be attractive when it can refinance more cheaply. |
| Holding-period return | `(coupons received + sale price − purchase price)/purchase price`. If pricing the sale, use the market yield and remaining cash flows at the sale date. |

**Interpret the result.** For a standard fixed-rate bond just after a coupon payment, price is above par if coupon rate > YTM, at par if equal, and below par if coupon rate < YTM. Higher required yields lower the value of the same cash flows. Longer maturities and smaller coupons generally increase rate sensitivity, all else equal, because more value is tied to distant payments. For corporate bonds, a simple required-yield estimate is comparable Treasury yield + credit spread. Check both inputs when they move together.

**Compare special cases.** For a fully tax-exempt municipal yield and comparable taxable bond, compare the muni yield with `taxable yield × (1−investor tax rate)`. The taxable-equivalent yield is `muni yield/(1−investor tax rate)`. The break-even tax rate is `1−muni yield/taxable yield`. For a Treasury Inflation-Protected Security (TIPS), multiply the inflation-adjusted principal by the fixed coupon rate per payment period.

Course materials — [Chapter 7 lesson](https://canva.link/vpv4dhs6s53xqal) and *Bond Valuation - Fall 2026.xlsx* (`Bond Price Example`, `Current Yield and YTM`, `Callable Bond- find yield`, `Muni Yields`, and `TIPS Example`).

## 3. Equity Valuation, Risk, and Return

**Why it matters.** A common shareholder owns a stake in a company. Dividends and future sale proceeds depend on business performance and investor expectations. Use valuation to compare what the share is worth under your assumptions with what it costs. Use risk and return measures to judge the return required to take that risk.

### Choose a valuation model

| Cash flows or information given | How to value the share |
| --- | --- |
| Fixed perpetual preferred dividend | `P₀ = D/r` when the next dividend arrives one period from now. Use the required return for that preferred share. |
| Expected dividend and sale price in one year | `P₀ = (D₁ + P₁)/(1+r)`. For more years, discount each dividend and the expected sale price from its own date. If both occur in the last period, add the last dividend and sale price in that period’s cash flow. |
| Dividends growing at a stable rate forever | Gordon Growth, `P₀ = D₁/(r−g)` with `r > g`. If the dividend **was just paid**, grow `D₀` once to get `D₁`. If the **next** dividend is given, use it directly. To infer the required return from the current market price, use `r = D₁/P₀ + g`. |
| High growth first, stable growth later | Project the dividends through year `N`. Compute the terminal price at year `N` using `Pₙ = Dₙ₊₁/(r−g_stable)`. Discount the explicit dividends and terminal price back to today. Excel `NPV` can discount the year-end stream when the terminal price is included with year `N`’s dividend. |
| Dividends begin several years from now | If the first dividend is in year `k` and grows steadily after that, use Gordon Growth to find the value at `k−1`, then discount that value to today. |
| Comparable company P/E and earnings per share | `Implied price = comparable P/E × target EPS`. Match forward P/E with forecast EPS or trailing P/E with historical EPS. To calculate a stock’s own multiple, divide price by EPS. A higher multiple can reflect stronger expected growth or different risk. Positive, comparable earnings make the multiple easier to interpret. |

**Class examples.** In the workbook’s Johnson & Johnson example, `D₀ = $4.52`, `g = 5%`, and `r = 9%`. That gives `D₁ = $4.746` and a model value of **$118.65** per share. In `Div Initiation`, the first dividend is $0.50 in year 4, followed by 8% growth at a 10% required return. `P₃ = $0.50/(10%−8%) = $25.00`, then `P₀ = $25/1.10^3 = $18.78`. A value above the quoted price indicates potential undervaluation under your inputs. A higher required return lowers model value, all else equal. When `g` approaches `r` from below, small input changes can move the value sharply.

### Measure return and risk

| If the question asks for… | Use |
| --- | --- |
| Realized dollar or percentage return | Dollar return = dividend + ending price − beginning price. Divide by beginning price for percentage return. Over several periods, multiply `(1+return)` factors and subtract 1 for cumulative return. Use `=PRODUCT(growth_factors)^(1/periods)-1` for the compound average per period. |
| Expected return | Weight each possible return by its probability using `=SUMPRODUCT(probabilities,scenario_returns)`. For expected portfolio return, weight each asset’s expected return by its share of portfolio market value. Both sets of weights should total 100%. |
| Volatility and diversification | For a historical sample, use `=STDEV.S(return_range)`. For a distribution, take the square root of the probability-weighted squared deviations from expected return. Standard deviation measures total volatility. Lower correlation generally improves diversification, which reduces firm-specific risk. A correlation of −1 can eliminate two-asset portfolio volatility at the right weights. Market-wide systematic risk remains in a typical diversified stock portfolio. |
| Beta, portfolio beta, or a required return | Beta measures market sensitivity. With historical returns, Excel can estimate beta using `=SLOPE(stock_returns,market_returns)` on matched dates. A beta above 1 indicates greater market sensitivity than the market, and a beta between 0 and 1 indicates lower sensitivity. Portfolio beta is the value-weighted average of the constituent betas. CAPM gives `required return = risk-free rate + beta × market risk premium`, where `market risk premium = expected market return − risk-free rate`. If the premium is already given, use it directly. |

**Use CAPM to make a decision.** The class CAPM worksheet uses a 4.5% risk-free rate, 11% expected market return, and beta of 1.2. The premium is 6.5% and the required return is **12.30%**. Compare your independent forecast with that hurdle to judge compensation for market risk, or use the CAPM result as `r` in a dividend valuation. Keep the forecast, required return, and realized return distinct.

Course materials — [Chapter 8 valuation](https://canva.link/euvt2twpf2loltn), [Chapter 9 risk and return](https://canva.link/oa7g4xwna2qikit), [Chapter 10 CAPM and beta](https://canva.link/uo2bqefcnwfw9xv), and *Equity Valuation Calculations.xlsx* (`Gordon Growth Model`, `Div Initiation`, `PE ratios`, `Exp Risk and Return`, `CAPM`, and `Portfolio Beta 1`).

## 4. Weighted Average Cost of Capital

**Why it matters.** WACC estimates the return that debt, preferred, and common equity investors collectively require. A company can use it to discount cash flows available to all capital providers on a project with risk comparable to its existing business. Use a project-specific hurdle when project risk differs materially.

1. **Find the market values.** Multiply each security’s market price by the number outstanding. A bond quote as a percentage of face value must first be converted to dollars per bond. Divide each component’s market value by total market financing value to get its weight. Use the target market-value weights if the problem supplies them. Confirm that the weights total 100%.
2. **Estimate the component costs.** For debt, use a current borrowing yield or comparable bond YTM and calculate `after-tax debt cost = YTM × (1−corporate marginal tax rate)` when the full interest tax shield applies. For preferred, use `annual dividend/current share price`. For common equity, use CAPM or `D₁/current share price + g` for a stable dividend payer. Average or blend the estimates when the problem calls for it. For a new-issue problem that specifies the net-proceeds approach, use the share price after per-share flotation costs in the preferred or dividend-growth denominator. If the fee is a percentage, net proceeds per share are `price × (1−fee rate)`.
3. **Multiply and add.** `WACC = debt weight × after-tax debt cost + preferred weight × preferred cost + common equity weight × common equity cost`. In Excel, use `=SUMPRODUCT(weights,component_costs)` with the tax adjustment already included in the debt cost range. If a financing source is absent, its weight is zero. An all-common-equity firm’s WACC is its cost of common equity.

**Class example.** The WACC Explorer’s EMT baseline uses 30% debt, 10% preferred, and 60% common equity. Debt costs `6% × (1−25%) = 4.50%` after tax. Preferred costs `$4/$50 = 8.00%`. Common equity costs `4% + 1.2 × 5.5% = 10.60%` by CAPM and `$2/$25 + 2.4% = 10.40%` by dividend growth. The equal blend is 10.50%. Hence `30% × 4.50% + 10% × 8.00% + 60% × 10.50% =` **8.45% WACC**. The same weights and costs appear in the Bay State teaching case.

**Use WACC in a project decision.** For evenly spaced year-end cash flows, use `=NPV(hurdle,future_cash_flows)+initial_cash_flow` with the time-0 investment entered as a negative amount. For an independent project, positive NPV adds value, zero NPV just earns the hurdle, and negative NPV destroys value under the assumptions. For a conventional project with an outlay followed by inflows, `=IRR(all_cash_flows)` includes the initial outlay. An IRR above the appropriate hurdle clears the screen. For a perpetual acquisition with a level cash flow from year 1 onward, value the inflows as `annual cash flow/WACC` under the comparable-risk assumption, then subtract the purchase price to find NPV.

**Before answering.** Check whether the debt cost is already after tax. If positive future cash flows stay fixed, a higher hurdle lowers NPV and leaves cash-flow-based IRR unchanged. If debt replaces equity and component costs are held fixed, a lower after-tax debt cost can pull WACC down. If leverage raises the returns lenders and shareholders demand, recalculate both the weights and the costs before judging the direction.

Course materials — [Chapter 11 lesson](https://canva.link/tto8fvgsdmbrghp), [WACC Explorer](../activities/bus210-wacc-explorer.html), [Bay State lab](../activities/bay-state-wacc/index.html), and *Capital Budgeting.xlsx* (`Apple Slide Example`, `ADK Cost Only`, and `Project WACC`). Use the class Bay State or [Capital Budgeting student workbook](../activities/bus210-capital-budgeting-student.xlsx) to practice connecting the hurdle to a project decision.

## How the four topics connect

TVM tells you **how** to move cash flows across time. Bond valuation applies it to contractual payments and gives a market borrowing yield. Equity valuation applies it to uncertain shareholder cash flows and uses the required return to reflect risk. WACC combines the costs of those funding sources so a business can judge whether an investment will create value.
