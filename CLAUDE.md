# Claude Code Instructions

## Dev Environment
- **Dev USB**: `F:\freefixDEV` — all building, fixing, and updating happens here
- **Repo**: https://github.com/diegofivefive/game-arcade
- **Production**: https://thefreefix.com
- **Twitter/X**: https://x.com/TheFreeFix
- Push directly to `main` → GitHub Pages auto-deploys (~40s). Never force push.

## Quick Context
**TheFreeFix.com** — free browser-based games & tools site. Static HTML/CSS/JS on GitHub Pages + Cloudflare DNS. **Read `PROJECT.md` for full project details** (all games/tools, descriptions, site structure, infrastructure).

## Rules
- **No frameworks, no build tools** — pure HTML/CSS/JS only (CDN libs OK for specific tools)
- **Read before editing** — don't break existing pages
- **Dark mode first** — all new UI must work in dark mode (default) and light mode
- **Phone first** — the site is mainly used on phones. Design at 390x664 (an iPhone with Safari's bars showing), then check 375px and desktop. The board and its controls should fit without scrolling, buttons are at least 40px tall, everything works by touch alone, and text says "tap", not "click"
- **Canvas games** draw at `devicePixelRatio` and keep a dark board in both themes
- **2 ad slots per page max** — top `.ad-content` + bottom `.ad-bottom`
- **Shared styles in theme.css**, shared JS utilities in theme.js
- **All game/tool logic stays inline** in each page's HTML file (self-contained)
- **SEO on every page** — title, meta description, canonical, Open Graph, Twitter Card, Schema.org JSON-LD
- **Update sitemap.xml** when adding new pages
- **Update PROJECT.md** when adding games/tools or changing structure

## Adding a New Game (use `_template-game.html`)
1. Copy `_template-game.html` → `gamename.html`
2. Find-replace placeholders: `GAME_TITLE`, `GAME_SLUG`, `GAME_DESC`, `GAME_GENRES`
3. Add game CSS in `<style>`, game HTML between ad slots, game JS in bottom `<script>`
4. Add a tile to `games.html` and `index.html` (update Schema.org ItemList)
5. Create `gamename-info.html` from `_template-info.html` (replace `INFO_TITLE`, `INFO_SLUG`, `INFO_DESC`, `INFO_PARENT_SLUG`, `INFO_PARENT_NAME`)
6. Add both URLs to `sitemap.xml` (game: priority 0.8, info: priority 0.6)
7. Update `PROJECT.md` with game details
8. Do NOT re-read existing game pages for boilerplate — the template has it all

## Adding a New Tool (use `_template-tool.html`)
1. Copy `_template-tool.html` → `toolname.html`
2. Find-replace placeholders: `TOOL_TITLE`, `TOOL_SLUG`, `TOOL_DESC`, `TOOL_SHORT_TITLE`
3. Add tool CSS in `<style>`, tool HTML inside `.tool-content`, tool JS in bottom `<script>`
4. Add a row to `tools.html` and `index.html` (update Schema.org ItemList)
5. Create `toolname-info.html` from `_template-info.html`
6. Add both URLs to `sitemap.xml` (tool: priority 0.8, info: priority 0.6)
7. Update `PROJECT.md` with tool details
8. Do NOT re-read existing tool pages for boilerplate — the template has it all

## Listing HTML
Every game and tool has a symbol in `icons.svg`, named after its slug: games are 120x120 pictures of the real board, tools are 24x24 line icons. Add the symbol first, then the entry on **both** the listing page and `index.html`.
```html
<!-- games.html (leave out t-desc on index.html) -->
<a href="SLUG.html" class="game-tile">
  <svg viewBox="0 0 120 120" aria-hidden="true"><use href="icons.svg#SLUG"/></svg>
  <span class="t-name">NAME</span>
  <span class="t-desc">Short description</span>
</a>
<!-- tools.html, inside the matching group (leave out t-desc on index.html) -->
<a href="SLUG.html" class="tool-row">
  <svg viewBox="0 0 24 24" aria-hidden="true"><use href="icons.svg#SLUG"/></svg>
  <span class="t-name">NAME</span>
  <span class="t-desc">Short description</span>
</a>
```

## Sitemap Entries (add both game/tool + info page)
```xml
<url>
  <loc>https://thefreefix.com/SLUG.html</loc>
  <changefreq>monthly</changefreq>
  <priority>0.8</priority>
</url>
<url>
  <loc>https://thefreefix.com/SLUG-info.html</loc>
  <changefreq>monthly</changefreq>
  <priority>0.6</priority>
</url>
```

## theme.js API
- `GameTheme.init(buttonId='themeBtn')` — wire theme toggle, apply saved theme
- `GameTheme.toggle()` / `GameTheme.current` — switch or read theme
- `new GameTimer(displayId='timer')` — `.start()`, `.stop()`, `.reset()`, `.time`, `.formatted`
- `new GameStatsManager(gameId)` — `.addPlay()`, `.addWin()`, `.resetStreak()`, `.played`, `.won`, `.streak`, `.winRate`, `.getBestTime(level)`, `.setBestTime(level, time)`
- `new GameSettings(gameId, defaults)` — `.get(key)`, `.set(key, val)`, `.toggle(key)`, `.bindChips(onChange)`
- `Confetti.launch(count=80)` — celebration particles
- `Modal.show(id)` / `Modal.hide(id)` / `Modal.bindOverlayClose()` — dialog management

## Look and Feel
- Graphite, pencil yellow, brick red and board blue. No purple, no pink, no green, no gradients, no glows.
- No emoji in the interface. Use `<svg class="ico" aria-hidden="true"><use href="icons.svg#i-NAME"/></svg>`.
- Typeface: Archivo, self-hosted in `fonts/`. Sentence case for labels, never all caps.
- Text on an accent background uses `var(--on-accent)`, never `#fff` (the dark-mode accent is yellow).

## CSS Quick Reference (theme.css, dark mode defaults)
```
--bg: #1c1f22     --card: #282d32        --accent: #f2bd3d (light mode: #1f5480)
--bg2: #23272b    --card-border: #3d444b --on-accent: #1c1f22 (light mode: #fff)
--text: #f0f1f1   --btn-bg: #333a40      --accent2: #f08069 (red)
--text-dim: #a9b0b6  --btn-hover: #414950  --accent3: #8cc0e0 (blue, also "success")
--brand: #f2bd3d (same in both modes)    --radius-sm/md/lg/xl: 6/8/10/14px
```

**Components**: `.site-bar` (`.site-brand` + `.site-nav`), `.game-tiles`/`.game-tile`, `.tool-groups`/`.tool-row`, `.ico`, `.icon-btn`, `.pill-selector`+`.pill-btn`, `.stat-chip`, `.toggle-chip`, `.modal-overlay`+`.modal`, `.game-header`, `.site-footer`, `.ad-slot`

**Breakpoints**: 400px (small phones), 768px (mobile/tablet), 800px+500px (landscape)

## Schema.org Types
- Homepage: `WebSite` with `sameAs` (social links)
- Listing pages: `CollectionPage` + `ItemList`
- Games: `VideoGame` with genre array
- Tools: `WebApplication`
- Info pages: `Article`
- Templates landing pages: `Article`

## AdSense
- Account: `ca-pub-7700405385978151`
- ads.txt in repo root
- 2 placeholder slots per page: `.ad-slot.ad-content` (top) + `.ad-slot.ad-bottom` (bottom)
- Slots are hidden and take no space while `SiteAds.enabled` is false in `theme.js`; setting it to true shows them again
