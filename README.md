# Marsatek website

A plain HTML + CSS site, hosted for free on GitHub Pages. There is no build step: edit a file, commit, and the site updates within a minute or two.

## Structure

```
index.html        Home
services.html     Services
work.html         Case studies
about.html        About
contact.html      Contact form, email, booking link
404.html          Not-found page
assets/css/style.css   All styles (colours and font are tokens at the top)
assets/js/main.js      Mobile menu toggle
assets/img/            Images and favicon
```

## Filling in the content

- Text highlighted in yellow on the live site is placeholder copy. It has `class="placeholder"`. Replace the text and remove the class.
- Search the repo for these and replace them everywhere:
  - `https://cal.com/your-link`: your booking link (Cal.com or Calendly).
  - `hello@marsatek.com`: your real contact email.
  - `YOUR_ACCESS_KEY` in `contact.html`: your free [Web3Forms](https://web3forms.com) key. Enter your email there and they send you the key; form submissions then arrive in that inbox.
- The header and footer are repeated in each page. If you change a nav link, change it in every `.html` file.
- To change the accent colour, edit `--accent` (and `--accent-hover`, `--accent-soft`) at the top of `style.css`.

## Adding French

The site is set up so a French version can sit in a `fr/` folder:

1. Copy each page into `fr/` (for example `fr/index.html`) and translate it.
2. In the copies, set `<html lang="fr">` and change asset paths from `assets/...` to `../assets/...`.
3. In every page, uncomment the `hreflang` links in `<head>` and the `FR` / `EN` language-switch link in the nav.

## Hosting (GitHub Pages)

Settings → Pages → Build and deployment → Source: **Deploy from a branch**, branch **master**, folder **/ (root)**. The site is served at `https://marsatek.github.io/Marsatek-website/`. A custom domain can be added on the same settings page.

## Preview locally

```
python3 -m http.server 8000
```
Then open http://localhost:8000.
