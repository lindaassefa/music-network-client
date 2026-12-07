# music-network client

Next.js client for music-network, a network for artists, producers, and music industry professionals.

The API is the separate server repository. This app talks to it with `NEXT_PUBLIC_HTTP_SERVER`.

```bash
cp .env.example .env.local
npm install
npm run dev
```

Local API address: `http://localhost:4000`. Open http://localhost:3000.

For a production build, set `NEXT_PUBLIC_HTTP_SERVER` to the Render origin with no trailing slash. The build does not fall back to localhost.

Vercel project root is this repository.
