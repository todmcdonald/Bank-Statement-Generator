# CLAUDE.md

## Project Overview

Bank Statement Generator is a client-side React application that generates realistic fictional bank statements for testing, demonstration, and educational purposes. It supports multiple account types (checking, savings, credit card) with detailed transaction histories, check rendering, and PDF export. There is no backend, database, or authentication — all data is generated in-browser and stored in React state.

**Live site:** https://todmcdonald.github.io/Bank-Statement-Generator/

## Repository Structure

```
Bank-Statement-Generator/
└── bank-statement-generator/          # React application root
    ├── public/
    │   ├── index.html                 # HTML template (loads CSS, has test script)
    │   ├── enhanced-styles.css        # Primary layout and form styling
    │   ├── check-styles.css           # Check rendering styles (325 lines)
    │   ├── manifest.json              # PWA manifest
    │   └── favicon.ico, logos, robots.txt
    ├── src/
    │   ├── App.js                     # Main component — ALL application logic (~1600 lines)
    │   ├── App.test.js                # Basic template test
    │   ├── index.js                   # React entry point
    │   ├── setupTests.js              # Jest/testing-library setup
    │   ├── index.css                  # Global styles
    │   ├── App.css                    # App-level styles
    │   └── reportWebVitals.js         # Performance metrics
    ├── package.json                   # Dependencies and scripts
    └── .gitignore
```

## Quick Start

All commands must be run from the `bank-statement-generator/` subdirectory:

```bash
cd bank-statement-generator
npm install        # Install dependencies
npm start          # Dev server on http://localhost:3000
npm test           # Run tests (Jest, watch mode)
npm run build      # Production build
npm run deploy     # Build + deploy to GitHub Pages
```

## Tech Stack

- **React 19.1** — Functional components with hooks (useState, useEffect, useRef)
- **Create React App (react-scripts 5.0.1)** — Build tooling, dev server, test runner
- **jsPDF 3.0.1 + html2canvas 1.4.1** — Client-side PDF export
- **Jest + React Testing Library** — Test framework (minimal coverage currently)
- **ESLint** — Configured via `react-app` and `react-app/jest` presets
- **CSS** — Custom stylesheets in `public/` (not CSS modules or CSS-in-JS)
- **gh-pages** — Deployment to GitHub Pages

## Architecture

### Single-component design

The entire application lives in `src/App.js` as one monolithic functional component. There are no sub-components, custom hooks, or utility modules. All state management, data generation, rendering, and export logic is in this single file.

### Data flow

```
User configuration (form inputs)
  → generateAllStatements()
    → Step 1: Create base statements with account-specific transactions
    → Step 2: Add inter-account transfers and credit card payments
    → Step 3: Sort transactions by date, calculate running balances
  → React state (statements array)
    → UI rendering / PDF export
```

### State shape

The primary state object is `config`:
```javascript
{
  statementYear,       // number
  statementMonth,      // number (0-11)
  statementCount,      // 3 | 6 | 12 | 24
  accountCounts: { checking, savings, credit },
  transferFrequency,   // "none" | "low" | "medium" | "high"
  accounts: [          // array of account config objects
    {
      accountId,       // "{type}-{index}" e.g. "checking-0"
      accountType,     // "checking" | "savings" | "credit"
      accountName, accountNumber, accountHolder,
      bankName, routingNumber,
      initialBalance, monthlyTransactions, creditLimit
    }
  ]
}
```

Generated `statements` is an array of account objects, each containing monthly statement data with transactions, checks, and balances.

### Key functions in App.js

| Function | Purpose |
|----------|---------|
| `generateAllStatements()` | Master generation (~450 lines). Creates all accounts, transactions, transfers |
| `generateRandomMerchant()` | Realistic merchant names with geographic awareness (WA cities vs travel) |
| `generateTravelCluster()` | Multi-day travel transaction sequences |
| `generateRandomPayee()` | Business names for checks |
| `formatAmountInWords()` | Number-to-words conversion for check amounts |
| `formatCurrency()` | USD currency formatting |
| `generatePDF()` | html2canvas + jsPDF multi-page export |

### Account types and transaction patterns

- **Checking:** Direct deposits ($1500/mo), POS purchases ($5-$121), checks ($50-$251), ATM withdrawals, transfers
- **Savings:** Interest (0.25%/mo on balance), deposits/withdrawals (70/30 split), transfers from checking
- **Credit Card:** Purchases ($20-$151, ~25/mo), payments from checking, available credit tracking

### Transfer frequency logic

- None: 0 transfers/month
- Low: 1 transfer/month
- Medium: 1-2 transfers/month
- High: 2-3 transfers/month
- Transfer amounts: $50-$251

## Conventions

### Naming

- **Account IDs:** `{type}-{index}` (e.g., `checking-0`, `savings-1`, `credit-0`)
- **Transaction IDs:** Transfers use `T-{YYYYMM}{day}-{i}`, payments use `P-{YYYYMM}{day}`
- **Check numbers:** `1000 + (month * 10) + index`
- **Date display format:** `M/D/YYYY`

### CSS

- Styles are in `public/enhanced-styles.css` and `public/check-styles.css` (not in `src/`)
- Color scheme: blue (`#2563eb`) primary, red (`#dc2626`) debits, green (`#16a34a`) credits
- Grid-based responsive layout with 640px mobile breakpoint
- Check rendering uses absolute positioning within a 2.33:1 aspect ratio container

### Commit messages

- Imperative mood, single-line, descriptive (e.g., "Fix index.html for GitHub Pages")

## Development Guidelines

### When modifying transaction generation

- Transaction counts have ±25% random variance applied via `getTransactionCount()`
- Running balances are recalculated after sorting all transactions by date — changes to transaction generation must preserve this sort-then-balance flow
- Inter-account transfers appear in both the source and destination account statements with matching `transferId` values

### When modifying the UI

- The statement display uses `statementRef` (a React ref) for PDF capture — UI changes in the statement area affect PDF output
- Account switching uses `activeAccount` state; month navigation uses `activeMonth` state
- The configuration form and statement viewer are conditionally rendered based on whether `statements` has been generated

### When adding new account types or features

- Account limits are enforced in `handleAccountCountChange()` — checking: 0-3, savings: 0-2, credit: 0-2
- New account types need entries in `createAccount()` defaults, the generation logic in `generateAllStatements()`, and the UI rendering section
- The monolithic App.js structure means all additions go into the same file

### Testing

- Test coverage is minimal (only a template render test exists)
- Run tests with `npm test` from `bank-statement-generator/`
- Tests use `@testing-library/react` and `@testing-library/jest-dom`

### PDF export

- `generatePDF()` iterates through each account and month, using html2canvas to capture the rendered statement DOM, then adds pages to a jsPDF document
- Export is async and sets `isExporting` state to show a loading indicator
- Changes to statement layout affect PDF quality and page breaks

## Deployment

Deployed to GitHub Pages via `npm run deploy` which runs `npm run build` first, then publishes the `build/` directory using `gh-pages`. The homepage URL is configured in `package.json`.

## Limitations and Known State

- No TypeScript — pure JavaScript
- No state persistence (localStorage, URL params, etc.)
- No backend or API
- Minimal test coverage
- Single monolithic component (~1600 lines) — no component decomposition
- No dark mode
- No internationalization
