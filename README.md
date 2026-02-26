## 🚀 Crypto Tracker

A modern React-based cryptocurrency dashboard that lets you browse top coins, view prices and market stats, and drill into a detailed page with a 7‑day price chart. Data is fetched live from the CoinGecko API.

## Features

- **Live market data**: Fetches the top 100 cryptocurrencies by market cap from CoinGecko.
- **Search**: Filter coins by name or symbol in real time.
- **Sorting**:
  - Rank
  - Name
  - Price (low → high / high → low)
  - 24h % change
  - Market cap
- **Grid / List views**: Toggle between a card grid and a compact list layout.
- **Coin detail page**:
  - Large logo, name, symbol, and rank
  - Current price (INR)
  - 24h high / low
  - 24h price change badge (green/red)
  - 7‑day price chart powered by Recharts
  - Market cap, 24h volume, circulating and total supply
- **Responsive glassmorphism UI**: Dark, glassy theme that works on desktop and mobile.

## Tech Stack

- **Frontend**: React (Vite)
- **Routing**: `react-router`
- **Charts**: `recharts`
- **Styling**: Custom CSS (`src/index.css`)
- **Data provider**: [CoinGecko API](https://www.coingecko.com/en/api)

## Getting Started

- **Prerequisites**:
  - Node.js (LTS recommended)
  - npm or yarn

### Installation

```bash
git clone <your-repo-url>
cd crypto-project

npm install
# or
yarn install
```

### Running the app

```bash
npm run dev
# or
yarn dev
```

Then open the URL shown in the terminal (usually `http://localhost:5173`).

## Project Structure

```text
src/
  api/
    coinGecko.js        # Functions to fetch list, coin detail, and 7-day chart data
  components/
    CryptoCard.jsx      # Card for a single coin in the list view
  pages/
    Home.jsx            # Main dashboard: search, sort, list/grid toggle
    CoinDetail.jsx      # Detailed view with price chart and extra stats
  utils/
    Formatter.js        # Helpers for formatting prices & market caps
  App.jsx               # App routes
  main.jsx              # React entry point
  index.css             # Global styles and layout
```

## API Usage & Rate Limiting

This project uses the public CoinGecko API:

- `/coins/markets` for the main list
- `/coins/{id}` for coin details
- `/coins/{id}/market_chart` for the 7‑day chart

**Important**: CoinGecko applies rate limits. This app:

- Fetches the list once on load.
- Fetches coin detail and chart data when you navigate to a coin page.

There is **no automatic 30s refresh** to avoid hitting rate limits quickly. If you need fresh data, simply **reload the page** or **navigate away and back** to the coin.

## Customization

- **Currency**: Prices are currently formatted in INR in some places (`Formatter.js` and `CoinDetail.jsx`). You can switch to another currency by:
  - Updating the `vs_currency` query param in `coinGecko.js`
  - Updating the `Intl.NumberFormat` currency code in `Formatter.js`
- **Theme**: All layout and theming live in `index.css`. You can tweak colors, spacing, and breakpoints there.

## License

This project is for learning / personal use. If you plan to deploy or extend it, please review CoinGecko’s API terms of service.
