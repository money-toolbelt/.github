# Money Toolbelt

Command-line tools that read your own bank, brokerage, loan and mortgage accounts, and a tax workspace that computes an estimate from your own data.

Almost every tool only reads. The two that can spend money say so in bold.

## Brokerages and investing

| Tool | Service | What it does |
|---|---|---|
| [`alp`](https://github.com/money-toolbelt/alpaca-cli) | Alpaca | Reads fills, dividends, positions and the account summary, over the official Trading API. |
| [`cbase`](https://github.com/money-toolbelt/coinbase-cli) | Coinbase | Reads balances and the full transaction ledger, for cost basis and Form 8949. |
| [`m1f`](https://github.com/money-toolbelt/m1-cli) | M1 | Reads accounts, holdings, activity, tax documents and per-lot cost basis. |
| [`rhd`](https://github.com/money-toolbelt/robinhood-cli) | Robinhood | Reads realized gains, the consolidated 1099 and every account under a login. |
| [`rhap`](https://github.com/money-toolbelt/robinhood-agent-trading-cli) | Robinhood's official Agentic Trading server | Reads your linked accounts. **Places and cancels real orders** in the Agentic account; an order asks for a typed confirmation unless you pass `--force`. |
| [`schw`](https://github.com/money-toolbelt/schwab-cli) | Charles Schwab | Reads accounts, positions and transaction history, through Schwab's Trader API. |
| [`wfr`](https://github.com/money-toolbelt/wealthfront-cli) | Wealthfront | Reads accounts, holdings and activity. |

## Real-estate shares

| Tool | Service | What it does |
|---|---|---|
| [`lofty`](https://github.com/money-toolbelt/lofty-cli) | Lofty | Reads market data, order books and reward programs. **Places and cancels real orders, and swaps,** with an API key that has trading enabled; each asks first unless you pass `--force`. |
| [`lofty-pm`](https://github.com/money-toolbelt/lofty-pm-cli) | Lofty | Finds property votes and updates in your email and keeps a ledger of your decisions. It never casts a vote: you do. |

## Banks and loans

| Tool | Service | What it does |
|---|---|---|
| [`chse`](https://github.com/money-toolbelt/chase-cli) | Chase | Turns the CSV files you export from Chase into clean transaction data. Works offline, with no bank sign-in. |
| [`nlnt`](https://github.com/money-toolbelt/nelnet-cli) | Nelnet | Reads federal student-loan balances, accrued interest, payment history and the 1098-E. |
| [`pmac`](https://github.com/money-toolbelt/pennymac-cli) | Pennymac | Reads the mortgage balance, escrow, statements, transactions and documents. |
| [`sfi`](https://github.com/money-toolbelt/sofi-cli) | SoFi | Reads Checking & Savings balances, interest, transactions and statements, and SoFi Invest positions and trades. |

## Tax workspace

These three are being built and are not ready to use for a return.

| Repository | What it is |
|---|---|
| [tax-engine](https://github.com/money-toolbelt/tax-engine) | A personal tax estimate engine in Rust that also runs in the browser. Every tax-law value cites its source. |
| [tax-portal](https://github.com/money-toolbelt/tax-portal) | A website that computes the estimate in the page from data in your own Google Drive. There is no server. |
| [tax-collector](https://github.com/money-toolbelt/tax-collector) | The Mac side: it runs provider tools and uploads their results to your Drive. |

## Getting started

Each repository's README has its install steps, its sign-in and every command. Most of the tools are written in Rust and install from source, for example:

```sh
cargo install --git https://github.com/money-toolbelt/m1-cli --locked
m1f --help
```

- **Sign-in:** you sign in as yourself, to your own account. Passwords, keys and the tool's own copy of a session are kept in your operating system's keychain, or in a file encrypted under a key held there.
- **Browser sign-ins:** a tool that signs in through a Chrome window may also keep that Chrome profile on disk, with its cookies, history and cache. Its README says where, and how to avoid keeping one.
- **Several logins:** a tool that keeps more than one login takes `--profile <name>` to say which.
- **Scripts and agents:** `--json` prints machine-readable output; each README says which commands support it.

## Unofficial

Everything here is unofficial: none of it is affiliated with or endorsed by a company or agency it names. Many of these services publish no API for their customers, so a change on their side can break a tool without notice. Use a tool only with your own account, and check that the service's terms allow it.

## License

Each repository is licensed under the GNU Affero General Public License, version 3 only (AGPL-3.0-only), except wealthfront-cli (MIT) and sofi-cli (MIT or Apache-2.0, at your option). See each repository's license.
