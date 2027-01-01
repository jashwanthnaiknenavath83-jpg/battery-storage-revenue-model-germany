# Battery Storage Revenue Model, Germany

How much money can a battery earn in Germany by buying electricity when it is cheap and selling it when it is expensive?

**Status:** Part 1 finished (revenue from price differences). Part 2 in progress (battery cost and investment return).

## The idea in simple words
Solar plants all produce at midday, so midday prices are low. Evening prices are higher. A battery charges at midday and sells in the evening. This project uses real German hourly prices (SMARD, 2024 and 2025) and calculates the best possible daily profit of a battery.

## Results so far (best case, per 1 MW of battery)
| Year | 1-hour battery | 2-hour battery | 4-hour battery |
|---|---|---|---|
| 2024 | 43,669 EUR | 79,715 EUR | 126,113 EUR |
| 2025 | 48,876 EUR | 89,230 EUR | 143,337 EUR |

- A 2-hour battery earned about 89,000 EUR per MW in 2025 in this best case. A 50 MW battery would be 50 times that.
- A 4-hour battery earns more, but not double a 2-hour battery.
- Real batteries do not know tomorrow's prices exactly, so real revenue is lower. At 60 to 80% of the best case, the 2-hour battery earns about 53,500 to 71,400 EUR per MW in 2025.

## How it works
For every day, the computer finds the best hours to charge and discharge (linear programming), with these rules: starts the day empty, limited power, limited storage size, 90% round-trip efficiency, and a small wear cost of 2 EUR per MWh.

## How to run
Open `notebooks/01_battery_dispatch.ipynb` in Google Colab, click Runtime, then Run all, and choose the price file from the `data` folder when asked.

## Limitations
- Day-ahead market only (no intraday, balancing or reserve markets)
- The battery knows the next day's prices in advance, so results are a best case
- Each day starts with an empty battery
- No grid fees, connection costs or taxes yet

## Next steps
- Add battery cost and calculate the investment return (IRR)
- Combine the battery with a solar plant and test if it improves the solar price

## Data and credits
- Market data: Bundesnetzagentur | SMARD.de (CC BY 4.0)
- Related project: [50 MW solar project finance model](https://github.com/jashwanthnaiknenavath83-jpg/solar-project-finance-model-germany)
