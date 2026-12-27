# Kaat Check

Check a mandi sale slip (parchi) before you take the money. Works in English and Urdu.

## The problem

When a farmer sells paddy, wheat or another crop at a mandi or mill, the buyer takes weight off for empty bags, moisture and dirt, then takes commission and labour off the money. The farmer gets one final figure that is hard to check on the spot.

- In lower Sindh, paddy growers reported cuts of about 4 to 5 kg in every 40 kg over moisture ([Dawn, 13 October 2025](https://www.dawn.com/news/1948408)).
- In Qambar-Shahdadkot district, a dispute over paddy deductions kept a grain market closed for weeks ([Dawn, 2 December 2025](https://www.dawn.com/news/1958586)).
- Wheat growers in Punjab reported deductions of 2 to 2.5 kg per maund ([Dawn, 3 June 2026](https://www.dawn.com/news/2004711)).

## What it does

Three short screens ask for the figures on the slip: what was sold (bags, scale weight, rate per 40 kg), what was cut (weight cuts, commission, labour) and what was paid. The result draws the bags as a stack of jute sacks and takes the cuts off the top, so it is easy to see how many sacks' worth never turned into money. It also shows:

- what you should receive, line by line
- how much is short, if anything
- the real rate you got for every 40 kg you brought
- whether a moisture cut is more than drying explains
- saved sales side by side, to compare buyers

## How to use it

Open `index.html` in any browser. There is nothing to install and no server. The page makes no network requests of its own, so a copy saved on the phone works without internet. Saved sales stay in that browser.

To run it over a local server:

```
python3 -m http.server 8000
```

then open `http://localhost:8000`.

## The sums

- Weight paid for = scale weight − empty bags − kaat
- Value = weight paid for × rate ÷ 40
- Money due = value − commission (% of value) − labour (per bag) − other cuts
- Weight after drying = weight × (100 − meter reading) ÷ (100 − allowed moisture)

## What was tested

Automated browser checks in headless Chrome at 360 px wide (light and dark) and 1280 px wide: the example sale worked out by hand, moving between the screens, the sack counts, unit switching, overpaid and underpaid cases, wrong and very large inputs, Urdu digits, saving, removing and comparing sales, reload, Urdu right to left layout, and no console errors.

## Known limits

- Not yet tried on a real low-end phone or with farmers.
- The Urdu wording has not been reviewed by a native reader from a farming area.
- The Urdu typeface depends on the fonts installed on the phone.
- The 22% moisture limit filled in by default was set for paddy in one district (Tando Muhammad Khan, 2025 season). Change it to the limit agreed in your area, especially for other crops.
- It only does arithmetic on what you type. It does not know the rules of any mandi and it is not legal advice.

## Sources and licences

- Drying formula: the worked example from the IRRI Rice Knowledge Bank, as given by [Agriculture Institute](https://agriculture.institute/paddy-processing/wet-dry-basis-moisture-content-grains)
- Moisture limit and reported cuts for paddy: [Dawn, 13 October 2025](https://www.dawn.com/news/1948408)

No external datasets, libraries or fonts are bundled. The code is under the MIT licence.
