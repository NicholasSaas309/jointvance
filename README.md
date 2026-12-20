# JointVance — Landing Page

Static single-page sales landing for **JointVance**, a joint-support supplement
(turmeric + boswellia + black pepper extract) for joint comfort, mobility and flexibility.

Page structure modeled on an existing template (header, hero, social comments,
"five ways", formula, video testimonials, trust badges, pricing, 60-day guarantee,
reviews wall, FAQ, footer) and rebuilt around the JointVance product and branding.

## Structure
```
index.html          # the whole page (inline CSS + JS)
vercel.json         # static hosting config
assets/img/         # product bottles (2/3/6), trust badges, guarantee seal, favicon
assets/video/       # two customer video testimonials
```

## Deploy (Vercel)
No build step — it's a pure static site with `index.html` at the repository root,
so importing this repo in Vercel serves it at `/` with no 404.

- Framework Preset: **Other** (Static)
- Build Command: *(none)*
- Output Directory: `./` (root)

## Checkout
The three pricing buttons point to the BuyGoods checkout for the 2, 3 and 6-bottle
packages. Tracking is handled by the deferred script in `<head>`.
