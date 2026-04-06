# OORA Fullstack Commerce

OORA is now a single-repo storefront with:

- A rebuilt Vite + React frontend
- Vercel serverless APIs under `api/`
- Supabase-backed customer, address, order, and payment persistence
- Wallet login through signed EVM messages
- Crypto checkout flows for USDT, USDC, and ETH rails that are enabled through environment variables

## What Was Added

- Wallet challenge and signature verification endpoints
- Account persistence for profile and default shipping address
- Server-side cart quoting and order creation
- Payment intent records plus on-chain confirmation checks
- Supabase SQL schema in `supabase/schema.sql`
- Vercel deployment config

## Project Structure

- `src/`: Vite frontend
- `api/`: Vercel serverless backend routes
- `shared/`: shared catalog, payment, and type definitions
- `supabase/`: database schema

## Environment Variables

Copy `.env.example` to `.env.local` and fill in the values you need.

Required:

- `SUPABASE_URL`
- `SUPABASE_SERVICE_ROLE_KEY`
- `SESSION_SECRET`
- `MERCHANT_WALLET_ADDRESS`

Recommended for payment verification:

- `ETHEREUM_RPC_URL`
- `BASE_RPC_URL`
- `POLYGON_RPC_URL`

Enable payment rails by setting token contract addresses:

- `ETHEREUM_USDT_TOKEN_ADDRESS`
- `BASE_USDT_TOKEN_ADDRESS`
- `POLYGON_USDT_TOKEN_ADDRESS`
- `ETHEREUM_USDC_TOKEN_ADDRESS`
- `BASE_USDC_TOKEN_ADDRESS`
- `POLYGON_USDC_TOKEN_ADDRESS`

Optional:

- `ETH_USD_RATE`
- `VITE_API_BASE_URL`

## Supabase Setup

1. Create a Supabase project.
2. Open the SQL editor.
3. Run `supabase/schema.sql`.
4. Copy the project URL and service role key into your environment variables.

## Local Development

1. Install dependencies with `npm install`
2. Create `.env.local`
3. Start the frontend with `npm run dev`

If you want to test serverless routes locally, run the project through Vercel local development once Node and the Vercel CLI are available.

## Deploy To Vercel

1. Import this repository into Vercel.
2. Add the environment variables from `.env.example`.
3. Deploy.

The frontend is built from `dist`, while `api/` is deployed as serverless backend code in the same project.
