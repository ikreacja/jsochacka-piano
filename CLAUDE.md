# CLAUDE.md — Joanna Sochacka Piano Website

## Project Overview

One-page portfolio website for **Joanna Sochacka**, a Polish concert pianist and Steinway Artist based in Hanover, Germany.

## Repository & Deployment

- **GitHub repo:** https://github.com/ikreacja/jsochacka-piano.git
- **Live URL:** https://joannasochacka.vercel.app/
- **Hosting:** Vercel (auto-deploys from GitHub)

## Tech Stack

- Static HTML single-page site (`index.html`)
- No framework / no build step — pure HTML + CSS + vanilla JS
- Google Fonts: Playfair Display, Cormorant Garamond, Montserrat
- CSS custom properties for theming (gold/black luxury palette)

## Multilingual System

6 languages via `data-lang` attribute: **fr** (default), **en**, **pl**, **de**, **es**, **zh**

- All visible text elements have 6 `data-lang` variants
- JS language switcher toggles `.active` class
- Page `<title>` updates per language via `TITLES` object in script
- Default language: French (`<html lang="fr">`)

## Key Sections (in page order)

1. **Hero** — full-screen with background image + name/subtitle/CTA
2. **Critiques** — international press reviews (cards)
3. **Gallery** — horizontal scrollable photo gallery with lightbox
4. **Repertoire** — concertos with orchestra (4 groups: Classical, 19th C, 20th C, Polish + Special Programme)
5. **Solo Recitals** — solo piano repertoire (2 groups: Various Composers, Women Composers)
6. **Biography** — text bio with portrait
7. **Contact** — booking info with email/phone
8. **Footer** — Steinway badge + copyright + iKreacja credit

## CSS Architecture

- CSS variables in `:root` (gold palette: `--gold`, `--gold-light`, `--gold-dark`)
- Scroll-reveal animations via `.reveal` class + IntersectionObserver
- Responsive: mobile hamburger nav, flexible grids
- Repertoire uses `.repertoire-section`, `.repertoire-grid`, `.repertoire-group` classes

## Adding Content

### New repertoire items
Follow existing pattern — 6 `<li data-lang="xx">` per piece inside a `.repertoire-group ul`.

### New language text
Every user-visible element needs all 6 `data-lang` variants.

## Images

- Located in `images/` subfolder
- Hero: `hero-stage-spotlight.webp`
- Gallery photos: `gallery-*.webp`
- Portrait: in bio section

## Footer Credit

Discreet "Made by iKreacja" link (https://ikreacja.pl) in footer — very subtle styling (low opacity, small font).

## Important Notes

- Composer names are localized per language convention (e.g., Rachmaninov/Rachmaninoff/Rachmaninow)
- Polish version uses "Pianistka" (not "Pianistka koncertowa") — intentional simplification
- Czech diacritics must be preserved in composer names (e.g., Vitezslava Kapralova)
- `concert.html` is a separate concerts/events page
