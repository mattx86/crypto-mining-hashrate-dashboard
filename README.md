# Crypto Mining Hashrate Dashboard

A beautiful, single-file HTML dashboard for monitoring Bitcoin mining workers and hashrates across multiple solo mining pools.

![Dashboard Screenshot](screenshot.png)

## Features

- **Multi-Pool Support**: Monitor workers across three solo mining pools:
  - SoloHash.co.uk
  - LuckyMonster.pro
  - btc.SoloPool.org

- **Real-Time Monitoring**:
  - View total hashrate per pool
  - See individual worker hashrates
  - Track online/offline worker status
  - Auto-refresh every 5 minutes (configurable)

- **Visual Alerts**:
  - Offline workers highlighted in red
  - Clear status indicators for each pool

- **Modern UI**:
  - Clean, responsive design
  - Light/dark theme toggle
  - Works on desktop and mobile

- **Zero Dependencies**:
  - Single HTML file
  - No build process required
  - No external libraries

## Usage

1. Open `dashboard.html` in your web browser
2. Select a pool from the dropdown
3. Enter your Bitcoin wallet address
4. Click "Add Address" to start monitoring

Addresses are saved to your browser's local storage and persist across sessions.

## Configuration

Edit the `CONFIG` object in the JavaScript section to customize:

```javascript
const CONFIG = {
    // Pre-configure addresses (optional)
    addresses: [
        { pool: 'solohash', address: 'your-btc-address' },
        { pool: 'luckymonster', address: 'your-btc-address' },
        { pool: 'solopool', address: 'your-btc-address' },
    ],

    // Refresh interval in milliseconds (default: 5 minutes)
    refreshInterval: 300000,

    // CORS proxy URL
    corsProxy: 'https://corsproxy.io/?url='
};
```

## CORS Proxy

The dashboard uses a CORS proxy to fetch data from pool APIs. By default, it uses `corsproxy.io`. You can change this in the configuration if needed.

## Supported Pool APIs

| Pool | API Endpoint |
|------|--------------|
| SoloHash.co.uk | `https://api.solohash.co.uk/api/v1/miners/{address}` |
| LuckyMonster.pro | `https://luckymonster.pro/api/account?currency=btc&address={address}` |
| btc.SoloPool.org | `https://btc.solopool.org/api/accounts/{address}` |

## License

MIT License - see [LICENSE.md](LICENSE.md)
