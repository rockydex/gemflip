# GemFlip — four-sport starter website

A responsive, no-build-step sports-card market and grading analytics starter.

## Supported sports
- Baseball
- Basketball
- Football
- Soccer

## Included
- Searchable sample card table with sport filters and sorting
- Raw, PSA 10, and PSA 9 price comparison
- PSA 10 gem-rate display
- Probability-weighted PSA 10 / PSA 9 grading calculator
- Planned separate PSA 9 and PSA 10 sold-sales tracking
- Responsive desktop and mobile layout

## Important data note
Every displayed card price, gem rate, trend, and count is fictional demonstration data. The site does not currently connect to live sales, grading, or population feeds. Do not use these placeholders for buying or grading decisions. Exact matching in the live version must include year, set, card number, parallel, variation, and grade.

## Deploy
This is a static site. Upload `index.html` to the root of the public GitHub repository and enable GitHub Pages from Settings > Pages, using branch `main` and folder `/ (root)`.

## Next development steps
1. Expand card identity fields and search filters.
2. Confirm provider terms and free-tier access for raw, PSA 9, PSA 10 sold transactions, population, and gem-rate data.
3. Add a server-side API only after a provider is approved; never expose private API keys in frontend JavaScript.
4. Show sold-date, sold-price, marketplace, source, sample count, and last-updated timestamps.
