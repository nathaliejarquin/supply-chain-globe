# Supply chain globe

An interactive, futuristic 3D globe for watching a global supply chain, the cash moving through it, and what consumers are buying.

**Live site:** https://nathaliejarquin.github.io/supply-chain-globe/

## What it shows

- **Routes** – factories, suppliers, ports, distribution centres and retail markets, with lanes coloured by status (active, delayed, disrupted).
- **Cash $** – goods value per lane per week (line width and labels), and consumer cash flowing back from retail markets.
- **B2C spend** – consumer spend per market, with sales at risk when an upstream lane is delayed or disrupted.
- **Social** – mentions, sentiment, trending topics and spend by category (electronics, apparel, grocery, beauty, home, toys & gaming).
- **Art** – art spend by category and the drawing subjects people most want (pet portraits, anime-style characters, florals, tattoo designs and more), with named examples per market.
- **Opportunities** – ranked B2C business ideas, including low-capital, solo-friendly ones, with start-up cost, effort, time to launch and first steps.
- **Change ledger** – every daily change to sites and lanes, with a date stepper to replay the network.
- **Foundry sync** – loads sites, lanes and change events from a Palantir Foundry ontology, or imports pasted JSON.

## Data

All figures are **sample data** generated in the page. Named drawing-subject examples are real, popular subjects, but their rankings and request counts are not measured. Connect Palantir Foundry (Foundry sync tab) or paste your own JSON to replace the demo data.

## Running it

It is a single self-contained `index.html`. Open it in a browser, or host it on any static host. It loads d3, topojson-client and the world-atlas country map from cdn.jsdelivr.net.

For live Foundry data, the hosting origin must be allowed in Foundry's CORS policy (Control Panel → CORS), or run it behind a small proxy that adds the Foundry token.
