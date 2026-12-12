Project 1 Objective:
Exploratory Data Analysis (EDA) on Superstore Retail Sales



Analyze customer purchase volume, monthly seasonality, category-wise revenue, and discount sensitivity using Python (Pandas/Seaborn) or Excel. Formulate at least 5 executive takeaways.
# Exploratory Data Analysis: Superstore Retail Sales

**Objective:** profile and clean the Superstore sales data, then identify what drives revenue and profit across customers, time, product categories and discount levels. The notebook ends with executive takeaways.

**Business questions**
1. Who buys the most (customer purchase volume and concentration)?
2. When do sales peak (monthly seasonality)?
3. Which categories, regions and segments drive revenue and, more importantly, *profit*?
4. At what discount level does profit turn negative?

Dataset Used: 


**Notebook map:
** 1 Setup and load 
· 2 Data quality 
· 3 Feature engineering 
· 4 Category / region / segment 
· 5 Customers 
· 6 Seasonality
· 7 Discount sensitivity 
· 8 Outliers 
· 9 Returns
· 10 Executive takeaways 
· 11 Limitations

*Interpretation:* the extreme losses are not data errors. They are discounted capital-equipment lines (3D printers, binding machines, laser printers), so they were kept.

## 10. Executive takeaways

> Each finding follows **Finding → Evidence → So what → Recommendation**. All figures come from the outputs above.

### Finding 1. Discounts above 20% lose money, and the loss is large
- **Evidence:** zero-discount lines earn a **29.5%** margin, 10-20% earn **11.6%**, 20-30% **-10.1%**, 30-50% **-24.8%**, and 50%+ **-119.2%**. Lines discounted more than 20% are only **15.8% of sales** but produce **-$135k** of profit, against **+$422k** from the rest. About **97%** of lines above 20% lose money, and every 50%+ line does. Spearman correlation of discount with profit is **-0.54**; with quantity it is about **0**.
- **So what:** the break-even discount sits between 20% and 30%. Deep discounts are not buying extra volume.
- **Recommendation:** set a hard 20% cap with manager approval above it, and stop 50%+ promotions outright (856 lines, -$76.6k). Caveat: this is correlation, and discounted items skew to certain products, so test the cap in a pilot.

### Finding 2. Furniture sells like Technology but barely earns
- **Evidence:** Technology leads with **$836k** sales (36.4%) and **$145k** profit (**17.4%** margin). Furniture is **$742k** (32.3%) but only **$18k** profit (**2.5%** margin). Office Supplies has **$719k** sales and **$122k** profit (**17.0%**). Within Furniture, **Tables lose $17.7k** (-8.6% margin on $207k sales) and **Bookcases lose $3.5k**.
- **So what:** a third of revenue is earning almost nothing, and one sub-category is subsidised by the rest.
- **Recommendation:** reprice or renegotiate supplier cost on Tables and Bookcases, and exclude them from promotions.

### Finding 3. Sales peak in Q4 and a September step-up, and the pattern repeats every year
- **Evidence:** **Nov + Dec = 29.5%** of all sales, and **Sep + Nov + Dec = 42.9%**. Q4 alone is **38%**, while Jan + Feb is only **6.7%**. November averages **$88k** per month against **$15k** for February. Annual sales grew from **$484k (2015)** to **$733k (2018)**, a **14.8% CAGR**, after a small dip in 2016 (-2.8%), then **+29.5%** in 2017 and **+20.4%** in 2018. The record month is Nov 2018 at **$118k**.
- **So what:** staffing, stock and cash needs are very uneven across the year.
- **Recommendation:** build inventory and temporary staffing plans from late August, and use the Jan-Feb trough for planned maintenance and clearance rather than deeper discounts.

### Finding 4. Discount-heavy states drive the profit problem, and two states carry the profit
- **Evidence:** Central has **21.8%** of sales but only a **7.9%** margin (West **14.9%**), with an average discount of **24%** versus **11%** in the West. Four states lose a combined **$70.9k**: **Texas (-$25.7k), Ohio (-$17.0k), Pennsylvania (-$15.6k), Illinois (-$12.6k)**, each with an average discount of **32-39%**. California and New York supply **52.5%** of total profit.
- **So what:** profit is concentrated and geographically fragile, and the loss-making states are the heavily discounted ones, not the weak-demand ones.
- **Recommendation:** review discount authority in Central and the four loss-making states, and protect service levels in California and New York.

### Finding 5. Customers are loyal; the issue is customer *profitability*, not retention
- **Evidence:** across **793** customers, the top 10% bring **30.6%** of sales and the top 20% bring **48.0%**, so concentration is moderate, not 80/20. **98.5%** of customers ordered more than once, with a median of **6** orders. Yet **155 customers (19.5%) are unprofitable**, and the #1 customer by sales (Sean Miller, **$25.0k**) has a profit of **-$2.0k**.
- **So what:** ranking VIPs by revenue would reward the wrong accounts, and acquisition is not the bottleneck.
- **Recommendation:** rank and tier customers by profit, and tie discount entitlements to customer-level margin.

### Finding 6. Segment is a minor lever; Consumer is the volume base
- **Evidence:** Consumer is **50.6%** of sales at an **11.6%** margin, Corporate **30.7%** at **13.0%**, and Home Office **18.7%** at **14.0%**. The full spread is **2.5 points**, much smaller than the gaps by category, discount, or region.
- **So what:** segment-targeted pricing will move profit far less than discount discipline.
- **Recommendation:** grow Home Office and Corporate selectively where margin is higher, but prioritise findings 1 and 2 first.

### Finding 7 (bonus). Returns put about 8% of sales at risk
- **Evidence:** **296 of 5,009 orders (5.9%)** were returned, covering **7.9% of sales** (about **$180k**), so returned orders are larger than average.
- **So what:** reported profit is likely overstated, and returns are not visible in the sales table itself.
- **Recommendation:** add return date and reason to the data, and analyse returns by category and discount level.


## 11. Limitations and next steps
- **No cost data.** `Profit` is given, but cost of goods, shipping cost and overhead are not, so margins cannot be decomposed.
- **Correlation, not causation.** Discounted lines are not randomly assigned. A controlled pilot is needed to confirm the 20% cap.
- **Synthetic-looking data.** Customer behaviour is unusually uniform (almost every customer is a repeat buyer), so retention conclusions should be treated with caution.
- **Returns are undated and unexplained**, and are treated here as order-level flags.
- **Next steps:** price elasticity by sub-category, customer lifetime profit, state-level discount policy, and a forecast of Q4 demand.



