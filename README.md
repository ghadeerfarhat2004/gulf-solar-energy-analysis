# How Far Has the Gulf Come on Solar Power?

An energy company is weighing which Gulf markets to enter. Who is ahead, who is just starting, and what would a higher solar share mean?

**Gulf solar output reached 28 TWh in 2024, and 54% of it was in the UAE.**

![How Far Has the Gulf Come on Solar Power?](images/solar_share.png)

## Findings and recommendations

| Finding | Recommendation |
|---|---|
| Solar was 8.6% of UAE power in 2024, the only Gulf state above the world average of 6.9% | Enter the UAE with operations and storage services, since building is well under way |
| Saudi solar output grew 6.7 times from 2022 to 2024, and its share is still only 1.8% | Put Saudi Arabia first for new projects: it is the Gulf's largest power market and growing fast |
| Solar is 0.3% or less of power in Kuwait and Bahrain | Begin with small pilots and study the rules before any large investment |

![Supporting chart](images/share_2024.png)

## Data

Yearly electricity data for the six Gulf states from 2014 to 2024, the last year available for all six when the analysis was made.

Source: [Our World in Data, Energy dataset](https://github.com/owid/energy-data) (Ember, Energy Institute). The extract used is saved in `data/`.

## Method and limits

- Share is measured on electricity generated in the country, not installed capacity.
- The source dataset is updated often, so a fresh download may differ slightly. The saved extract keeps these results reproducible.
- A market decision also needs prices, rules and competitors, which this data does not cover.

**Skills shown:** market comparison, trend analysis, scenario estimate.

## Run it

```bash
pip install -r requirements.txt
jupyter notebook analysis.ipynb
```

| Path | Content |
|---|---|
| `analysis.ipynb` | Full analysis with code, charts and results |
| `data/` | Result tables saved by the notebook |
| `images/` | Charts |

## بالعربية

مقارنة دول الخليج الست في الطاقة الشمسية من 2014 إلى 2024، لمعرفة من يتقدم ومن ما زال في البداية.

---

Ghadeer Farhat, data analyst. [LinkedIn](https://www.linkedin.com/in/ghadeer-farhat) · [More projects](https://github.com/ghadeerfarhat2004)
