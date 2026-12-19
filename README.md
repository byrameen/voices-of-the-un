# Voices of the UN

**🌐 Live site: https://orientalist02-maker.github.io/voices-of-the-un/**

An interactive website that explores 11,141 speeches given at the UN General Assembly's General Debate from 1946 to 2025: what countries talk about, how that has changed, and why topics suddenly spike.

## Why I made this
As a Model UN delegate, I know how hard it is to research a country's position. We search Google again and again, read long speeches and end up guessing. With this tool, a delegate, or anyone curious about a country, can pick a country and a topic and see within seconds what that country has actually said over the years.

## What you can do on the site
- **3D globe:** spin a real NASA image of Earth, hover over any country to drop a pin, and click to fly to it
- **Country briefing:** pick a country and a topic to read its own words from its speeches, copy quotes for a position paper, or read its latest full speeches
- **Explore:** chart how often any of 40 topics was mentioned each year, compare two topics, or compare Pakistan with the world
- **World map:** see which countries talk about a topic most, by decade
- **Stories:** the biggest spikes and the events behind them

## Key findings
The biggest spikes happened when something big happened **just before** the General Debate:
- **Terrorism:** 9% of speeches in 1970 → 72% in 1972, weeks after the Munich Olympics attack, and 100% in 2001, after 9/11
- **Nuclear:** 87% in 1996, when the Nuclear-Test-Ban Treaty was signed during debate week
- **Climate change:** 14% in 2006 → 84% in 2007, after a UN climate summit held the day before the debate
- **Refugees:** an all-time high of 63% in 2016, after a UN refugee summit held the day before the debate
- **Pandemic:** 4% in 2019 → 97% in 2020, during COVID-19

Some spikes came from shocks nobody planned. Others came from summits the UN scheduled itself, which suggests the UN can help shape what the whole world talks about.

**Pakistan:** it has spoken at every General Debate since 1948, and mentions "nuclear" about 3 times as often as other countries.

## How I built it
- **Analysis:** Python (pandas) in Google Colab (see `01_explore.ipynb`)
- **Website:** HTML, CSS and JavaScript, with Chart.js (charts), globe.gl (3D globe) and D3 (world map)
- **Hosting:** GitHub Pages

## Files
- `01_explore.ipynb`: my analysis notebook
- `index.html`: the website
- `un_words.json`: yearly numbers for 40 topics
- `un_countries.json`: numbers for each country (used by the globe, map and flags)
- `A.json` to `Z.json`: speech quotes and latest speeches for each country (used by the briefing)

## Data
This project uses the **UN General Debate Corpus (UNGDC)**: English transcripts of 11,141 speeches given by UN member states at the General Debate, 1946–2025.

**Original dataset by:** Alexander Baturo, Niheer Dasandi and Slava Jankin.
Paper: Jankin, Baturo & Dasandi (2025), "Words to unite nations: The complete United Nations General Debate Corpus, 1946–present", *Journal of Peace Research*.

**Version used here:** Harvard Dataverse, version 14 (March 2026), file `UNGDC_1946-2025.tar.gz`, https://doi.org/10.7910/DVN/0TJX8Y (licence: CC0 1.0). The raw dataset is not included in this repo.

**Images:** Earth imagery from NASA's Blue Marble. General Assembly hall photo by Patrick Gruban, CC BY-SA 2.0, via Wikimedia Commons. Flags from flagcdn.com.

## AI use
I used Claude (AI) as a tutor for coding guidance, feedback and editing.

## Status
✅ Live. Possible next step: add speeches from 2023 onwards when a newer dataset is available.
