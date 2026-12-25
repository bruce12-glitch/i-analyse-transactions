# i-analyse-transactions

Interactive financial report and transaction explorer built with TypeScript, Vite, GSAP, and PixiJS.

## Scripts

```bash
npm install
npm run dev         # run server (tsx server.ts)
npm run vite:dev    # Vite dev server on port 4173
npm run build       # typecheck + production bundle
npm run typecheck   # tsc --noEmit
npm run lint        # eslint .
npm test            # vitest run --no-file-parallelism
npm run fact-lint   # tsx scripts/fact-lint.ts
npm run check       # typecheck + lint + test + fact-lint
```

## Structure

- `contracts/` — shared data, ingest, query, and story schemas
- `data/` — sample JSON/CSV ledgers and mock datasets (`data/mock/`, `data/sample_b2b/`)
- `server.ts` — backend entrypoint
- `index.html`, `index.css`, `vite.config.ts` — frontend shell and build config
- `design/` — motion spec and style tiles
- `ATTRIBUTION.md`, `DECISIONS.md`, `PLAN.md`, `PROGRESS.md` — project notes

## License

All rights reserved — see [LICENSE](LICENSE) for details.
