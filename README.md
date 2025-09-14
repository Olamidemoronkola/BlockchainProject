# Serragates Impact Token Sale

A modern Web3 frontend for the Impact Token Sale, built with Next.js, wagmi, and RainbowKit. This application allows users to connect their wallets and participate in the token sale supporting UN Sustainable Development Goals.

## Features

- 🔗 **Multi-wallet Support**: MetaMask, WalletConnect, Coinbase Wallet, and more
- 🌐 **Chain Detection**: Automatic detection and switching to Sepolia testnet
- 💰 **Token Purchase**: Buy Impact Tokens with ETH through the IDO contract
- 📊 **Real-time Stats**: Live IDO statistics and progress tracking
- 🎨 **Modern UI**: Beautiful, responsive interface with dark/light mode
- ⚡ **Production Ready**: Error handling, loading states, and transaction confirmations

## Tech Stack

- **Framework**: Next.js 14 with App Router

# Serragates Impact Token Sale

A Next.js dApp for the Serragates Impact Token Sale, enabling users to purchase tokens supporting verified SDG (Sustainable Development Goals) projects worldwide. The platform integrates MetaMask for wallet connection and operates on the Ethereum Sepolia testnet.

## Features
- Token sale interface with real-time stats
- MetaMask wallet connection and user authentication
- Purchase tokens with ETH
- View user token balance and transaction history
- Responsive UI with modern design
- Error handling and network validation

## Technologies Used
- Next.js (React framework)
- TypeScript
- Wagmi (Web3 hooks)
- viem (Ethereum utilities)
- Tailwind CSS (UI styling)
- MetaMask (wallet integration)

## Project Structure
```
serragates-impact-token-sale/
├── app/                # Main app pages and layout
├── components/         # Reusable React components
│   └── ui/             # UI primitives (buttons, cards, etc.)
├── hooks/              # Custom React hooks (contracts, transactions)
├── lib/                # Contract ABIs, addresses, and web3 utilities
├── public/             # Static assets (images, logos)
├── styles/             # Global CSS
├── .env.local          # Environment variables (token address, chain ID)
├── next.config.mjs     # Next.js configuration
├── package.json        # Project dependencies
└── README.md           # Project documentation
```

## Getting Started

### Prerequisites
- Node.js (v18+ recommended)
- pnpm (or npm/yarn)
- MetaMask browser extension

### Installation
1. **Clone the repository:**
	```sh
	git clone <repo-url>
	cd serragates-impact-token-sale
	```
2. **Install dependencies:**
	```sh
	pnpm install
	# or
	npm install
	```
3. **Configure environment variables:**
	Create a `.env.local` file in the root directory:
	```env
	NEXT_PUBLIC_TOKEN_ADDRESS=0xYourTokenAddress
	NEXT_PUBLIC_IDO_ADDRESS=0xYourIDOAddress
	NEXT_PUBLIC_CHAIN_ID=11155111
	```
	- Replace with your deployed contract addresses and chain ID (Sepolia: 11155111).

4. **Run the development server:**
	```sh
	pnpm dev
	# or
	npm run dev
	```
	The app will be available at `http://localhost:3000`.

## Usage
- Connect your MetaMask wallet.
- Ensure you are on the Sepolia testnet.
- Enter the amount of ETH to purchase tokens.
- View your token balance and transaction status.

## Environment Variables
- `NEXT_PUBLIC_TOKEN_ADDRESS`: ERC-20 token contract address
- `NEXT_PUBLIC_IDO_ADDRESS`: IDO contract address
- `NEXT_PUBLIC_CHAIN_ID`: Ethereum chain ID (Sepolia: 11155111)

## Deployment
- Deploy to Vercel, Netlify, or any platform supporting Next.js.
- Ensure environment variables are set in your deployment dashboard.

## Troubleshooting
- **MetaMask not connected:** Ensure MetaMask is installed and connected to Sepolia.
- **Wrong network:** Switch MetaMask to Sepolia testnet.
- **Contract errors:** Verify contract addresses and deployment status.
- **Environment variables not loaded:** Restart the dev server after editing `.env.local`.

## License
MIT

## Contact
For support or inquiries, contact Serragates Ventures.
### Adding New Contract Functions

1. Add the function to the appropriate ABI in `lib/contracts.ts`
2. Create a custom hook in `hooks/use-contracts.ts`
3. Use the hook in your components

### Customizing UI

The project uses Radix UI components with Tailwind CSS. You can customize:
- Colors in `tailwind.config.js`
- Component styles in individual component files
- Global styles in `app/globals.css`

## Deployment

### Vercel (Recommended)

1. Push your code to GitHub
2. Connect your repository to Vercel
3. Add environment variables in Vercel dashboard
4. Deploy

### Other Platforms

The app is a standard Next.js application and can be deployed to any platform that supports Next.js.

## Security Considerations

- Contract addresses are public and safe to expose
- Never commit private keys or sensitive data
- Use environment variables for configuration
- Validate all user inputs
- Implement proper error handling

## Support

For issues or questions:
1. Check the console for error messages
2. Ensure you're on the correct network (Sepolia)
3. Verify contract addresses are correct
4. Check wallet connection status

## License

This project is licensed under the MIT License.
