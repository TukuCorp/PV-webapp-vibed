# PV-webapp-vibed

Single-page rooftop solar calculator for Vietnam. Pick a site on the map, set system and tariff assumptions, and read NPV, payback, ROI and the cumulative cash-flow curve. All calculations run in the browser; there is no backend or saved state.

```mermaid
flowchart LR
    Map["Map click<br/>latitude and longitude"] --> Yield["Yield heuristic<br/>south 1500, central 1350, north 1150 kWh/kWp"]
    Yield --> Model["Yearly cash-flow model"]
    Inputs["Capacity, capex, tariff,<br/>discount rate, lifespan,<br/>degradation, O and M"] --> Model
    Model --> NPV["NPV"]
    Model --> Pay["Payback year"]
    Model --> ROI["ROI"]
    Model --> Chart["Cumulative cash-flow chart"]
```

## Model

For each year, generation is `capacity x yield x (1 - degradation)^(year-1)`. Revenue is generation times the electricity price, less annual O and M set as a percentage of capex. NPV discounts net cash flow at the chosen rate; payback is interpolated within the year the cumulative flow crosses zero.

| Input | Default |
|---|---|
| Location | Ho Chi Minh City (10.7626, 106.6602) |
| Capacity | 5 kWp |
| Installation cost | 12,000,000 VND/kWp |
| Electricity price | 2,000 VND/kWh |
| Discount rate | 8% |
| Lifespan | 20 years |
| Degradation | 0.5% per year |
| O and M | 1% of capex per year |

The yield estimate is a latitude band, not a bankable resource study. Override it with a measured specific yield when one is available.

## Run

```bash
npm install
npm run dev      # http://localhost:3000
npm run build
npm run lint     # tsc --noEmit
```

`vite.config.ts` maps `GEMINI_API_KEY` into the bundle for the AI Studio scaffold. The calculator itself makes no API calls, so the key is optional.

## Layout

| Path | Contents |
|---|---|
| `src/App.tsx` | Inputs, cash-flow model, summary tiles and chart |
| `src/components/MapSelector.tsx` | Leaflet map and position picker |
| `vite.config.ts` | React, Tailwind, path alias, optional env |
| `metadata.json` | App name and description |

## Notes

- Currency is formatted with `Intl.NumberFormat('vi-VN')`.
- The model is pre-tax and does not include debt, insurance, inverter replacement or curtailment.
- The project began as a Google AI Studio app; the title and metadata were later changed to the solar calculator.
