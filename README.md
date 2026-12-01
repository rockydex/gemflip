# GemFlip — starter website

A responsive, no-build-step starter for a sports-card market and grading analytics website.

## Run it
Open `index.html` in a modern browser. It uses plain HTML, CSS and JavaScript; no build tools or paid hosting are required to preview it.

## Included
- Searchable demo card table with sport filters and sorting
- Raw, PSA 10, and PSA 9 price comparison
- PSA 10 gem-rate display
- Probability-weighted PSA 10 / PSA 9 grading calculator
- Planned separate PSA 9 and PSA 10 sold-sales tracking
- Responsive desktop and mobile layout

## Data integrity
All prices, gem rates, trends, and counts are illustrative demo data. No live price or grading provider is connected. Do not make buying or grading decisions from these placeholders. The live version should distinguish sold prices from asking prices and match exact year, set, card number, parallel, and variation.

## Publish for free
Create a free GitHub account, then create a public repository named `gemflip`. Upload `index.html` and enable GitHub Pages from repository Settings > Pages. The site can then be published on a free `github.io` address. A custom domain is optional and usually costs money.

## Next development steps
1. Publish this static frontend on free hosting.
2. Confirm permitted data access and API terms for raw, PSA 9, PSA 10 sales, population, and gem-rate information.
3. Add a server-side data layer only after a provider/API is approved; never expose private API keys in frontend JavaScript.
4. Add source links, timestamps, sale counts, median/average methodology, and exact card identity matching.
