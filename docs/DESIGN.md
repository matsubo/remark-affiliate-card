# remark-affiliate-card — Design

A remark plugin that renders Amazon / Rakuten / Yahoo! affiliate product
cards, shared by `zc33s`, `triathlon`, `blog`, `impreza-gdb` and `je1wfv`.

## Why

The card is currently copy-pasted across four repositories and has drifted:

| Repo | Card renderer | Shop buttons | Data client |
| --- | --- | --- | --- |
| `zc33s` | `rehype-component-amazon.mjs`, 240 lines | Amazon + Rakuten + Yahoo! | `amazon-creators`, 7 files (2026-07-29) |
| `triathlon` | `rehype-component-amazon.mjs`, 155 lines | Amazon only | `amazon-creators`, 7 files (2026-07-17) |
| `blog` | `rehype-component-amazon.mjs`, 277 lines | — | `amazon-creators`, 8 files (2026-08-24, newest) |
| `impreza-gdb` | `amazon-card.ts` + `remark-amazon.ts` | Amazon + Rakuten + Yahoo! | `amazon-creators`, 4 files (TypeScript) |

Four copies of the renderer and four of the API client. A fix to one never
reaches the others, and only two sites ever gained Rakuten/Yahoo! buttons.

Total cards in use: 1,451 (zc33s 726, triathlon 432, blog 242, impreza-gdb 51).

## Scope

In scope: card rendering, shop URL construction, the shipped stylesheet, and
the Creators API client plus its sync CLI.

Out of scope: anything resembling `build-amazon-products.mjs`, the destructive
rebuild that triathlon's docs explicitly warn against. The sync CLI only ever
adds to and refreshes the product file — never rebuilds it from scratch.

## The API is Creators, not PA-API

Verified from the endpoints rather than the names: the client authenticates
against `creatorsapi.auth.<region>.amazoncognito.com/oauth2/token` and
`api.amazon.<tld>/auth/o2/token` — OAuth2 via Cognito. PA-API v5 would sign
requests with AWS4-HMAC, which appears nowhere.

`triathlon/docs/operations/amazon-affiliate-workflow.md` still calls this
"Amazon PA-API". That doc is stale and should be corrected during migration.

Access tokens live about an hour and are cached in memory for the process
lifetime. Nothing is persisted to disk, so the package needs no token state.

## Package layout

```
src/
  index.ts      Entry point: default-exports the remark plugin, re-exports the rest
  card.ts       renderAmazonCard() and its types
  shops.ts      Rakuten / Yahoo! / beacon URL builders (pure)
  remark.ts     ::amazon directive -> card HTML
  creators/     Creators API client, ported from blog's newest copy
  card.css      shipped stylesheet
bin/
  fetch.ts      product data sync CLI
```

`card.ts` and `shops.ts` stay pure: they take credentials and text as
arguments and never read `process.env`. Only `index.ts` and `bin/fetch.ts`
touch the environment. That keeps the rendering path testable without any
environment setup.

## Data model

Each repository keeps its own `src/data/amazon-products.json`, committed to
git, and syncs it with `bunx affiliate-card fetch`. The package owns the
fetching logic; the repository owns the data.

This deliberately moves `impreza-gdb` off build-time fetching. Its cards are
currently resolved during the build from a `better-sqlite3` cache, which
means every deploy needs API credentials, network access, and a working
native module. Committing the JSON instead:

- keeps deploys hermetic — `triathlon` and the others deploy from GitHub
  Actions, where a failed API call would break a release;
- keeps `better-sqlite3`, a native dependency, out of a package that four
  repositories install;
- matches what three of the four repositories already do.

The sync CLI **must preserve existing entries**. `triathlon` has ten ASINs
that the Creators API no longer returns (`B003ER7K0E` among them, used on a
live card) which render only from previously cached data. Dropping unresolved
ASINs would silently blank those cards, so a failed lookup keeps the old entry
and, for a genuinely new ASIN, falls back to a plain affiliate link without a
picture. Until 1.3.0 the fallback guessed a picture address from the ASIN; of
the 16 such entries in zc33s and triathlon, 15 answered with a 1x1 GIF.

## Theming

The markup follows `impreza-gdb`'s BEM structure, with its site-specific
coupling removed: no `hud-frame` / `hud-label` classes, and no
`// PARTS REGISTRY` kicker — a parts registry means nothing on a triathlon
blog.

Everything that reads as site voice becomes an option with a neutral Japanese
default: the kicker, the shop-section label, and the CTA text. `impreza-gdb`
passes its own strings at migration time to keep its current wording.

The kicker carries the **brand** rather than a disclosure. `PR` was the
default at first, on the reasoning that ステマ規制 makes it a requirement rather
than decoration; the author's call was to take it off the card, since a site
can disclose once per article instead. It remains available as
`labels: { kicker: 'PR' }`, and the README says so.

The ASIN and the description are off by default too. The ASIN identifies the
product to Amazon, not to a reader, and Amazon's description is the same
keyword-stuffed copy as the title.

The card renders no star rating: probing the API showed `customerReviews`
comes back null, so the rating inherited from impreza-gdb could never appear.

No script runs for the card, so what shows when a picture fails has to be in
the markup from the start: the mark lies behind the picture, which covers it.
`card.css` tells a missing picture from a loaded one by its size and clips it
away, because WebKit draws a frame and a sign for it that no other property
hides. That is why the picture must keep its own size (`width: auto`) and its
box, not the picture, is what has a fixed size.

The stylesheet drives colours, fonts, radii and spacing from custom
properties, so a site re-skins the card by overriding variables rather than
by forking the markup. That is how one shared stylesheet and four distinct
site identities coexist.

Some sites also set rules of their own on `.amazon-card__media` and its `img`,
for example `width: 100%; height: 100%` or a row instead of a column on a
phone. Those have to keep winning by source order alone, so the rules for the
box and the picture use no selector stronger than these two, and
`object-fit: contain` stays although the picture keeps its own size here. A
site that stretches the picture gives up the mark behind a missing one.

## Using it from Astro

Astro 7's native Markdown processor runs no remark or rehype plugins, so a
site whose Markdown depends on them declares the unified processor itself and
lists every plugin, this one included:

```js
// astro.config.mjs
import { createRemarkAmazon } from 'remark-affiliate-card'

markdown: {
  processor: unified({
    remarkPlugins: [remarkDirective, createRemarkAmazon(), /* … */],
  }),
}
```

`createRemarkAmazon()` reads the product data and credentials once and returns
the `[plugin, options]` pair — there is no integration left to do that for
you, so the site imports it directly and puts it in the list itself.

The ordering question that used to need a fixture — whether a plugin an
integration adds through `updateConfig` lands before a repository's own
directive handlers — is gone along with the integration. The site now writes
`remarkPlugins` itself, so it controls the order outright: place
`createRemarkAmazon()` after `remark-directive` (which parses `::amazon`) and
before any plugin that flattens unhandled directives to text, such as
`impreza-gdb`'s `remarkUnknownDirectives`.

Nothing injects the stylesheet either; a site imports
`remark-affiliate-card/card.css` itself.

Bare Amazon URLs are **not** auto-converted by default. `impreza-gdb` does
this today, but enabling it everywhere would silently turn existing Amazon
links in three sites' articles into cards. It becomes an opt-in flag.

Astro caches rendered content, so a plugin change needs `astro build --force`
to take effect — the same trap whether the plugin came from an integration or
a hand-listed `remarkPlugins` array.

## Environment contract

```
AMAZON_AFFILIATE_TAG              affiliate tag for Amazon links
AMAZON_CREATOR_CREDENTIAL_ID      Creators API credential
AMAZON_CREATOR_SECRET             Creators API credential
AMAZON_CREATOR_CREDENTIAL_VERSION optional, defaults to 3.3
AMAZON_MARKETPLACE                optional, defaults to www.amazon.co.jp
RAKUTEN_AFFILIATE_ID              omit to hide the Rakuten button
YAHOO_VC_SID                      omit to hide the Yahoo! button
YAHOO_VC_PID                      omit to hide the Yahoo! button
```

A missing shop credential hides that button rather than rendering a broken
link. `triathlon` currently reads `PUBLIC_AMAZON_AFFILIATE_TAG`, which is
unset — it works only because the hardcoded fallback happens to equal the
real tag. That dead read goes away with the migration.

## Migration

The package was published as `astro-affiliate-card` through 0.4.1. It was
renamed to `remark-affiliate-card` and republished as 1.0.0 because, by that
point, nothing it shipped depended on Astro: the only external runtime import
was `unist-util-visit`, Astro appeared solely in an erased `import type`, and
all five consuming sites had already moved onto `markdown.processor` and
`createRemarkAmazon`, leaving the integration a no-op. What the package
actually is, precisely, is a remark plugin, and the unified ecosystem's
`remark-*` naming is how those get found. `astro-affiliate-card@0.4.1` stays
on npm, permanently, for anyone still on Astro 4–6 who wants the integration.

Fewest cards first, so a mistake is cheapest where it is most likely:

Planned as fewest-cards-first, but the author chose **triathlon** as the pilot
so the package could be proven on the site being worked on.

1. **triathlon** (432 cards) — piloted via a `file:` link. Verified against a
   pre-migration baseline: 432 tagged links and 263 unique ASINs, unchanged,
   plus 1,037 Rakuten and Yahoo! buttons that did not exist before. The sync
   CLI ran end-to-end against real credentials: 261 ASINs in, 261 out, nothing
   dropped.
2. Publish to npm.
3. **impreza-gdb** (51) → **blog** (242) → **zc33s** (726), pinned to the
   published version.

Two things the pilot taught, both now handled: a host site's own `a` rules can
outrank the package stylesheet, which is what `linkClass` exists for; and
Astro caches rendered content, so a plugin change needs `astro build --force`
to take effect.

Per repository: drop the `amazon:` entry from the rehype components map
(keeping `remark-directive`), delete the old renderer and `amazon-creators`
copy, and register the plugin through `createRemarkAmazon` in the site's own
`markdown.processor`.

Article syntax does not change. `::amazon{asin="..."}` keeps working, so no
content is rewritten — only the generated HTML and CSS change.

Each step verifies that the built card count and affiliate tags match what
the site produced before.

## Testing

`impreza-gdb`'s 18 existing tests are the starting point, ported and adjusted
for the neutralized strings. Beyond them, the cases that matter are the ones
that would silently cost money or break pages:

- a sync that cannot resolve an ASIN keeps the existing entry;
- missing product data falls back to a plain affiliate link;
- each shop button disappears when its credential is absent;
- HTML escaping of every interpolated field;
- remark plugin ordering against a repository's own directive handlers.
