# Foodie Runner 🍔

A fun, fast-paced endless runner in the style of Subway Surfers, with a
food-themed twist. Dodge obstacles, collect tasty treats, and keep the
hunger meter alive to chase the high score. Built with Angular (signals,
zoneless change detection) and Tailwind CSS.

## Controls

| Action     | Keyboard  | Touch / mobile                  |
| ---------- | --------- | ------------------------------- |
| Move left  | `A` / `←` | Swipe left, or ◀ button         |
| Move right | `D` / `→` | Swipe right, or ▶ button        |
| Jump       | `W` / `↑` / `Space` | Swipe up, or ▲ button |
| Slide      | `S` / `↓` | Swipe down, or ▼ button        |
| Start      | `Enter` / `Space` | Tap **Play Game**       |

Swipe anywhere on the game area; on-screen buttons are always available
while playing and also work with a mouse.

## Run locally

**Prerequisites:** Node.js

```bash
npm install
npm run dev        # ng serve, http://localhost:3000
```

No API key or `.env` file is needed — the game is fully client-side.

## Deploy (Cloudflare Workers, static assets)

`wrangler.jsonc` is a static-only config: it serves the Angular production
build from `./dist` (`dist/index.html` is the entry point) with
single-page-app fallback for unknown paths. There is no Worker script,
database, or secret to configure.

```bash
npm install
npx wrangler login   # once
npm run deploy       # npm run build && wrangler deploy
```

To preview the exact deploy output locally first:

```bash
npm run preview:wrangler   # build + wrangler dev
```

After the first deploy, attach a custom domain (e.g. a
`*.karyonailabs.org` subdomain) in the Cloudflare dashboard under
Workers → `gaming-subway-surfer` → Settings → Domains & Routes.
