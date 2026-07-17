# DaSilva Luxury Rides — Site Rebuild

Static rebuild of dasilvaluxuryrides.com (originally on Wix), optimized for speed and mobile,
with a WhatsApp contact option added throughout.

## What changed
- Rebuilt from Wix into plain HTML/CSS/JS — no builder bloat, fast load, no tracking scripts.
- New design: "town car black" palette (brass + burgundy accents), Fraunces/Inter/IBM Plex Mono type.
- WhatsApp added in: header button, mobile menu, every CTA band, footer, and a floating
  chat button on every page. Number wired: +1 (347) 248-1073.
  Message pre-fills with "Hello DaSilva Luxury Rides, I'd like to book a ride."
- Fully responsive with a mobile nav drawer, visible keyboard focus, and reduced-motion support.
- Existing booking links (Capital Drive) and client log-in (MyLimoBiz) preserved as-is.
- Added robots.txt + sitemap.xml for basic SEO hygiene.

## Structure
- index.html, about.html, services.html, testimonials.html, contact.html
- styles.css — all design tokens and layout
- script.js — mobile nav + scroll reveal + form handling (client-side only)

## To change the WhatsApp number
Find/replace `13472481073` (no plus, no spaces — wa.me format) across all HTML files.

## To deploy
### GitHub Pages (what you used before)
1. Unzip this into your repo (replace old files).
2. Commit and push to the branch GitHub Pages serves from (usually `main` or `gh-pages`).
3. Site updates at your existing GitHub Pages / custom domain within a few minutes.

### Any static host (Netlify, Vercel, S3, etc.)
Drag the unzipped folder in, or point the host at this folder — no build step needed.

## Forms note
The quote/contact/feedback forms are client-side only right now (they show a confirmation
message but don't send anywhere) — same as before, this needs a form backend or Wix-equivalent
to actually receive submissions. WhatsApp is the reliable channel until that's wired up.
