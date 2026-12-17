# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Overview

Single-page Spanish landing site for "Fundación Social Manos Amigas ISEL", a children's development and prevention foundation. It is plain static HTML and CSS: no build step, package manager, linter, or tests. Open `index.html` in a browser, or serve the folder with `npx serve .`.

- `index.html`: all content, in Spanish. Sections are Inicio, Prevenir jugando, Misión, Objetivos (including Proyecto Sueños), Cómo nos sostenemos, and Contacto with the social links.
- `404.html`: custom not-found page for Cloudflare Pages (without it, Pages serves `index.html` with a 200 for unknown URLs). It uses root-absolute paths because it is served from any URL, and it is `noindex`.
- `wrangler.jsonc` and `.assetsignore`: the site is deployed as a Cloudflare Workers static-assets project named `manos-amigas-isel` (the name must match the project in the dashboard). `not_found_handling: "404-page"` is what makes `404.html` answer unknown URLs, and `.assetsignore` keeps `CLAUDE.md`, `.gitignore` and the config out of the public site. `_headers` must stay out of `.assetsignore`.
- `_headers`: Cloudflare Pages HTTP headers. Security headers apply to every route, and `/assets/*` plus `favicon.ico` are cached for 30 days. Asset filenames are not hashed, so after replacing an image under the same name, rename it or expect stale copies until the cache expires. There is deliberately no CSP, because the page uses Google Fonts and an inline JSON-LD block; if you add one, allow both. HTML, CSS, `sitemap.xml` and `robots.txt` keep Pages' default revalidation so edits show up quickly.
- `sitemap.xml` and `robots.txt`: for Google Search Console. The production URL is https://fundacionsocialmanosamigasisel.org/. Update `lastmod` in the sitemap when content changes. `index.html` also carries the canonical URL, Open Graph/Twitter tags, and an NGO JSON-LD block (including the social profiles in `sameAs`); keep them in sync with the page copy and links.
- `styles.css`: all styling. Brand colors are CSS variables in `:root`, sampled from the logo.
- `assets/origin/`: the original logo PNGs (`LOGO ISEL_*`, about 1 MB each). They are sources only: the page must not load them, and `robots.txt` blocks the folder. Don't regenerate them.
- `assets/`: optimized derivatives the page actually uses, made from `assets/origin/` with Pillow: `hero-460/920.webp`, `header-440.webp` (tightly cropped), `og-image.jpg` (1200x630), `favicon.png` (96x96), `favicon-48.png` and `apple-touch-icon.png`. `favicon.ico` lives in the repo root. Google needs favicons in multiples of 48 px. If a logo changes, regenerate these from `assets/origin/`.

## Design decisions to preserve

- The orange and yellow arc around the hero logo is an SVG that draws itself on load. It is the page's single deliberate motion, and `prefers-reduced-motion` disables it. Don't add scattered entrance or hover animations.
- Headings use Montserrat, which matches the logo lettering. Body text uses Lora.
- The header logo (`.brand`) uses `assets/header-440.webp`, which is already tightly cropped to the logo's content (no CSS cropping). Its width is set on `.brand` (212px, 170px on mobile).
- Orange and yellow are used as fills with navy text only, because they don't have enough contrast as text on white.
- Social links are text labels, not brand icons. The contact number is +57 316 622 7992, linked through `wa.me`.
- The copy is a refined version of the foundation's own text. Don't add facts such as statistics, dates, or donation channels that the foundation hasn't provided.
