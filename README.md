# FragDupeFinder

Upload a photo of a cologne or perfume, and the AI names the bottle and finds clones and dupes using live web search.

## Run it locally

Needs Node 20.12+ and an Anthropic API key (https://console.anthropic.com).

1. `npm install`
2. Copy `.env.example` to `.env` and paste in your key
3. `npm start`, then open http://localhost:3000

## How it works

- `public/index.html` is the whole front end. It shrinks photos in the browser and posts them to `/api/analyze`.
- `server.js` sends the photos to the Claude API with the web search tool turned on and returns the bottles and dupes as JSON. Your API key never reaches the browser. The "Search by name" tab works the same way through `/api/search`.

## Hosting

Use any host that runs Node (Render, Railway, Fly.io, a VPS). Static hosting won't work because the key has to stay on a server.

- Set `ANTHROPIC_API_KEY` as an environment variable on the host. A `.env` file is optional there. Never commit it.
- Behind a platform proxy, set `TRUST_PROXY=1` so the rate limiter sees real visitor IPs.
- An analysis can take up to a minute. If you use nginx or similar, raise the read timeout (for example `proxy_read_timeout 180s;`).

## Costs and abuse protection

Each analysis is one image-reading model call plus several web searches, and searches are billed separately (see Anthropic's pricing page). The server allows 10 analyses per IP per hour (`RATE_LIMIT_PER_HOUR`). For a public site, also set a monthly spend limit in the Anthropic Console and consider adding sign-in or a CAPTCHA.

## Settings

- `ANTHROPIC_MODEL` defaults to `claude-sonnet-5-5`.
- If the API returns a web search error, check that web search is enabled for your organization in the Anthropic Console.
- Autocomplete suggestions come from the `DB` fragrance list in `public/index.html`. Add your own entries there. Anything not on the list still works, because the AI also corrects spelling.
- The Creator’s Picks page is the `PICKS` array in `public/index.html`. Edit the names, prices and the "checked" date there.
- Dupe ratings are shared between all visitors (one rating per visitor per item) and saved in `ratings.json`, by default inside `data/`. Set `DATA_DIR` to a folder on a persistent disk, or the ratings reset whenever the host restarts. On Render: add a disk (paid plans only) with mount path `/var/data`, then set `DATA_DIR=/var/data`. Back that file up.
- Endpoints: `/api/analyze` (photos), `/api/search` (name), `/api/reverse` and `/api/reverse-photo` (dupe lookup by name or photo), `/api/recommend` (survey), `/api/rate`, `/api/ratings` and `/api/top` (ratings).
