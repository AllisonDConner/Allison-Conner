---
type: brief
engagement: perfect-competition
capability: marginal-analysis
date: 2026-09-29
---

# Perfect Competition — engagement brief

*Second attempt*

## The problem

The farmer needs to decide the most appropriate mix of vegetables (tomatoes, carrots and mesclun) in the farm's 64 planting beds to maximize the profitability of the farm over a 36-week season. Each of the vegetables will yield a different price at market, requires different amounts of care, and will incur different costs to grow it.

| Crop | Bed cap | Revenue / bed | Field hrs / wk / bed | Fertilizer / bed | Diminishing-returns rate |
|----------|-------------|-------------------|--------------------------|----------------------|------------------------------|
| Tomatoes | 20          | $8,800           | 2.5                      | $880                | 10%                          |
| Carrots  | 20          | $2,094           | 0.833                    | $440                | 2.5%                         |
| Mesclun  | 30          | $2,700           | 1.25                     | $880                | 1.25%                        |

Tomatoes bring in the most at market by far, $8,800 a bed, but require the most tending, 2.5 field hours a week per bed. Mesclun brings in $2,700 a bed and is the middle crop for labor at 1.25 hours, but it costs as much in fertilizer as tomatoes. Carrots are the least difficult and expensive to grow, at 0.833 hours and $440 of fertilizer a bed, but bring in the lowest amount of money at market, $2,094 a bed.

The farm has to work inside these limits:

- **Beds.** There are 64 beds. The bed caps add up to 70, so the farm cannot plant every crop to its cap. Something has to give.
- **Labor.** There are 6,480 field hours for the season. 720 are the farmer's own: they are paid $50,000 for 1,440 hours, and half of those hours are in the field. The other 5,760 come from up to four temporary workers, each paid $25,000 for 1,440 field hours.
- **Fixed costs.** The farm pays $20,000 for the season no matter what it plants.

Diminishing returns in this case means labor that climbs as more beds of a crop are planted. The labor for q beds of one crop is q × hours/week/bed × 36 × (1 + rate)^q. So each extra bed doesn't just add its own hours. It makes every bed of that crop take more work. Tomatoes climb fastest at 10% a bed, carrots at 2.5%, and mesclun at 1.25%. So the crop that pays the most per bed is also the one whose labor runs away fastest.

If the choice of vegetables is poor then you will not maximize the profit for the farm. Worse, if it is particularly bad, the farm will not cover its labor and fixed costs, will lose money and possibly go out of business.

## What I am assuming

The prices, fertilizer costs, labor hours, wages and rates of diminishing returns are all given in advance by the case and do not change during the season.

I am also assuming:

- The farm is one small grower among many at the farmers' market. It can sell everything it grows at the market price, and planting more tomatoes does not lower the price of tomatoes.
- Every bed is the same size and quality, and each bed grows one crop for the whole season.
- These three crops are the only choices.
- Temporary workers are hired for the whole season or not at all, so labor cost goes up in steps of $25,000, not hour by hour. The farmer's own $50,000 is paid regardless.
- Profit means revenue minus fertilizer, the farmer's pay, the temporary workers' pay and the $20,000 fixed cost.

For a real farm:

If I had more time and more data I would like to see the crops that the farmer had planted in previous years and how profitable each mix was. I would also be concerned about the weather predictions for the upcoming year to help decide what crops are more likely to thrive. The effects of climate change would also be a factor worth investigating. None of these are in the model, which treats the season as known in advance.

## Hypothesis

First guess:

I believe the mix should include all three types of vegetables. Before building any model I recommended the following:

- 32 beds of Mesclun
- 16 beds of Carrots
- 16 beds of Tomatoes

Problems with first guess:

Working through the case's numbers, I can already see it has three problems:

- **The mesclun cap.** 32 beds of mesclun is over the cap of 30, so the model cannot plant this mix as written.
- **Labor.** By the labor formula, this mix needs about 9,472 field hours against the 6,480 the farm has. That is nearly 3,000 hours over.

Before I put this all into Excel and really do all the math my guess would be to max out the Mesclun maybe and have a small amount of the other vegetables.

Mesclun = 30 beds (max)

Carrots = 20 beds

Tomatoes = 10 beds

**Tomatoes.** At $8,800 a bed, tomatoes bring in $7,920 a bed after fertilizer. That is more than four times what a carrot or mesclun bed brings in. On price alone you would plant all 20. What stops that is labor. The first tomato bed needs about 99 hours for the season. Because each new bed raises the labor on every tomato bed by 10%, the 12th bed adds about 565 hours, the 16th about 977, and the 20th about 1,651. The 16th tomato bed alone needs more hours than the farmer's own 720 field hours. Sixteen tomato beds together need about 6,617 hours, which is more than the farm has for all three crops. When I chose 16, I was weighing price against difficulty without these numbers. With them, I expect the model to plant fewer tomatoes than I predicted.

**Mesclun.** Mesclun has the lowest rate of diminishing returns at 1.25%, so its labor stays nearly flat as beds are added. The 16th mesclun bed adds about 65 hours and the 30th about 89. It brings in $1,820 a bed after fertilizer. That makes it the crop that can take the most beds without labor running away. I would still recommend it be the greater part of the planting. The reason is that it is cheap in labor, not that it is high-priced, as I first thought.

**Carrots.** Carrots bring in the least, $1,654 a bed after fertilizer, but they are the lightest on labor. The 16th carrot bed adds about 61 hours and the 20th about 72. I see them as filling the beds that tomatoes are too labor-hungry to take and that the mesclun cap closes off.

## How I would know I was wrong

I will test this against what my Solver/Excel model reports in Stage 1.2, with the labor constraint checked against 6,480 hours.

- **Tomatoes.** If the model's best tomato count is below 12 or above 20, my reasoning about where tomato labor stops paying for itself was wrong. Below 12 means I underestimated how fast tomato labor climbs. Above 20 is not possible because of the cap.
- **All three crops.** If the model plants zero beds of any of the three crops, my belief that the mix should include all three was wrong.
- **Mesclun.** If mesclun does not come out as the largest crop, my reasoning that its flat labor makes it the backbone of the farm was wrong. The 32 beds themselves cannot happen because of the cap, so that part of the prediction is already wrong.
