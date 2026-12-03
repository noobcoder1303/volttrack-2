# VoltTrack

A responsive EV charging network operations dashboard built with Next.js, React, TypeScript, Tailwind-compatible CSS, and Recharts. The UI includes an interactive demo workflow with stations, vehicles, sessions, simulated billing, tariff management, analytics, and CSV reports.

## Run locally

Requirements: Node.js 20.9+.

```sh
npm install
npm run dev
```

Open http://localhost:3000.

## Deploy to Vercel

1. Push this folder to a GitHub repository.
2. Import the repository in Vercel; framework detection should select Next.js.
3. Deploy with the default build command `npm run build`.

No environment variables are required for the interactive demo. This version keeps its demonstration data in client memory; it does not yet include production authentication or a connected MySQL/Prisma database. Add those services before using this for real operational records.
