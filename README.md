# PPC for Virtual REI

A pair of tools for virtual real estate investors running pay-per-click campaigns:

1. **Reality vs Fantasy Board** — side-by-side comparison of what new advertisers expect vs what actually happens at each stage of the funnel.
2. **Financial Projection Calculator** — interactive calculator that models leads, appointments, contracts, closes, revenue, and ROAS from your ad spend and conversion rates. State is encoded in the URL, so any scenario is one click away from being shareable.

## Live URL

(your-railway-url-once-deployed)

## Files

- `index.html` — landing page linking to the two tools
- `ppc-reality-vs-fantasy-board.html` — discussion board
- `ppc-financial-projection-calculator.html` — calculator
- `package.json` — Railway uses this to run `serve`

## Running locally

```bash
npm install
npx serve -s . -l 3000
```

Then open http://localhost:3000

## Deploy

The site is fully static and is hosted on Railway. Push to `main` and Railway rebuilds.
