# Black-Scholes Options Calculator

An interactive web app for pricing European call and put options using the [Black-Scholes model](https://en.wikipedia.org/wiki/Black%E2%80%93Scholes_model). Adjust inputs in real time and see the theoretical option price along with the Greeks (delta, gamma, theta, and vega).

Built with [Next.js](https://nextjs.org/), TypeScript, and Tailwind CSS.

## What is Black-Scholes?

The Black-Scholes model, published in 1973 by Fischer Black, Myron Scholes, and Robert Merton, provides a closed-form formula for the fair value of a European option under a set of simplifying assumptions:

- The underlying stock price follows geometric Brownian motion with constant volatility
- The risk-free interest rate is constant
- There are no dividends or transaction costs
- The option can only be exercised at expiration (European style)

While real markets often violate these assumptions, Black-Scholes remains a foundational tool in quantitative finance for understanding option pricing and risk sensitivities.

## Getting started

### Prerequisites

- [Node.js](https://nodejs.org/) 18.18 or later
- npm (included with Node.js)

### Run locally

```bash
git clone <your-repo-url>
cd options-calculator
npm install
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) in your browser.

### Other commands

```bash
npm run build   # Production build
npm run start   # Serve production build
npm run lint    # Run ESLint
```

## Educational use only

This calculator is intended for **educational purposes only**. It does not constitute financial advice. Actual options pricing depends on dividends, early exercise (American options), bid-ask spreads, liquidity, and other factors not captured here.

## License

MIT
