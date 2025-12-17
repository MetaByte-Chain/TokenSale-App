# 🚀 EffortlessOrder Sale App

A modern dApp for managing and participating in token presales. This project combines a React-based frontend with smart contracts developed using Truffle. Integrated with WalletConnect, MetaMask, Firebase, and Moralis for a seamless Web3 experience.

## 🛠️ Tech Stack

**Frontend:**

- React 17 + Vite
- Material UI (MUI) + Ant Design + MDBReact
- Ethers.js, Web3.js
- WalletConnect + Web3-React
- Moralis SDK
- Firebase (Auth, Firestore)
- Moment.js, Axios, React Countdown

**Smart Contracts:**

- Solidity via Truffle framework
- Local development with Ganache or Geth

**Development Tools:**

- Vite for fast bundling
- ESBuild Node polyfills
- Jest + Chai for testing
- Deployed on [Vercel](https://vercel.com)

---

## 📦 Installation

```bash
git clone https://github.com/MetaByte-Labs/TokenSaleApp.git
cd TokenSaleApp
yarn install
```

## 🚧 Development

To start the development server:

```bash
yarn dev
```

This runs the Vite dev server. Open your browser at http://localhost:3000.

## 🔗 Smart Contracts

All contracts live in the /contracts directory and are managed with Truffle:

### Compile Contracts

```bash
cd Truffle
truffle compile
```

### Deploy to Local/Testnet

```bash
truffle migrate --network development
```

(Configure networks in Truffle/truffle-config.js)

## 📁 Root Directory Structure

├── Truffle/ # Truffle config & local blockchain setup

├── contracts/ # Solidity smart contracts

├── public/ # Static assets and index.html

├── src/ # React app source code

├── .env.default # Example env file

├── .gitignore

├── .prettierignore

├── .prettierrc

├── CONTRIBUTING.md

├── README.md

├── index.html # HTML entry point

├── jsconfig.json

├── npm install.cmd

├── package.json

├── vite.config.js # Vite build config

## 🔐 Features

- WalletConnect & Injected Wallets (MetaMask)

- Token purchase with countdown

- Firebase Authentication (email/password)

- Moralis integration for user/session management

- Styled with MUI, AntD, and MDBReact

## 🚀 Build

```bash
yarn build
```

Builds the app for production using Vite.

## 📤 Deployment (Vercel)

This app is fully optimized for deployment on Vercel.

### Automatic Deployment (Recommended)

1. Push your project to GitHub.

2. Go to https://vercel.com and import the repo.

3. Set the environment variables in Vercel dashboard.

4. Vercel auto-deploys on each push.

### Manual Deployment

```bash
yarn build
```

Then drag the generated dist/ folder to Vercel’s deploy interface or use the [Vercel CLI](https://vercel.com/docs/cli).
