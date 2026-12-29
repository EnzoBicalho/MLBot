# MLBot

# DealScope

**Product Price Monitoring & Deal Intelligence**

DealScope is an experimental project designed to monitor product prices across online marketplaces, track price history, and identify potential shopping opportunities.

The project currently uses Discord as its main interface, allowing users to search for products and eventually receive automated price updates and deal notifications.

## Features

- 🔎 **Product Search:** Search for products across supported marketplaces.
- 📊 **Price History:** Store and track product price changes.
- 📉 **Price Monitoring:** Detect price variations over time.
- 🏷️ **Deal Detection:** Identify potential discounts and unusual price changes.
- 🤖 **Discord Integration:** Interact with the system through Discord slash commands.
- 🗄️ **Local Database:** Store product information and historical prices using SQLite.

## Supported Marketplaces

Planned integrations:

- Mercado Livre
- Amazon
- Shopee
- AliExpress
- KaBuM!
- Magazine Luiza

*Marketplace integrations are under development and subject to API availability, authorization, and platform terms.*

## Tech Stack

| Technology | Purpose |
|---|---|
| Node.js | Backend runtime |
| JavaScript | Application logic |
| Discord.js | Discord integration |
| SQLite | Local database |
| Better-SQLite3 | Database operations |
| Zod | Environment validation |
| Node Cron | Scheduled tasks |

## Project Structure

```text
DealScope/
├── src/
│   ├── bot/
│   │   ├── commands/
│   │   └── events/
│   ├── config/
│   ├── database/
│   ├── scanners/
│   ├── services/
│   ├── jobs/
│   └── utils/
├── data/
├── .env.example
├── .gitignore
└── package.json
```

## Development Status

🚧 **Currently under development.**

The initial architecture, Discord integration, SQLite database, and product/price services have been implemented.

Marketplace integrations, automated monitoring, deal classification, and notification systems are planned.

## Disclaimer

DealScope is an independent experimental project. It is not affiliated with, endorsed by, or officially connected to any marketplace mentioned above.

All integrations must comply with the respective platforms' API policies and terms of service.

## License

This project is currently under development. License information will be added later.
