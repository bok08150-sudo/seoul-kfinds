# Seoul K-Finds — link in bio

Live page: **https://bok08150-sudo.github.io/seoul-kfinds/**

Instagram: [@seoul.kfinds](https://www.instagram.com/seoul.kfinds/)

A single, fast, mobile-first link page. No framework, no build step, no trackers,
no cookies — plain HTML, CSS, and one small script.

## How to add a partner link

Everything lives in **`js/links.js`**. Open it, fill in `url` (and `code` if the
partner gave you a promo code), save, then push:

```bash
git add js/links.js
git commit -m "Add YesStyle link"
git push
```

GitHub Pages rebuilds in about a minute. A card with an empty `url` stays as a
greyed-out "Soon" card; as soon as `url` is filled it becomes a live button that
opens in a new tab.

To add a fourth card, copy one `{ ... }` block inside `links`.

## Structure

```
index.html          page markup
css/style.css       all styling (colour tokens at the top)
js/links.js         ← the only file you normally edit
assets/logo.png     brand logo (also used as favicon / share image)
```

## Notes

- The page carries no personal information — no name, phone, or email.
- Affiliate disclosure sits in the footer and should stay there.
- Live links are marked `rel="noopener sponsored"`.
