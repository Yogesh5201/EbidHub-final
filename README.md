# E-BidHub — Live Luxury & Enthusiast Auction Marketplace

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg?style=for-the-badge)](LICENCE)
[![React 18](https://img.shields.io/badge/React-18-61DAFB?style=for-the-badge&logo=react)](https://react.dev/)
[![Firebase](https://img.shields.io/badge/Firebase-Auth%20%26%20Realtime-FFCA28?style=for-the-badge&logo=firebase)](https://firebase.google.com/)

**E-BidHub** (`EbidHub-final`) is a React + Vite + Firebase web marketplace built for real-time bidding across luxury cars, superbikes, and collectibles.

---

## Key Features & Pages

- **Marketplace Categories (`Menu`, `Cars`, `Bikes`)**: Interactive catalog showcasing featured vehicles (`Revuelto`, `I8`, `M4`, Ducatis, superbikes) with dedicated detail specs (`ProductPage`).
- **Bidding Interface (`BiddingPage`)**: Live item bidding views connected to Firebase authentication (`Login`, Firebase `onAuthStateChanged`).
- **Navigation & Info Views**: Responsive `Header`, `About`, `Contact`, and graceful `NotAvailable` fallback routes via `react-router-dom`.

---

## Development

```bash
npm install
npm run dev
```

Build check:
```bash
npm run lint
npm run build
```

---

## License

MIT License — Copyright (c) 2025 Yogesh Kumar. See [LICENCE](LICENCE).
