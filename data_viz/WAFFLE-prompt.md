# 🧇 WAFFLE: the exact prompt

*From @codewithboi · Unusual data viz #10: the waffle chart*

## How to use it

1. **Get the data.** Go to [populationpyramid.net](https://www.populationpyramid.net), open a country, pick the year, and click **Download CSV** under the chart. Do this once per country. Name each file `Country-Year.csv`, for example `Germany-2025.csv`.
2. **Turn on code execution.** In Claude, go to Settings and turn on **code execution and file creation**.
3. **Paste the prompt.** Attach your CSVs, paste the prompt below and press enter.
4. **Open your chart.** Download `waffle.html` and open it in your browser. Hover over the squares.

**Want my exact chart?** Change nothing. The defaults in [brackets] build my version: Germany, Italy and Ireland, 2025, ages 45+.

**Want your own version?** Only edit the parts in [brackets]. You can change the countries, the age cut-off, the colours or the title.

---

## The prompt (copy everything below this line)

I've attached [3] CSV files downloaded from PopulationPyramid.net: [Germany-2025.csv, Italy-2025.csv, Ireland-2025.csv].

**About the files**
- Each file has 3 columns, Age;M;F, with a row for each 5-year age group (0-4, 5-9 ... 100+). M and F are the number of men and women.
- They are separated by semicolons, and the numbers use dots as thousands separators (1.912.931 means 1912931).
- Files may start with an invisible BOM character and use Windows line endings. Read them with pandas: `sep=";"`, `thousands="."`, `encoding="utf-8-sig"`, and drop empty rows.
- There's no country or year column. Take both from the file name (`Germany-2025.csv` gives Germany and 2025). The source is "PopulationPyramid.net (UN World Population Prospects)".

**Goal:** show what % of each country's population is [45] years old or older.

**Data steps**
- Total = M + F for each age group.
- Take the start age of each group (0-4 gives 0, 100+ gives 100). People [45]+ means every group starting at [45] or above.
- For each country, calculate:
  - % aged [45]+, exact and rounded to a whole number
  - people [45]+ in millions
  - total population in millions
  - % aged 65+
  - share of women among the [45]+
  - the largest 5-year age group
- Each country is its own whole: N filled squares plus (100 - N) empty squares. Assert that every waffle has exactly 100 squares.
- Before plotting, print a table with Country, exact % and rounded %, so I can check the numbers.

**Chart (Python, Altair)**
- One 10 x 10 waffle per country. One square = 1% of that country's population.
- Build a 100-row table per country, one row per square: x = i % 10, y = i // 10. Fill from the bottom row up, so the first N squares are filled.
- Use `mark_square`, sized so the squares nearly touch.
- Filled colours: [Germany #64165D, Italy lilac #B6A3D6, Ireland mint #A7E8D7]. Empty squares #E0E0E0. If I add more countries than colours, pick matching colours for the rest.
- Put the waffles side by side, biggest share on the left.
- Above each waffle, put its country name, centred.
- Under each waffle, put its percentage: big, bold and centred, in a darker version of that country's colour so it stays readable on white ([Germany #64165D, Italy #7B5EA7, Ireland #2E8B73]).
- No axes, no legend, white background.
- One title only, bold, [Georgia] with a serif fallback, centred: "[Percentage of population that is 45 years old and older (2025)]". No subtitle.
- Leave generous space between the title, the country names, the waffles and the percentages.

**Hover pop-up (tooltip on every square)**
Show these fields:
- Country
- Aged [45]+, with one decimal
- People [45]+, in millions
- Total population, in millions
- Aged 65+ %
- Women among [45]+ %
- Largest age group
- Source, with the year

**Save**
- Save the chart as `waffle.html` and the code as `waffle_chart.py`. Give me both as downloads.
- [Optional: also export `waffle.png` at 1080 x 1350 for Instagram.]

---

## Remix ideas

| Swap this | For this |
|---|---|
| [45] | 65 for "how many retirees", or 18 for "how many adults" |
| Countries | Your own country, or Kenya, Nigeria and South Africa vs Germany |
| Population data | Any part-to-whole metric: % of a city that's built up, % of a budget spent on salaries, % of users on mobile. Describe your columns in "About the files". |

Tag @codewithboi when you post yours. Next up: #9.
