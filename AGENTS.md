# AGENTS.md

Operating notes for AI coding agents (Claude Code, Codex, Cursor, Copilot and others) working in this repository. Everything here is derived from the files actually in the tree, so trust it over guesses, and update it when the facts change.

## What this repository is

learn-robinhood-chain is a static tutorial site, a twelve-part course on building on Robinhood Chain (mainnet chain ID 4663, testnet 46630). It is not a code package: the only program is the site generator `build.mjs`. The tutorials use the `hoodchain` TypeScript SDK (repo `robinhood-chain-sdk`, npm `hoodchain`) and viem.

- Live site: https://nirholas.github.io/learn-robinhood-chain/
- Source: https://github.com/nirholas/learn-robinhood-chain
- License: proprietary, all rights reserved (see `LICENSE`); `package.json` is `private`
- Node: `^22.20.0 || >=24.5.0` (the `engines` field)

## Repository layout

- `content/NN-slug.md`: one Markdown file per tutorial (12 of them).
- `content/meta.json`: the ordered `pages` array. Each entry has `slug` (the filename without `.md`), `file`, `title`, `navTitle`, `section`, `description` (used as the page meta description), `time`, `whatYouBuild` and `prerequisites`.
- `build.mjs`: the generator. Renders the Markdown with `marked` and `highlight.js` (both devDependencies, build time only) and writes everything under `docs/`: tutorial pages, the landing page with its FAQ, page `<head>` tags (canonical, Open Graph, Twitter, JSON-LD), `sitemap.xml`, `llms.txt`, `assets/search-index.json`, `assets/pages.json` and `.nojekyll`.
- `assets/`: hand-written `styles.css`, `app.js`, `search.js`, `ticker.js`. Copied verbatim into `docs/assets/`.
- `serve.mjs`: zero-dependency static server for `docs/`, port 4173 (override with `PORT`).
- `docs/`: generated output, committed, deployed by GitHub Pages from `main:/docs`.
- `llms.txt`, `llms-full.txt`: repository-level files for LLMs. `llms-full.txt` is the README body without the badges block and the Star History section.

## Setup and commands

```bash
npm install
```

| Task | Command |
|---|---|
| Build `content/` into `docs/` | `npm run build` |
| Build, then serve at http://localhost:4173 | `npm run dev` |
| Serve the existing `docs/` | `npm run serve` |
| Delete `docs/` | `npm run clean` |

There is no test or lint script. `npm run build` is the check: it must finish with `Built 12 tutorials + landing`.

## Rules for this repo

- `docs/` is generated. Never hand-edit it. `npm run build` deletes the whole folder and rebuilds it, so anything that should live in `docs/` (including `sitemap.xml` and `llms.txt`) has to be produced by `build.mjs`.
- Run `npm run build` and commit the changed `docs/` files together with the change to `content/`, `assets/` or `build.mjs`. Nothing rebuilds on push and no GitHub Actions workflow is used.
- A new tutorial needs both a Markdown file and an entry in `content/meta.json`; the sitemap, search index, navigation and `llms.txt` pick it up from there. Update the README table of contents and the tutorial count in the README and in the `LANDING_*` and `FAQ` constants in `build.mjs`.
- Tutorials are documented as performed. Do not add a code sample or an output block that was not run against Robinhood Chain (public RPC `https://rpc.mainnet.chain.robinhood.com`). Say plainly when something could not be verified.
- The public RPC caps `eth_getLogs` by block span and by log count; samples that scan history must walk windows.
- Stock Token wording in the tutorials is deliberate. Do not add to it or remove from it.
- Keep the generated README blocks between `<!-- three.ws:badges -->`, `<!-- three.ws:growth -->` and `<!-- nirholas:watermark -->` and their closing markers unchanged.
- No runtime dependencies and no CDN resources in `docs/`.

## Conventions

- `.env` files are gitignored; never commit credentials.
- Commit messages follow `type(scope): summary`, matching the existing history, with a subject that describes the change.
- Keep `README.md` accurate: if a change alters commands or structure, update the docs in the same commit.
- Do not leave TODO comments, stub code, placeholder data or commented-out code behind.

## Where to raise things

- Bugs and feature requests: https://github.com/nirholas/learn-robinhood-chain/issues
- Questions and ideas: https://github.com/nirholas/learn-robinhood-chain/discussions
- Security issues: report privately at https://github.com/nirholas/learn-robinhood-chain/security/advisories/new, never in a public issue.
