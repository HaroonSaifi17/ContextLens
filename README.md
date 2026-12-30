# ContextLens

![SvelteKit](https://img.shields.io/badge/SvelteKit-23446c?style=flat-square) ![Convex](https://img.shields.io/badge/Convex-08776e?style=flat-square) ![Bun](https://img.shields.io/badge/Bun-75409a?style=flat-square)

Compare model answers with no context, full documents and retrieved passages. Inspect evidence, hallucination rates and paired confidence differences.

## Quick start

```sh
bun install --frozen-lockfile
bunx convex dev
```

Configure `PUBLIC_CONVEX_URL` and `PUBLIC_CONVEX_SITE_URL` in `.env.local`. Set `GROQ_API_KEY` only in the server environment. Start the UI in another terminal with `bun run dev`. Use sample documents without sensitive content.

Run `bun run test:metrics` for the comparison formulas and `bun run check` for type checks.

[Live demo](https://context-limit.vercel.app/) · [License](LICENSE)
