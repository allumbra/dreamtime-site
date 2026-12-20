# Dreamtime website

Static HTML/CSS site. Serve this directory with a static HTTP server; no build or dependencies required.

## Only released games are shown
A game goes on dreamti.me only on the day it is released in a store (owner, 2026-12-20: it is too easy to copy an idea). Until then there is no page, card, art, name or link for it anywhere on the site, unlisted pages included. A test track (TestFlight, Play closed or internal testing) is not a release.

The one exception is a page a store requires before release, such as a privacy policy or account deletion page: keep it at its URL, link to it from no other part of the site, and give it `<meta name="robots" content="noindex">`. On release day, remove `noindex` and link it.

## Add the trailer
Set `patidaTrailerUrl` in `assets/site-config.js` to a public HTTPS YouTube watch, share, Shorts, or embed URL. The Patida page replaces the coming-soon placeholder with a responsive privacy-enhanced embed. Empty or invalid URLs retain the placeholder. No autoplay or YouTube request occurs without a valid configured URL.

## Sources
- Dreamtime artwork: `../dreamtime/art/dreamtime night logo.png`.
- Patida illustration: `../summazing/docs/store/patida-feature-graphic.png`.
- Screenshots: `../summazing/docs/visual-previews/original.png` and `solved-next-phone.png`. These are labeled development previews.
- Gameplay copy: `../summazing/docs/store/full-description-v2.md`.
- Platform label: For Android · iOS coming soon, as specified by the site owner. No store URL is configured.

Assets are copied locally. Existing privacy pages, domain settings, advertising and Google verification files are preserved.

## Layered homepage artwork
The homepage reuses the traced lettering and hill clipping paths from `../dreamtime/art/editable-v1/dreamtime-master.svg`. The original PNG supplies the moon and painted hill textures through shared inline SVG definitions. CSS supplies an expandable sky and stars; the title and hills retain independent proportions. Adjust `.landscape-content` padding or `.landscape` min-height to expand the sky without stretching the logo or hills.

## Game pages, What's new and contact
Each game has a page (`<game>/index.html`) with a **Talk to us** section (`#contact`) and a What's new list: `minersweeper/news/` and `patida/news/`. Shared styles for these live in `assets/site.css`.

**You asked, we changed.** No page shows or explains the You asked pill until a What's new entry earns it (the owner, 2026-12-20: a site that explains a pill it never shows promises something it doesn't deliver). Mark an entry only when a real player message asked for that change, and keep the line to what changed, never who asked:

```html
<li><span class="asked">You asked</span> Hints stay on the move you picked.</li>
```

The first such entry also brings the explanation back, in the same change:

- That game's `news/index.html`, inside `.news-intro`, after the intro paragraph: `<p class="legend">Changes that came from your feedback are marked <span class="asked">You asked</span>.</p>`
- That game's page, at the end of `#contact`: `<p class="legend">When your feedback changes the game, we say so: look for <span class="asked">You asked</span> in <a class="text-link" href="news/">What's new</a>.</p>`
- `index.html`, at the end of the Talk to us paragraph: `When your feedback changes a game, we say so in its What's new, marked <span class="asked">You asked</span>.`

The `.asked` and `.legend` styles stay in `assets/site.css` for this.

Use the same "You asked:" wording in the store release notes for that build. The Community advisor in the dreamtime repo (`community/README.md`) decides which changes get the tag.

