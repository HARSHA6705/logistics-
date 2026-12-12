# Maxxwell Logistics — corporate website

Static site, no build step: `index.html` (home), `services.html` (full service details), `css/styles.css`, `js/main.js`, `js/config.js`. Both pages share the same header and footer markup, so edit nav or footer links in both.

## Run locally

```bash
npm install
npm run dev
```

This starts the Vite dev server at http://localhost:5500 with live reload. The site itself has no build step, so you can deploy the files as-is to any static host (Netlify, Vercel, S3, nginx). Without Node, `python -m http.server 5500` also works.

## Connecting the backend (`js/config.js`)

| Setting | What it does | If left empty |
| --- | --- | --- |
| `formEndpoint` | The contact form POSTs JSON here (Formspree, Basin, your own API) | Opens the visitor's email client, pre-filled and addressed to `contactEmail` |
| `contactEmail` | Address used by the email fallback | — |


## Notes
- Map land data loads at runtime from `world-atlas` and `topojson-client` on jsDelivr. If it can't load, the map falls back to a plain grid.
- Photos are hotlinked from Unsplash. Replace them with your own licensed photography before launch.
- Contact details (Coimbatore office, phone, email, branches) are real. Statistics, accreditations and the network-map hubs are still placeholder copy.
