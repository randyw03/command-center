# Command Center 🎛️

A personal dashboard built with Electron. Light, clean, green.

![Command Center](https://img.shields.io/badge/Built%20by-Echo%20%F0%9F%A6%BE-brand)

## Features

- **Clock & Date** — Always visible, EST timezone
- **Weather** — Live conditions for Waynesville, NC
- **Stock Watchlist** — Track your favorite tickers
- **Quick Notes** — Jot down thoughts instantly
- **Tasks** — Manage your to-dos with completion tracking

## Quick Start

```bash
# Install dependencies
npm install

# Run in development mode
npm start

# Build Windows executable
npm run build
```

## Building for Windows

The build command creates a standalone `.exe` installer in the `dist/` folder.

```bash
npm run build
```

Output: `dist/Command Center Setup 1.0.0.exe`

## Tech Stack

- **Electron** — Desktop app framework
- **Tailwind CSS** — Styling (via CDN for simplicity)
- **LocalStorage** — Data persistence
- **Open-Meteo API** — Weather data (free, no key needed)

## Customization

### Change Location
Edit the weather fetch in `index.html`:
```javascript
latitude=35.4887&longitude=-82.9943
```

### Add Stocks
Edit the `defaultStocks` array in `index.html`:
```javascript
const defaultStocks = [
  { symbol: 'SPY', name: 'S&P 500', price: 520.45, change: 1.23 },
  // Add more here
];
```

## File Structure

```
command-center/
├── main.js          # Electron main process
├── index.html       # App UI (all-in-one for simplicity)
├── package.json     # Dependencies and build config
├── assets/          # Icons (optional)
└── dist/            # Built executables (after build)
```

## Notes

- Data persists locally in your browser's localStorage
- Weather updates every 10 minutes
- No API keys required for basic functionality

---

Built with 🦾 by Echo for Randy's Command Center
