# AlphaLens

I built AlphaLens with **Synaptic Surge** to bring a stock’s chart, recent news, model forecasts, and portfolio simulations into one research dashboard. — [ershubhamkrsahu](https://github.com/ershubhamkrsahu)

[Open the deployed dashboard](https://alpha-lens-trading-partner-pv55.vercel.app/)

![AlphaLens logo](frontend/public/images/alphalens-flat.png)

## What you can do

- **Research a stock.** Search for a ticker, open its TradingView chart, compare technical indicators, and save it to a personal watchlist.
- **Read the news alongside the chart.** The sentiment service uses DistilRoBERTa to score headlines. The dashboard also surfaces AI summaries and unusual price or volume activity.
- **Explore model forecasts.** The prediction service uses BiLSTM and TCN-GRU models. The shadow portfolio simulates allocations with a PPO agent and compares performance against buying and holding.

## Deployment and workflow status

The dashboard is hosted on Vercel. The Python API includes a Render deployment configuration in [backend/render.yaml](backend/render.yaml). **The workflows deployed in n8n are currently down.** Automations that depend on them are unavailable.

## Run the dashboard locally

Use Node.js 20 or later. From the repository root, install the frontend dependencies.

```bash
cd frontend
npm ci
```

Configure Clerk, MongoDB, and Finnhub in `frontend/.env.local` as described in the [frontend setup guide](frontend/README.md). Run `npm run dev` from the same directory, then open [localhost:3000](http://localhost:3000).

## Run the API locally

From the repository root, use a Python 3.12 virtual environment and launch FastAPI.

```bash
cd backend
python3.12 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
python -m uvicorn main:app --reload
```

Open the [interactive API docs](http://localhost:8000/docs) to explore the endpoints. The service guides cover configuration and model requirements.

| Service | Endpoint | Guide |
| --- | --- | --- |
| News sentiment | `GET /api/sentiment/{ticker}` | [Sentiment](backend/services/sentiment/README.md) |
| Price prediction | `POST /api/predict` | [Price prediction](backend/services/price-prediction/README.md) |
| Portfolio simulation | `POST /api/inference` | [Shadow portfolio](backend/services/shadow_portfolio/README.md) |

## Credits

AlphaLens was built by **ershubhamkrsahu with Synaptic Surge**. The frontend builds on OpenStock by Open Dev Society and its contributors. See the [frontend license](frontend/LICENSE).
