# Invested

A mobile app for learning about stocks, built with Expo React Native for SummerHacks 2024.

It shows the day's top gainers, top losers and most active stocks, company details like market cap, P/E ratio and sector, interactive charts, and the latest stock news. Scraped articles are cleaned up with the OpenAI API so they read well on a phone.

## Built with

- Expo React Native and NativeWind
- Firebase
- News API, Alpha Vantage, Financial Modeling Prep, Polygon and TradingView for market data
- Diffbot and the OpenAI API for article text

## Run it

```
npm install
npx expo start
```

The app reads its API keys from environment variables. Copy `.env.example` to `.env` and fill in your own keys (OpenAI, Diffbot, News API, Alpha Vantage and Financial Modeling Prep). Expo loads `EXPO_PUBLIC_*` variables from `.env` when you run `npx expo start`. Don't commit `.env`.

[Devpost](https://devpost.com/software/invested-9viy7l) · [Demo video](https://www.youtube.com/watch?v=sS6J7xQ_u04)
