# Kaat Check

Check a mandi sale slip (parchi) before you take the money. Opens in Urdu, switches to English, and reads the result aloud.

## The problem

When a farmer sells paddy, wheat or another crop at a mandi or mill, the buyer takes weight off for empty bags, moisture and dirt, then takes commission and labour off the money. The farmer gets one final figure that is hard to check on the spot.

- In lower Sindh, paddy growers reported cuts of about 4 to 5 kg in every 40 kg over moisture ([Dawn, 13 October 2025](https://www.dawn.com/news/1948408)).
- In Qambar-Shahdadkot district, a dispute over paddy deductions kept a grain market closed for weeks ([Dawn, 2 December 2025](https://www.dawn.com/news/1958586)).
- Wheat growers in Punjab reported deductions of 2 to 2.5 kg per maund ([Dawn, 3 June 2026](https://www.dawn.com/news/2004711)).

## What it does

The whole app is one mandi slip: printed headings, figures filled in blue, the shortfall in red. Each line has a picture, and tapping a picture says its name in Urdu. The large speaker button reads the result aloud and marks each part as it is read. The bags are drawn as sacks, with the missing money in red. It also shows:

- what you should receive, line by line
- how much is short, if anything
- the real rate you got for every 40 kg you brought
- whether a moisture cut is more than drying explains
- saved sales side by side, to compare buyers

## The voice

The Urdu reading is played from short clips stored inside the page, made with the Piper "Fasih" Urdu voice, so it works without internet. The words and whole number groups (such as "two thousand") were cut out of full spoken sentences and are played with a slight overlap, so the reading flows. If those cannot play, the phone's own Urdu voice is used if it has one.

It is a computer voice. To replace it with a real person, record the lines of `voice-clips-to-record.csv` as MP3 files with the names given, then rebuild the `CLIPS` object in `index.html` from those files (base64).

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

Automated browser checks in headless Chrome at 360, 390 and 1280 px wide: the example sale worked out by hand, the words the reading puts together for each result, stop and restart, every stored clip decoding, picture buttons, number wording up to crores, unit switching, overpaid and underpaid cases, wrong and very large inputs, Urdu digits, saving, removing and comparing sales, reload, both languages, no outside requests and no console errors.

## Known limits

- The voice has not been listened to by a person, and playback has not been tried on a real phone.
- Not yet tried with farmers.
- The Urdu wording has not been reviewed by a native reader from a farming area.
- English mode can only read aloud if the phone has an English voice.
- The 22% moisture limit filled in by default was set for paddy in one district (Tando Muhammad Khan, 2025 season). Change it to the limit agreed in your area, especially for other crops.
- It only does arithmetic on what you type. It does not know the rules of any mandi and it is not legal advice.

## Sources and licences

- Drying formula: the worked example from the IRRI Rice Knowledge Bank, as given by [Agriculture Institute](https://agriculture.institute/paddy-processing/wet-dry-basis-moisture-content-grains)
- Moisture limit and reported cuts for paddy: [Dawn, 13 October 2025](https://www.dawn.com/news/1948408)

Bundled in `index.html`:

- Noto Nastaliq Urdu, Copyright 2022 The Noto Project Authors (https://github.com/notofonts/nastaliq), SIL Open Font License 1.1
- Kalam, Copyright (c) 2014 Indian Type Foundry, SIL Open Font License 1.1
- Voice clips made with the Piper Urdu voice "Fasih" (`ur_PK-fasih-medium`, male), MIT licence according to its model card, packaged by [sherpa-onnx](https://github.com/k2-fsa/sherpa-onnx/releases/tag/tts-models)

The SIL Open Font License is at https://openfontlicense.org. The code is under the MIT licence.
