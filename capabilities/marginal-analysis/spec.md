# Perfect Competition - Analysis

## 1. Where does the money crop stop, and why there?

Find the crop that earns the most revenue per bed. Does your model plant it all the way to its cap? If it stops short, find the bed where it stops and read the marginal cost on either side of it. What is the decision variable here: revenue per bed, or something else?

Mesclun is the highest revenue earning plant. In my hypothesis I suggested it should be maxed out. It used the maximum number of beds of Mesclun allowed. 30 beds ended up being the correct answer and it took Mesclun all the way to the cap.

Carrots were the next most profitable vegetable and that went to the maximum of 20 beds.

10 beds for tomatoes took the price to the limit so tomatoes stopped there.

## 2. Which constraints bind, and what would relaxing one be worth?

List every constraint in your model and mark each as binding or slack at your optimum. For a crop that stops at a cap, compare its marginal cost with its price at that cap: is the economics ending production there, or a fence? What would one more unit of each binding constraint add to profit, and where in your model or Solver's sensitivity report do you read that number? Is any slack constraint worth spending a dollar on?

Mesclun and carrots maxed out the number of beds they could use. Tomatoes used the last of the remaining money to get to 10 beds. Obviously if there were higher caps on mesclun and carrots that may have been more profitable.

The workbook's Optimize sheet reports all of this: the bed-cap flags, the bed slack, the labor slack, and the "What stopped…" lines for each crop.

| **Constraint**              | **Limit** | **Used at optimum** | **Status**        |
|-----------------------------|-----------|---------------------|-------------------|
| Tomato bed cap              | 20 beds   | 10                  | Slack (10 beds)   |
| Carrot bed cap              | 20 beds   | 20                  | **Binding**       |
| Mesclun bed cap             | 30 beds   | 30                  | **Binding**       |
| Total beds                  | 64        | 60                  | Slack (4 beds)    |
| Labor hours (own + 4 temps) | 6,480 hrs | 5,277               | Slack (1,203 hrs) |

**Economics or fence?** Both caps are fences. In each case the next bed would earn more than it costs. For carrots the 20th bed costs \$1,688 against a \$2,094 price. A 21st bed would cost \$1,741, still well under the price. For mesclun the 30th bed costs \$2,420 against a \$2,700 price. A 31st bed would cost \$2,453. Tomatoes are the opposite case. They stop at 10 beds, half their cap, because the 11th bed would cost \$9,390 against \$8,800.

## 3. Does any marginal cost curve ever fall, and what would explain it?

Chart marginal cost against beds for each crop. If any curve dips before it climbs, find the bed where it happens and look at what changes in your labor calculation there. Did the physical returns change, or did the cost of the next hour of work change? What does your answer say about what a marginal cost curve measures?

**Chart 1: Tomatoes: marginal cost per bed vs price** (line chart in the original; its data points are below, in \$ per bed)

| Beds | MC, tomatoes alone | MC, others at optimum | Price |
|---:|---:|---:|---:|
| 1 | \$4,317.28 | \$2,598.64 | \$8,800.00 |
| 2 | \$5,004.74 | \$2,942.37 | \$8,800.00 |
| 3 | \$5,795.31 | \$3,337.66 | \$8,800.00 |
| 4 | \$6,702.75 | \$3,791.38 | \$8,800.00 |
| 5 | \$7,660.43 | \$4,311.26 | \$8,800.00 |
| 6 | \$4,906.02 | \$4,906.02 | \$8,800.00 |
| 7 | \$5,585.41 | \$5,585.41 | \$8,800.00 |
| 8 | \$6,360.42 | \$6,360.42 | \$8,800.00 |
| 9 | \$7,243.37 | \$7,243.37 | \$8,800.00 |
| 10 | \$8,248.11 | \$8,248.11 | \$8,800.00 |
| 11 | \$9,390.17 | \$9,390.17 | \$8,800.00 |
| 12 | \$10,686.96 | \$10,686.96 | \$8,800.00 |
| 13 | \$12,158.01 | \$12,158.01 | \$8,800.00 |
| 14 | \$13,825.19 | \$13,825.19 | \$8,800.00 |
| 15 | \$15,713.03 | \$15,713.03 | \$8,800.00 |
| 16 | \$17,848.98 | \$17,848.98 | \$8,800.00 |
| 17 | \$20,263.80 | \$20,263.80 | \$8,800.00 |
| 18 | \$22,991.89 | \$22,991.89 | \$8,800.00 |
| 19 | \$26,071.76 | \$26,071.76 | \$8,800.00 |
| 20 | \$29,546.49 | \$29,546.49 | \$8,800.00 |

**Chart 2: Carrots: marginal cost per bed vs price** (line chart in the original; its data points are below, in \$ per bed)

| Beds | MC, carrots alone | MC, others at optimum | Price |
|---:|---:|---:|---:|
| 1 | \$1,507.21 | \$973.61 | \$2,094.00 |
| 2 | \$1,560.57 | \$1,000.29 | \$2,094.00 |
| 3 | \$1,615.94 | \$1,027.97 | \$2,094.00 |
| 4 | \$1,673.36 | \$1,056.68 | \$2,094.00 |
| 5 | \$1,732.93 | \$1,086.47 | \$2,094.00 |
| 6 | \$1,794.70 | \$1,117.35 | \$2,094.00 |
| 7 | \$1,858.76 | \$1,149.38 | \$2,094.00 |
| 8 | \$1,925.17 | \$1,182.58 | \$2,094.00 |
| 9 | \$1,994.01 | \$1,217.01 | \$2,094.00 |
| 10 | \$2,065.37 | \$1,252.68 | \$2,094.00 |
| 11 | \$2,139.32 | \$1,289.66 | \$2,094.00 |
| 12 | \$2,215.96 | \$1,327.98 | \$2,094.00 |
| 13 | \$2,295.37 | \$1,367.68 | \$2,094.00 |
| 14 | \$2,377.63 | \$1,408.82 | \$2,094.00 |
| 15 | \$2,462.85 | \$1,451.43 | \$2,094.00 |
| 16 | \$2,551.12 | \$1,495.56 | \$2,094.00 |
| 17 | \$1,675.33 | \$1,541.27 | \$2,094.00 |
| 18 | \$1,588.61 | \$1,588.61 | \$2,094.00 |
| 19 | \$1,637.62 | \$1,637.62 | \$2,094.00 |
| 20 | \$1,688.37 | \$1,688.37 | \$2,094.00 |

**Chart 3: Mesclun: marginal cost per bed vs price** (line chart in the original; its data points are below, in \$ per bed)

| Beds | MC, mesclun alone | MC, others at optimum | Price |
|---:|---:|---:|---:|
| 1 | \$2,461.93 | \$1,670.96 | \$2,700.00 |
| 2 | \$2,501.48 | \$1,690.74 | \$2,700.00 |
| 3 | \$2,541.77 | \$1,710.88 | \$2,700.00 |
| 4 | \$2,582.81 | \$1,731.41 | \$2,700.00 |
| 5 | \$2,624.62 | \$1,752.31 | \$2,700.00 |
| 6 | \$2,667.21 | \$1,773.61 | \$2,700.00 |
| 7 | \$2,710.59 | \$1,795.30 | \$2,700.00 |
| 8 | \$2,754.78 | \$1,817.39 | \$2,700.00 |
| 9 | \$2,799.78 | \$1,839.89 | \$2,700.00 |
| 10 | \$2,845.62 | \$1,862.81 | \$2,700.00 |
| 11 | \$2,892.31 | \$1,886.15 | \$2,700.00 |
| 12 | \$2,939.85 | \$1,909.92 | \$2,700.00 |
| 13 | \$2,988.27 | \$1,934.13 | \$2,700.00 |
| 14 | \$2,522.48 | \$1,958.79 | \$2,700.00 |
| 15 | \$1,983.89 | \$1,983.89 | \$2,700.00 |
| 16 | \$2,009.46 | \$2,009.46 | \$2,700.00 |
| 17 | \$2,035.49 | \$2,035.49 | \$2,700.00 |
| 18 | \$2,061.99 | \$2,061.99 | \$2,700.00 |
| 19 | \$2,088.98 | \$2,088.98 | \$2,700.00 |
| 20 | \$2,116.45 | \$2,116.45 | \$2,700.00 |
| 21 | \$2,144.43 | \$2,144.43 | \$2,700.00 |
| 22 | \$2,172.91 | \$2,172.91 | \$2,700.00 |
| 23 | \$2,201.90 | \$2,201.90 | \$2,700.00 |
| 24 | \$2,231.42 | \$2,231.42 | \$2,700.00 |
| 25 | \$2,261.47 | \$2,261.47 | \$2,700.00 |
| 26 | \$2,292.06 | \$2,292.06 | \$2,700.00 |
| 27 | \$2,323.20 | \$2,323.20 | \$2,700.00 |
| 28 | \$2,354.90 | \$2,354.90 | \$2,700.00 |
| 29 | \$2,387.16 | \$2,387.16 | \$2,700.00 |
| 30 | \$2,420.00 | \$2,420.00 | \$2,700.00 |

Each crop's curve dips when planted on its own. None of them dip with the other crops held at the optimum.

**Where each dip happens.** The marginal cost below is fertilizer plus the extra hours the bed adds, each hour charged at the wage paid for it:

| **Crop** | **Bed before the dip** | **Dip bed(s)**                   | **Extra hours for each bed** | **Wage on those hours**                                                    |
|----------|------------------------|----------------------------------|------------------------------|----------------------------------------------------------------------------|
| Tomatoes | Bed 5: \$7,660         | Bed 6: \$4,906                   | 198 → 232                    | Bed 5 is 193 of your hours at \$34.72; bed 6 is all temp hours at \$17.36  |
| Carrots  | Bed 16: \$2,551        | Bed 17: \$1,675; bed 18: \$1,589 | 60.8 → 63.4 → 66.2           | Bed 16 is all yours; bed 17 is 8 of yours and 56 temp; bed 18 is all temp  |
| Mesclun  | Bed 13: \$2,988        | Bed 14: \$2,522; bed 15: \$1,984 | 60.7 → 62.1 → 63.6           | Bed 13 is all yours; bed 14 is 33 of yours and 30 temp; bed 15 is all temp |

## 4. Would each crop make money on its own, and does that matter?

Charge the full fixed cost to one crop at a time and see whether it ever makes a profit. Then compare that with what your optimum plants. Which costs belong in the decision to plant one more bed, and which are owed whether or not you plant? Which comparison settles it: price against marginal cost, against average variable cost, or against average total cost?

No crop except tomatoes survives being charged the full \$20,000 fixed cost, and the optimum plants all three anyway. That's the point: the fixed cost doesn't belong in the decision about what to plant.

**Each crop charged the full \$20,000**

| **Crop** | **Planted alone, best plan** | **Inside the optimum: contribution minus \$20,000** | **Farm profit if the crop is dropped and the rest re-optimized** |
|----------|------------------------------|-----------------------------------------------------|------------------------------------------------------------------|
| Tomatoes | 10 beds: **+\$6,176**        | +\$13,146                                           | \$4,100 (down \$38,675)                                          |
| Carrots  | 20 beds: **−\$16,480**       | −\$6,309                                            | \$26,756 (down \$16,019)                                         |
| Mesclun  | 30 beds: **−\$11,919**       | −\$4,062                                            | \$22,195 (down \$20,580)                                         |

The optimum is 10 / 20 / 30 with a profit of \$42,775. Charge carrots or mesclun the whole fixed cost and they look like losers that should go. But dropping either one costs the farm \$16,000–\$21,000. The \$20,000 doesn't leave with them: it stays owed, so dropping a crop just gives up that crop's contribution.
