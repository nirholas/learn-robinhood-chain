# learn-robinhood-chain: a developer course for building on Robinhood Chain

<!-- three.ws:badges -->
[![GitHub stars](https://img.shields.io/github/stars/nirholas/learn-robinhood-chain?style=flat&logo=github)](https://github.com/nirholas/learn-robinhood-chain/stargazers) [![Last commit](https://img.shields.io/github/last-commit/nirholas/learn-robinhood-chain?style=flat)](https://github.com/nirholas/learn-robinhood-chain/commits) [![PRs welcome](https://img.shields.io/badge/PRs-welcome-brightgreen?style=flat)](https://github.com/nirholas/learn-robinhood-chain/pulls) [![AI agent friendly](https://img.shields.io/badge/AI%20agents-AGENTS.md%20%2B%20llms.txt-6d5dfc?style=flat)](https://github.com/nirholas/learn-robinhood-chain/blob/HEAD/AGENTS.md)
<!-- /three.ws:badges -->


**learn-robinhood-chain is a static tutorial site (npm package name `learn-robinhood-chain`, private, not published) that teaches developers to build on [Robinhood Chain](https://docs.robinhood.com/chain/) (chain ID 4663), from a first RPC read with viem to a deployed autonomous agent.**

Twelve tutorials, zero to shipping an autonomous agent, every one of them performed on real mainnet/testnet data during the build — not described secondhand. Static site, self-contained, no CDN dependencies, deploys to GitHub Pages from `docs/`.

**Live site:** <https://nirholas.github.io/learn-robinhood-chain/>

## How to use this course

Work through the tutorials in order — each one lists the specific prior tutorial it depends on, and later lessons (a portfolio tracker, a paid API, an autonomous agent) assume the SDK fluency the earlier ones build. That said, it's structured so you can jump straight to a section if you already know the basics:

- New to Robinhood Chain entirely? Start at **Tutorial 1** and read straight through.
- Already comfortable connecting to an EVM chain and just want to build? Skim **Tutorial 3** (the Stock Token multiplier trap — the one piece of domain knowledge every other tutorial assumes) and start building at **Tutorial 4**.
- Here for monetization or agents specifically? Tutorials 8–11 stand mostly on their own once you've done 4–6.

Every tutorial ends with a **"What you built"** recap and a **Troubleshooting** section for the errors you're actually likely to hit. Code blocks have copy buttons; nothing in a tutorial was written without being run for real first (see [the honesty standard](#the-honesty-standard-this-repo-holds-itself-to) below).

## Prerequisites

- [Node.js](https://nodejs.org) 22.20+ or 24.5+ (the `engines` range in `package.json`) and a terminal.
- Any code editor.
- Comfort reading TypeScript/JavaScript and basic `bigint` arithmetic (Tutorial 3 explains the one gotcha this course cares about).
- A wallet you control, for the tutorials with a write step (6, 8, 10, 11) — testnet funds are enough; no mainnet capital is required to complete the course.
- No prior Robinhood Chain or Solidity experience assumed. Tutorial 1 builds the mental model from zero.

## Table of contents

| # | Tutorial | Section | Time |
| --- | --- | --- | --- |
| 1 | [What Robinhood Chain actually is](docs/01-what-is-robinhood-chain/) | Foundations | 10 min |
| 2 | [Connect and read the chain in 5 minutes](docs/02-connect-and-read/) | Foundations | 5 min |
| 3 | [Stock Tokens explained for developers](docs/03-stock-tokens-explained/) | Foundations | 12 min |
| 4 | [Your first app: a live price ticker](docs/04-live-price-ticker/) | Building | 15 min |
| 5 | [Portfolio tracker done right](docs/05-portfolio-tracker/) | Building | 15 min |
| 6 | [Swapping on-chain: quotes, slippage, execution](docs/06-swapping-on-chain/) | Building | 20 min |
| 7 | [Streaming the chain: launchpads + firehose](docs/07-streaming-the-chain/) | Building | 18 min |
| 8 | [Sell your API for USDG with x402](docs/08-sell-your-api-for-usdg/) | Monetizing & agents | 25 min |
| 9 | [Give your AI agent chain access with MCP](docs/09-ai-agent-chain-access/) | Monetizing & agents | 22 min |
| 10 | [Build an autonomous trading agent](docs/10-autonomous-trading-agent/) | Monetizing & agents | 30 min |
| 11 | [Launch a coin programmatically](docs/11-launch-a-coin/) | Monetizing & agents | 20 min |
| 12 | [Ship it: deploy and go mainnet](docs/12-ship-it/) | Capstone | 18 min |

Every tutorial is built on the open-source [`hoodchain`](https://github.com/nirholas/robinhood-chain-sdk) TypeScript SDK. Real prices, real transaction hashes, real firehose throughput numbers, and — in Tutorial 8 — a real bug this course found and fixed while writing the payment-verification example, documented rather than smoothed over.

## Local preview

```bash
npm install
npm run dev     # builds content/ -> docs/, then serves it at http://localhost:4173
```

Or separately:

```bash
npm run build    # renders content/*.md -> docs/ (the static site generator, build.mjs)
npm run serve    # serves the already-built docs/ folder
```

`docs/` is committed — it's what GitHub Pages deploys. Always run `npm run build` before committing a content change; nothing rebuilds it for you on push.

## Architecture

- **`build.mjs`** — the static site generator. Renders `content/*.md` (ordered by `content/meta.json`) through [`marked`](https://www.npmjs.com/package/marked) with a custom renderer (heading anchors, copy-button code blocks via [`highlight.js`](https://www.npmjs.com/package/highlight.js), `:::note`/`:::warning`/`:::tip`/`:::danger` callout blocks) into styled HTML pages, plus a build-time search index. `marked` and `highlight.js` are **build-time only** — nothing in `docs/` fetches them or any other CDN resource at runtime.
- **`assets/`** — hand-written CSS and vanilla JS, copied verbatim into `docs/assets/` at build time:
  - `styles.css` — the whole design system (theme-aware CSS custom properties, dark by default, light via `data-theme`).
  - `app.js` — theme toggle, code-block copy buttons, mobile nav, per-tutorial "mark complete" progress (stored in `localStorage`), TOC scrollspy.
  - `search.js` — hand-rolled offline search over the build-time index (`assets/search-index.json`). No lunr, no server.
  - `ticker.js` — the landing page's live chain-stats strip: raw JSON-RPC over `fetch` against the public Robinhood Chain mainnet RPC, decoded by hand (no viem in the browser bundle — this is the zero-dependency reference implementation Tutorial 4 links to).
- **`content/`** — one Markdown file per tutorial plus `meta.json` (title, section, description, prerequisites, "what you'll build," ordering). Add a tutorial by adding both.
- **`serve.mjs`** — a zero-dependency static file server for local preview that mimics GitHub Pages' `/slug/` → `/slug/index.html` routing.

## Adding a tutorial

1. Write `content/NN-your-slug.md`. Use `:::tip`, `:::note`, `:::warning`, `:::danger` for callouts; fenced code blocks get automatic syntax highlighting and a copy button.
2. Add an entry to the `pages` array in `content/meta.json` — `slug` must match the filename (without `.md`), `section` groups it in the sidebar and landing page.
3. `npm run build && npm run serve`, check it at `http://localhost:4173`.
4. **Actually perform what you're documenting.** Every code sample in this repo was run for real against Robinhood Chain (mainnet reads, or testnet where a funded wallet was available) before it was written down. A tutorial that wasn't performed doesn't belong here — see the honesty standard below.

## The honesty standard this repo holds itself to

- Every command shown was actually run; every output block is a real, unedited capture (or is explicitly labeled otherwise).
- Where something couldn't be verified in the build environment — a testnet write blocked on the browser-gated faucet, an unverified factory ABI — the tutorial says so plainly, with the specific reason, rather than presenting untested code as proven.
- If testing surfaces a real bug (Tutorial 8's payment-verification example did), the tutorial documents the bug and the fix, not just the fixed version — that's more useful than a tutorial that never shows what wrong looks like.

## FAQ

### What is learn-robinhood-chain?

A course of twelve tutorials, rendered by a small static site generator (`build.mjs`) from the Markdown in `content/` into `docs/`, which GitHub Pages serves at <https://nirholas.github.io/learn-robinhood-chain/>. It covers Robinhood Chain (mainnet chain ID 4663, testnet 46630): reading the chain, Stock Token pricing, swaps, launchpad and sequencer streaming, x402 payments in USDG, MCP servers, a paper-mode trading agent and deployment.

### Which libraries do the tutorials use?

The [`hoodchain`](https://github.com/nirholas/robinhood-chain-sdk) TypeScript SDK (repo `robinhood-chain-sdk`, npm `hoodchain`) on top of [viem](https://viem.sh). The landing-page ticker (`assets/ticker.js`) is the exception: raw JSON-RPC over `fetch` with no dependencies.

### Do I need a wallet or funds?

Not to read the chain. Tutorials 6, 8, 10 and 11 have a write step and need a wallet you control; testnet funds are enough and no mainnet capital is required to finish the course.

### Which Node.js version do I need?

22.20+ or 24.5+, the `engines` range in `package.json`. Tutorial 7 adds that the sequencer firehose uses the global `WebSocket` on Node 22 and later, and needs the optional `ws` package on older Node.

### How do I run the site locally?

`npm install`, then `npm run dev`. That builds `content/` into `docs/` and serves it at <http://localhost:4173> with `serve.mjs`. `npm run build` only builds, and `npm run serve` only serves.

### Are the code samples actually tested?

The honesty standard above applies: samples were run against Robinhood Chain before they were written down, outputs are real captures, and anything that could not be verified (for example a testnet write blocked on the browser-gated faucet) is labeled with the reason. There is no automated test suite in this repository; the generator is the only code, and `npm run build` is its check.

### How is the site built and deployed?

GitHub Pages serves the committed `docs/` folder from the `main` branch (legacy branch deploy, no GitHub Actions). `docs/` is generated, including `sitemap.xml` and `llms.txt`, so edit `content/`, `content/meta.json`, `assets/` or `build.mjs` and run `npm run build` before committing.

### How do I add or fix a tutorial?

Add `content/NN-your-slug.md`, add its entry to `content/meta.json`, run `npm run build`, and open an issue or pull request. See "Adding a tutorial" above.

## One-time GitHub Pages setup

1. Push this repo to GitHub as `learn-robinhood-chain`.
2. **Settings → Pages → Build and deployment → Source: "Deploy from a branch."**
3. Branch: `main`, folder: `/docs`. Save.
4. Live within a minute or two at `https://<your-username>.github.io/learn-robinhood-chain/`.

No GitHub Actions workflow is used or required — `docs/` is a pre-built, committed artifact.

## Related

- **[hoodchain](https://github.com/nirholas/robinhood-chain-sdk)** — the TypeScript SDK every tutorial here is built on: Stock Tokens, Chainlink quotes, multiplier-correct portfolios, Uniswap v3 swaps, USDG, launchpad watchers, and the sequencer firehose.

## License

All rights reserved. See [LICENSE](LICENSE).

## Star History

[![Star History Chart](https://api.star-history.com/svg?repos=nirholas/learn-robinhood-chain&type=Date)](https://www.star-history.com/#nirholas/learn-robinhood-chain&Date)

<!-- three.ws:growth -->
## Support the project

If learn-robinhood-chain saves you time, **[star it on GitHub](https://github.com/nirholas/learn-robinhood-chain)**. Stars are how other developers and AI agents find the repositories worth trusting, and they cost you one click.

Know someone who would use it? [Post on X](https://twitter.com/intent/tweet?text=learn-robinhood-chain%3A%20The%20definitive%20learning%20site%20for%20Robinhood%20Chain%3A%20from%20your%20first%20RPC%20read%20to%20shipping%20an&url=https%3A%2F%2Fgithub.com%2Fnirholas%2Flearn-robinhood-chain) · [Share on Bluesky](https://bsky.app/intent/compose?text=learn-robinhood-chain%3A%20The%20definitive%20learning%20site%20for%20Robinhood%20Chain%3A%20from%20your%20first%20RPC%20read%20to%20shipping%20an%20https%3A%2F%2Fgithub.com%2Fnirholas%2Flearn-robinhood-chain) · [Share on LinkedIn](https://www.linkedin.com/sharing/share-offsite/?url=https%3A%2F%2Fgithub.com%2Fnirholas%2Flearn-robinhood-chain) · [Submit to Hacker News](https://news.ycombinator.com/submitlink?u=https%3A%2F%2Fgithub.com%2Fnirholas%2Flearn-robinhood-chain&t=learn-robinhood-chain%3A%20The%20definitive%20learning%20site%20for%20Robinhood%20Chain%3A%20from%20your%20first%20RPC%20read%20to%20shipping%20an) · [Share on Reddit](https://www.reddit.com/submit?url=https%3A%2F%2Fgithub.com%2Fnirholas%2Flearn-robinhood-chain&title=learn-robinhood-chain%3A%20The%20definitive%20learning%20site%20for%20Robinhood%20Chain%3A%20from%20your%20first%20RPC%20read%20to%20shipping%20an)

## Built for AI agents too

Coding agents and LLM tooling can read this repo directly: [AGENTS.md](./AGENTS.md), [llms.txt](./llms.txt), [llms-full.txt](./llms-full.txt). Point an agent at `https://github.com/nirholas/learn-robinhood-chain` and it has the context it needs.

## More from the same author

- [All repositories by nirholas](https://github.com/nirholas/nirholas#readme): the full catalog, grouped by topic
- [three.ws](https://three.ws): the platform for 3D AI agents with Solana wallets, a skill marketplace and x402 payments
- Questions or ideas: [open an issue](https://github.com/nirholas/learn-robinhood-chain/issues) or [start a discussion](https://github.com/nirholas/learn-robinhood-chain/discussions)

## Contributors

[![Contributors](https://contrib.rocks/image?repo=nirholas/learn-robinhood-chain)](https://github.com/nirholas/learn-robinhood-chain/graphs/contributors)

<!-- /three.ws:growth -->

<!-- nirholas:watermark -->

---

<p align="center">
  Built by <a href="https://github.com/nirholas"><b>nirholas</b></a> · <a href="https://x.com/nichxbt">@nichxbt</a> · <a href="https://github.com/nirholas">github.com/nirholas</a>
</p>

<!-- /nirholas:watermark -->
