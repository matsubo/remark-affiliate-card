# remark-affiliate-card

[![npm](https://img.shields.io/npm/v/remark-affiliate-card?logo=npm&color=cb3837)](https://www.npmjs.com/package/remark-affiliate-card)
[![CI](https://github.com/matsubo/remark-affiliate-card/actions/workflows/ci.yml/badge.svg)](https://github.com/matsubo/remark-affiliate-card/actions/workflows/ci.yml)
[![downloads](https://img.shields.io/npm/dm/remark-affiliate-card?color=1f6feb)](https://www.npmjs.com/package/remark-affiliate-card)
[![license](https://img.shields.io/npm/l/remark-affiliate-card?color=444)](./LICENSE)

A remark plugin that renders Amazon product cards from a `::amazon`
directive, with optional Rakuten and Yahoo! Shopping links alongside.

```markdown
この記事で使ったウマです。

::amazon{asin="B003F5VYKW"}
```

<img width="835" height="324" alt="image" src="https://github.com/user-attachments/assets/39ddfbda-8fc9-42f7-bbd1-3c4bebb0a2d8" />


Product data comes from the Amazon Creators API, is committed to your
repository as JSON, and is refreshed with a CLI — so builds and deploys never
depend on the API being up.

## Install

```sh
bun add remark-affiliate-card remark-directive
```

Any unified pipeline can use it:

```js
import remarkDirective from 'remark-directive'
import remarkParse from 'remark-parse'
import { createRemarkAmazon } from 'remark-affiliate-card'
import { unified } from 'unified'

unified()
  .use(remarkParse)
  .use(remarkDirective)
  .use(...createRemarkAmazon(options))
```

The default export is the raw remark plugin, but it expects already-resolved
product data and credentials — nothing a consumer should assemble by hand.
`createRemarkAmazon(options)` does that resolution and hands back a
`[plugin, resolvedOptions]` pair, which is why it is spread into `.use()`
here rather than passed as the plugin itself.

`remark-directive` is yours to register: nothing parses `::amazon` on its own,
and without it the directive reaches the page as literal text. Sites that only
convert bare Amazon URLs (`bareUrls: true`) do not need it.

### With Astro

Astro 7's native Markdown processor runs no remark or rehype plugins, so a site
whose Markdown depends on them declares the unified processor itself. This is
the shape every site using this plugin is on:

```js
// astro.config.mjs
import { unified } from '@astrojs/markdown-remark'
import { createRemarkAmazon } from 'remark-affiliate-card'

markdown: {
  processor: unified({
    remarkPlugins: [remarkDirective, createRemarkAmazon(), /* … */],
  }),
}
```

`createRemarkAmazon()` reads the product data and the credentials for you and
returns the `[plugin, options]` pair. Import the stylesheet yourself:

```css
@import "remark-affiliate-card/card.css";
```

## Configure

```js
createRemarkAmazon({
  dataFile: 'src/data/amazon-products.json',
  labels: {
    kicker: 'PR',          // overrides the brand; see Disclosure below
    cta: 'Amazonで見る',
    shopsLabel: '他で探す',
    showAsin: false,
    showDescription: false,
    frameClass: '',        // extra class on the card root, for your own skin
    linkClass: '',         // extra class on every anchor; see Styling below
  },
  bareUrls: false,         // also convert standalone Amazon URLs
  showPrices: false,       // render stored prices; see Prices below
})
```

Credentials come from `.env` or the environment:

| Variable | Required | Purpose |
| --- | --- | --- |
| `AMAZON_AFFILIATE_TAG` | yes | Associates tag on Amazon links |
| `AMAZON_CREATOR_CREDENTIAL_ID` | for `fetch` | Creators API credential |
| `AMAZON_CREATOR_SECRET` | for `fetch` | Creators API credential |
| `AMAZON_CREATOR_CREDENTIAL_VERSION` | no | defaults to `3.3` |
| `AMAZON_MARKETPLACE` | no | defaults to `www.amazon.co.jp` |
| `RAKUTEN_AFFILIATE_ID` | no | omit to hide the Rakuten button |
| `YAHOO_VC_SID` | no | ValueCommerce site id |
| `YAHOO_VC_PID` | no | ValueCommerce program id |

A shop with no credentials gets no button, rather than a link that goes
nowhere.

## Fetching product data

```sh
bunx affiliate-card fetch
```

Scans your posts for ASINs, asks the Creators API about the ones that are new
or older than 14 days, and writes `src/data/amazon-products.json`. Commit that
file: it is both the build's data source and its own cache.

```
--posts <dir>     posts to scan  (default src/content/posts)
--asin <A,B>      products to fetch without a post
--out <file>      product file   (default src/data/amazon-products.json)
--max-age <days>  refetch entries older than this (default 14)
--force           refetch everything, ignoring cache freshness
--no-prices       leave price, list price, rating and review count out
```

A site without Markdown names its products itself; the posts are then scanned
only if `--posts` is given too:

```sh
bunx affiliate-card fetch --asin B003F5VYKW,B00TQMO5E0
```

`--no-prices` keeps those four fields out of every entry of the file, also of
the ones already in it. Use it when the site never shows them: Amazon allows
them only while they are fresh.

Amazon's policy caps cached product content at 24 hours. A site that wants to
stay inside that runs the command at least daily with `--max-age 1` and
rebuilds afterwards.

**An ASIN the API stops resolving keeps whatever was captured when it still
existed.** Products get delisted and never come back, and overwriting those
records with empty stubs would blank out cards that render perfectly well
today. A brand-new ASIN that cannot be resolved falls back to a plain
affiliate link.

The command exits non-zero only when *every* batch fails, which means a
credential or connectivity problem. Individual ASINs going missing is routine
and does not fail a build.

### Note on the API

This talks to the **Creators API**, not Product Advertising API v5 — Amazon
retired PA-API on 2026-05-15, and its access keys do not work here. Issue a
credential pair in Associates Central → Tools → Creators API.

The API does not return customer reviews: `customerReviews` comes back null,
so the card renders no star rating. It does return the brand, which the card
shows above the title.

## What the card shows

Image, brand, title, and a buy button — plus Rakuten and Yahoo! search links
when those are configured.

Deliberately absent by default:

- **The price.** See [Prices](#prices).
- **The ASIN.** It identifies the product to Amazon, not to a reader.
- **The description.** Amazon's description is the same keyword-stuffed
  marketing copy as the title, so showing both doubles the noise.
- **A full-length title.** Amazon titles run past 100 characters of search
  terms; the card clamps to two lines so the buy button stays above the fold.

The ASIN, the description and the title length are available through `labels`
for a site that wants them.

### The picture

- It is loaded lazily and decoded with the page (`decoding="sync"`). Left to
  its own schedule, WebKit was seen to load such a picture and never paint it.
- Nothing moves when it arrives: its box has a fixed size. `fetch` also stores
  the size of the picture, and the card then carries `width` and `height`.
- If it does not load, the Amazon mark shows in its place, without a script and
  without the browser's own sign for a missing picture.
- A product that the API does not know has none. Product files from before 1.3.0
  hold a guessed address on `images-na.ssl-images-amazon.com` for it; the card
  ignores that, as it answers with an empty pixel.

A site with a Content-Security-Policy needs `img-src https://m.media-amazon.com`.

## Prices

Off by default. `fetch` still stores `price` and `listPrice` unless it runs with
`--no-prices`, but the card renders them only with `showPrices: true`.

Amazon's [Associates Program Policies](https://affiliate.amazon.co.jp/help/operating/policies)
allow a price only when it came from the API, and non-image product content
may be cached for at most 24 hours before it has to be refreshed. When it is
refreshed less often than hourly, the price needs an as-of date and time next
to it, plus Amazon's disclaimer. A product file committed to the repository and
baked into static HTML is usually weeks old, so a price on the card is both out
of date and outside the policy. The buy button takes the reader to the live
price.

Turn it on only if the site rebuilds from fresh data at least daily and adds
the timestamp and disclaimer itself.

## Disclosure

Japan's ステマ規制 requires advertising to be identifiable as advertising, and
affiliate placements fall under it. The card carries no disclosure by default,
because a site can equally disclose once per article — repeating it on every
card is the noisier of the two options.

If you want it on the card, set `labels: { kicker: 'PR' }`. If you disclose at
the article level instead, make sure something on the page actually says so.

## Styling

The stylesheet drives every colour, radius and font through an `--aff-*`
custom property, so you re-skin by overriding variables rather than forking
markup:

```css
.amazon-card {
  --aff-accent: #d2691e;
  --aff-radius: 0;
}
```

| Property | Default | What it sets |
| --- | --- | --- |
| `--aff-bg`, `--aff-fg`, `--aff-muted`, `--aff-border` | light card | colours of the card |
| `--aff-accent` | `#0969da` | the button |
| `--aff-focus` | `--aff-accent` | the frame around a link that has the keyboard focus |
| `--aff-star`, `--aff-price` | | rating and price |
| `--aff-media-bg` | `#fff` | behind the picture |
| `--aff-media-size` | `11.5rem` | side of the picture's box |
| `--aff-kicker-size` | `max(0.8125rem, 12px)` | the line above the title |
| `--aff-radius`, `--aff-gap`, `--aff-font`, `--aff-max-width` | | shape and type |

The kicker is shown as it is written. For capitals, as before 1.3.0:

```css
.amazon-card__kicker-tag {
  text-transform: uppercase;
}
```

Dark mode follows your page's own marker — `.dark` or `[data-theme="dark"]` on
the root element. It deliberately does not use `prefers-color-scheme`: sites
that resolve an "auto" setting in JavaScript stamp the result on `<html>`, and
a media query would fight that and darken the card for a reader who had
explicitly chosen light.

If your site styles every `<a>` in prose, its rules will outrank this
package's. Rather than escalating specificity, pass your own escape-hatch
class:

```js
// for a site with `.custom-md a:not(.no-styling) { … }`
createRemarkAmazon({ labels: { linkClass: 'no-styling' } })
```

## Bare Amazon URLs

Off by default. With `bareUrls: true`, a paragraph containing nothing but an
Amazon link becomes a card. A link inside a sentence stays a link.

It is opt-in because enabling it rewrites existing prose — that is a content
change, and it should be a decision rather than a surprise after an upgrade.

## Using the pieces directly

Every layer is exported, so you can render a card outside the remark pipeline:

```js
import { renderAmazonCard } from 'remark-affiliate-card/card'
import { resolveShopLinks } from 'remark-affiliate-card/shops'

const links = resolveShopLinks('メダリスト ジェル', { rakutenAffiliateId: '…' })
const html = renderAmazonCard({ url, title, price }, links)
```

`renderAmazonCard` and the URL builders are pure: credentials and text arrive
as arguments, never from the environment.

## License

MIT
