# Coached by Nikki — Website (v2)

Clean, bright, modern marketing site for Nikitha Akkara's nutrition-led coaching practice. Built with Nikki's real photography and video testimonials.

## Stack

- Single `index.html` — HTML, CSS, vanilla JS, no build step
- Google Fonts: Geist (sans) + Instrument Serif (italic accents only)
- Real assets in `/assets/images` and `/assets/videos`

## Asset notes

- **Hero**: cut-out PNG of Nikki, optimised to webp (~99KB)
- **8 transformation results** in webp format for the gallery
- **3 video testimonials** (Vidya, Anusha, Shilpa) — compressed to ~10MB each from ~30MB originals, with poster frames

## Run locally

```bash
python3 -m http.server 8000
# visit http://localhost:8000
```

## Deploy

### Vercel (recommended)
1. Push to GitHub
2. Import at vercel.com/new
3. Framework: Other (no settings needed)
4. Deploy
5. Add custom domain in Project Settings → Domains
6. Update DNS at registrar to point to Vercel

### GitHub Pages
1. Push to GitHub
2. Settings → Pages → main branch, root
3. Add CNAME file with custom domain
4. Update DNS A records

## Brand notes

- **Palette**: near-white (#FAFAFA), ink (#0A0A0A), warm orange accent (#FF5A1F)
- **Typography**: Geist throughout, Instrument Serif italic for accent words only
- **Voice**: Direct, modern, anti-extreme. Nutrition-first messaging.
- **Sections**: Hero → Approach → Method → Showcase → Specialties → Meet → Results → Videos → Programs → Week → FAQ → CTA → Footer

## Roadmap

- [ ] Confirm pricing display strategy with Nikki
- [ ] Add real client first names (Anonymous placeholders need updating)
- [ ] Build out specialty pages (PCOS, Post-partum, Weight Loss)
- [ ] Add Sanity CMS for testimonial / journal management
- [ ] Application form integration (Typeform recommended)
- [ ] Analytics (Plausible / GA4)
- [ ] Replace Wix-pointing social icons with real Instagram / YouTube / TikTok URLs
