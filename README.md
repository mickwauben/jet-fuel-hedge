# Jet fuel hedge analysis with Brent

How well does Brent crude oil hedge jet fuel price risk, and when does this cross hedge fail?

## Key results

- The optimal hedge ratio is about 1.0 (h\* = 1.007 over 1990–2026), confirmed with an OLS regression.
- Out-of-sample, the hedge removes about 41% of the weekly price risk of jet fuel. A rolling 52-week hedge ratio does not improve on a fixed ratio.
- The hedge breaks down during refining shocks: during the hurricanes of 2005, 2008 and 2017, effectiveness fell to 0–2%, compared with 42–76% in the year before.
- During an oil-price shock such as Covid in 2020, the hedge works well (79%), because the shock hit Brent and jet fuel at the same time and the basis stayed relatively stable.

## Introduction

Hedging means protecting yourself against a risk you already have by taking an opposite position: when the existing position makes a loss, the hedge makes a profit. Firms hedge to make their costs predictable and to protect themselves against sharp price moves, accepting costs such as premiums, collateral or missed gains in return [1, 2]. For airlines, jet fuel is one of the largest costs, which makes fuel hedging especially relevant.

In this project I analysed how effective it is to hedge jet fuel with Brent. Airlines rarely hedge jet fuel directly: futures on jet fuel are thinly traded, and the physical market is regional, with different prices at different airports. Instead, they use a cross hedge: futures on a related commodity that is much more liquid, such as Brent crude oil. Brent is cheap to trade and easy to adjust, and because jet fuel is made from crude oil, the two prices usually move together. The downside is basis risk: the difference between jet fuel and Brent, which is largely the refining margin, is not covered by the hedge. This project measures how large that remaining risk is, and when it becomes a problem.

**Definitions used in this project [2]:**

- **Spot price (S):** the price of what is actually bought, here jet fuel.
- **Futures price (F):** the price of the hedging instrument, here Brent.
- **ΔS and ΔF:** the weekly price change of jet fuel and Brent.
- **Basis (b):** b = S − F, the difference between jet fuel and Brent, roughly the refining margin.
- **Basis risk:** the risk that the basis changes unexpectedly, i.e. the volatility of the basis. This risk cannot be hedged with Brent.
- **σS and σF:** the standard deviation of ΔS and ΔF: how much the prices move each week.
- **Correlation (ρ):** how strongly ΔS and ΔF move together, from −1 to 1.
- **Optimal hedge ratio (h\*):** h\* = ρ·σS/σF = Cov(ΔS, ΔF)/Var(ΔF). The number of units of Brent per unit of jet fuel that minimises the variance of the hedged position. It equals the slope (β) of an OLS regression of ΔS on ΔF.
- **Hedge effectiveness:** the share of the variance that the hedge removes. In-sample this is ρ²; out-of-sample it is 1 − Var(ΔS − h·ΔF) / Var(ΔS).
- **Risk:** the standard deviation of the weekly change in the position, with or without a hedge, in <span>$</span>/gallon.

## Data

I used daily FRED series for Brent crude oil [3] and U.S. Gulf Coast kerosene-type jet fuel [4], from 1990 to 2026. Jet fuel is quoted in <span>$</span>/gallon and Brent in <span>$</span>/barrel, so I divided Brent by 42 (one barrel holds 42 gallons) to put both prices in the same unit.

I then converted the daily data to weekly data, using the last price of each week (Friday). There are three reasons for this. First, Brent is a European price and jet fuel an American one, so on a given day they are not set at the same moment; over a week this timing difference disappears. Second, the U.S. and the U.K. have different holidays, which creates missing days. Third, airlines do not adjust their hedges every day, so a weekly horizon is closer to practice. Earlier research on jet fuel cross hedging also found that a weekly horizon gives the highest hedge effectiveness [5].

The weeks with missing prices (mostly in the 1990s) were removed after calculating the weekly price changes, leaving 1,835 weeks.

## Method

All statistics are calculated with one function, `hedge_stats`, which returns σS, σF, ρ, h\* and the effectiveness for any period, following Hull [2].

1. **In-sample analysis.** I calculated the hedge statistics for three periods (1990–2009, 2010–2018 and 2019–2026) and for the full sample. To correct for price levels, I repeated this with weekly percentage changes instead of changes in <span>$</span>/gallon. As a check, I estimated an OLS regression of ΔS on ΔF: its slope (β = 1.007) equals h\*, which confirms the calculation.
2. **Out-of-sample test.** Results are always better in hindsight, so I tested whether the hedge also works when the ratio has to be set in advance. I compared three strategies over 2019–2026: no hedge, a fixed hedge ratio estimated on 2010–2018, and a rolling hedge ratio re-estimated each week over the previous 52 weeks. The rolling ratio is lagged by one week so that no future data is used.
3. **Crisis analysis.** I calculated the hedge effectiveness per year, related it to the volatility of the basis, and investigated the years with the lowest effectiveness (see Crisis analysis).

## Results

All tables and figures are saved in the folders `results` and `figures`. The most important ones are shown below.

![jet fuel and Brent prices (dollars per gallon), 1990–2026](figures/prices.png)

The two prices move largely together, which is why the cross hedge works. The gap between them is the basis.

### In-sample hedge statistics (weekly changes in <span>$</span>/gallon)

| | 1990–2009 | 2010–2018 | 2019–2026 | Overall |
|---|---|---|---|---|
| σS (<span>$</span>/gal) | 0.106 | 0.082 | 0.200 | 0.129 |
| σF (<span>$</span>/gal) | 0.053 | 0.070 | 0.119 | 0.077 |
| Correlation ρ | 0.44 | 0.80 | 0.65 | 0.60 |
| Optimal hedge ratio h\* | 0.89 | 0.94 | 1.09 | 1.01 |
| Effectiveness | 19.7% | 64.4% | 42.3% | 36.3% |
| Weeks | 951 | 468 | 416 | 1,835 |

*σ = standard deviation of weekly price changes.*

The effectiveness varies strongly between periods, so the relationship between jet fuel and Brent is not constant. The optimal hedge ratio, however, stays close to 1.

Measured in percentage changes, effectiveness is higher and more stable across periods (42%, 59% and 55%, and 49% overall). This suggests that the weak dollar results before 2010 are partly driven by price levels: a dollar move means something different at <span>$</span>0.60 per gallon than at <span>$</span>3. The dollar results remain the relevant measure for an airline, which wants to hedge its fuel costs in dollars and calculates the number of contracts with the dollar hedge ratio.

### Out-of-sample test (estimated on 2010–2018, tested on 2019–2026)

| Strategy | Effectiveness | Risk (<span>$</span>/gal per week) |
|---|---|---|
| No hedge | – | 0.200 |
| Fixed hedge | 41.5% | 0.153 |
| Rolling hedge (52 weeks) | 40.8% | 0.154 |

The fixed hedge ratio from 2010–2018 removed 41.5% of the risk in 2019–2026, almost the same as the in-sample optimum for that period (42.3%). The hedge ratio is therefore stable, and the lower effectiveness than in 2010–2018 (64.4%) comes from the market, not from the hedge ratio. The rolling hedge did not outperform the fixed ratio, most likely because each estimate is based on only 52 weeks and therefore contains considerable estimation noise.

![rolling 52-week hedge ratio](figures/h_rolling.png)

## Crisis analysis

### Why basis risk matters

With a hedge ratio close to 1, the weekly change of the hedged position is approximately ΔS − ΔF, which is exactly the change in the basis. The risk that remains after hedging is therefore largely the volatility of the basis. To test this, I calculated the standard deviation of the weekly basis changes per year and compared it with that year's hedge effectiveness. The correlation is −0.47: in years when the basis moves more, the hedge removes less risk. The relationship is not perfect, because effectiveness also depends on how volatile jet fuel is overall: the same basis movement matters less in a year when prices swing strongly anyway.

### Selecting the crisis years

![hedge effectiveness per year](figures/yearly_effectiveness.png)

![jet fuel – Brent basis per week](figures/basis.png)

The median yearly effectiveness is 56%. Because the median by definition splits the years in half, I used a stricter threshold of 35%. The lowest years were 2005 (10%) and 2008 (9%), followed by 2017 and 2022 (around 26–33%). The basis chart shows clear spikes in exactly these years. Using the weeks with the highest basis, I linked each spike to an event:

- **2005, hurricanes Katrina and Rita.** The basis peaked in early October 2005. Katrina shut down a large part of the refining capacity in Louisiana and Mississippi, and before Rita made landfall another 4.8 million barrels per day of refining capacity in Texas and Louisiana was closed [6].
- **2008, hurricane Ike.** The basis peaked on 12 September 2008, the highest value in the whole sample. Ike shut down 13 refineries with 3.6 million barrels per day of capacity, about 21% of U.S. refining capacity [7].
- **2017, hurricane Harvey.** The basis peaked at the start of September 2017. Many Texas refineries reduced runs or shut down, and refinery utilisation on the Gulf Coast fell from 96% to 63% [8].
- **2022, energy crisis.** After the Russian invasion of Ukraine, stocks of middle distillates (diesel and jet fuel) fell to their lowest level since 2004, pushing their prices and refining margins to record highs [9]. Unlike the hurricanes, the basis stayed high for most of the year instead of in one short spike.

To check whether every crisis hurts the hedge, I added the Covid crisis of 2020 as a comparison. For each crisis I compared the crisis window with the same window one year earlier.

### Crisis table

| Crisis | Eff. prior year | Eff. crisis | ρ prior year | ρ crisis | h\* crisis |
|---|---|---|---|---|---|
| 2005 Katrina/Rita | 64.8% | 0.1% | 0.80 | 0.02 | 0.10 |
| 2008 Ike | 41.7% | 0.9% | 0.65 | −0.10 | −0.47 |
| 2017 Harvey | 76.3% | 2.3% | 0.87 | 0.15 | 0.79 |
| 2020 Covid | 44.8% | 78.8% | 0.67 | 0.89 | 1.00 |
| 2022 Energy crisis | 62.7% | 32.2% | 0.79 | 0.57 | 1.27 |

*Eff. = hedge effectiveness (ρ²): the share of the variance of weekly jet fuel price changes removed by the hedge. Prior year = the same seasonal window one year earlier. Windows: mid-August to early/mid-November for the hurricanes (12 weeks), March to June for Covid (13–14 weeks), March to December for 2022 (44 weeks).*

### Conclusion

During the hurricanes, the correlation between jet fuel and Brent collapsed and the hedge removed almost no risk. These were refining shocks: refineries on the Gulf Coast shut down, so jet fuel prices rose while crude oil was hardly affected. In 2022 the effectiveness roughly halved, because the shortage of middle distillates raised refining margins for most of the year. Covid shows the opposite: the shock hit crude oil and jet fuel demand at the same time, so both prices fell together and the effectiveness even increased. The hedge therefore fails mainly when a crisis hits the refining process, not when it hits the oil price.

The most recent spike, in 2026, is an interesting exception. After the Strait of Hormuz closed on 28 February 2026, U.S. Gulf Coast jet fuel prices roughly doubled and the refining margin for jet fuel rose from <span>$</span>0.42 to <span>$</span>1.25 per gallon [10]. Even so, the yearly effectiveness was still 53%, close to the median. Unlike the hurricanes, this was also a crude oil shock: Brent moved more in 2026 than in any other year of the sample, so a large part of the jet fuel price movement could still be hedged. This fits the earlier point that the same basis movement matters less when prices swing strongly anyway. Because 2026 is not yet complete, I did not include it in the crisis table.

Because the crisis windows contain only 12–14 weeks, the crisis estimates should be read as indicative rather than precise. A hedge ratio of −0.47 for Ike, for example, should not be taken literally, but the collapse of the correlation is clear.

## Limitations

- **Spot prices instead of futures.** I used Brent spot prices as a proxy for Brent futures, so roll costs and differences between contract maturities are not included.
- **Location mismatch.** Brent is a European benchmark, while the jet fuel price is U.S. Gulf Coast. An airline buying fuel elsewhere faces a different basis.
- **No costs.** Transaction costs, margin requirements and collateral are not taken into account.
- **Weekly data.** Weekly prices hide movements within the week.
- **Small and selected crisis windows.** The crisis windows are short, and they were chosen after looking at the data.
- **One objective.** The minimum variance hedge only minimises risk. A real airline also considers costs, accounting rules and how much of its fuel it wants to hedge.

## Possible extensions

- Test **WTI and heating oil** as alternative hedging instruments. Heating oil is chemically closer to jet fuel and has been found to be the best jet fuel proxy [5].
- Combine **several instruments** (for example Brent and heating oil) with a multiple regression.
- Repeat the analysis for **other jet fuel hubs**, such as Rotterdam or Singapore.
- Use **longer rolling windows** (104 or 156 weeks) to reduce estimation noise.
- Use **real futures data**, including rolling from one contract to the next.

## How to run

Requirements: Python with pandas, numpy and matplotlib.

1. Put `DCOILBRENTEU.csv` and `DJFUELUSGULF.csv` (downloaded from FRED) in the project folder.
2. Open `hedge.ipynb` and run all cells.
3. Tables are saved in `results/` and figures in `figures/`.

## References

[1] TreasuryView. What is hedging? https://www.treasuryview.com/en/what-is-hedging/

[2] Hull, J. C. *Options, Futures, and Other Derivatives*, Chapter 3: Hedging strategies using futures.

[3] Federal Reserve Bank of St. Louis (FRED). Crude Oil Prices: Brent – Europe (DCOILBRENTEU). https://fred.stlouisfed.org/series/DCOILBRENTEU

[4] Federal Reserve Bank of St. Louis (FRED). Kerosene-Type Jet Fuel Prices: U.S. Gulf Coast (DJFUELUSGULF). https://fred.stlouisfed.org/series/DJFUELUSGULF

[5] Lim, S. H. and Turner, P. A. (2016). Airline Fuel Hedging: Do Hedge Horizon and Contract Maturity Matter? *Journal of the Transportation Research Forum*, 55(1). https://ageconsearch.umn.edu/record/262651

[6] Kumins, L. and Bamberger, R. (2006). *Oil and Gas Disruption From Hurricanes Katrina and Rita*. Congressional Research Service, Report RL33124. https://www.everycrsreport.com/reports/RL33124.html

[7] Oil & Gas Journal (12 September 2008). Hurricane Ike idles 21% of US refining capacity. https://www.ogj.com/general-interest/article/17268231/hurricane-ike-idles-21-of-us-refining-capacity

[8] U.S. Energy Information Administration (11 September 2017). Hurricane Harvey caused U.S. Gulf Coast refinery runs to drop, gasoline prices to rise. Today in Energy. https://www.eia.gov/todayinenergy/detail.php?id=32852

[9] International Energy Agency (2022). Oil Market Report – June 2022. https://www.iea.org/reports/oil-market-report-june-2022

[10] U.S. Energy Information Administration (8 June 2026). U.S. jet fuel production rises after prices doubled in March. Today in Energy. https://www.eia.gov/todayinenergy/detail.php?id=67764
