# WAFFLE prompt

I've attached xxx data e.g country population data in excel or csv format.. Build me one self-contained HTML file with an interactive waffle chart.

**Data**
- Read the CSV. It may be Windows-1252 (latin-1) encoded, not UTF-8, so handle that.
- *Group total Sales by Segment. (this is important so edit to what you want to show)*
- Turn the shares into exactly 100 squares using the largest remainder method, so the squares always add up to 100 (normal rounding can give 99 or 101).
- Before you write the file, print a small table (segment, sales, share %, squares) so I can check the numbers.

**Chart**
- A 10 x 10 grid. Each square is 1% of total sales. Fill row by row from the top left, biggest segment first.
- One colour per segment: orange #f97316, violet #a78bfa, sky blue #38bdf8.
- Rounded squares with a small gap. Dark background #0d0d12, JetBrains Mono from Google Fonts.
- The title states the finding, for example "Half of all Superstore revenue comes from Consumers".
- Subtitle: "Share of total sales by customer segment, [date range from Order Date] · 1 square = 1%".
- A legend under the grid with each segment and its %.
- Source line: "Data: Superstore sample dataset (Kaggle)".

**Hover pop-up**
When I hover a square, highlight every square of that segment, dim the rest, and show a pop-up with:
- segment name and share of sales
- total sales and total profit in $
- profit margin %
- number of orders (unique Order ID)
- what one square is worth in $

**Rules**
- Plain HTML, CSS and JavaScript, no chart libraries. Put the data inside the file as JSON so it opens offline.
- On a phone, a tap shows the pop-up.
- Name the file waffle_chart.html and give it to me as a download.
