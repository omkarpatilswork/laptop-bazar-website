# Laptop Bazar — Website

Official website for **Laptop Bazar**, a brand of **Cyber Peripherals Pvt. Ltd.** — IT hardware retail and distribution in Maharashtra since 1992.

## What's on the site

- **Hero:** tagline, key stats, regional distributor brands, quick CTAs and a live "Open now / Closed" status (IST)
- **Store locator:** every store, branch and the head office, filterable by city and brand, with tap-to-call and Google Maps directions
- **Products:** all product categories, including MAXHUB business and education tech
- **Brands:** regional distributor brands plus the wider portfolio
- **Services:** sales, specialised hardware, repairs, AMC, installation and networking
- **B2B solutions:** who we serve, plus a direct B2B enquiry option
- **About:** company story, success stories and achievements, and a year-by-year journey
- **Why choose Laptop Bazar, Mission & Vision, Core Values**
- **Contact:** phone, WhatsApp, email, Instagram, head office and branch addresses
- **Enquiry form:** business and personal enquiries are sent straight to WhatsApp (email via Web3Forms is optional)
- Responsive across mobile, tablet and desktop, with SEO meta and LocalBusiness structured data

## Project structure

```
index.html          ← the built, self-contained site (deploy this file)
src/
  body.html         ← page markup
  style.css         ← styles
  app.js            ← store data, filters, form logic, settings
  sprite.html       ← SVG icon set
  build.py          ← builds index.html from the files above
  assets/
    laptop-bazar-logo.png
    logos/*.webp    ← brand logos
```

## Editing

| To change… | Edit |
|---|---|
| Store list, addresses, phone numbers | `STORES` array at the top of `src/app.js` |
| WhatsApp number, enquiry email, Web3Forms key | `SETTINGS` at the top of `src/app.js` |
| Store opening hours | `HOURS` in `src/app.js` |
| Text and sections | `src/body.html` |
| Colours, fonts, layout | `src/style.css` |

Then rebuild:

```bash
cd src
python build.py      # writes ../index.html
```

## Deploy

`index.html` is a single file with all CSS, JS and images inlined. Upload it to any static host. On Netlify: **Add new site → Deploy manually**, then drag in the file (or connect this repo; no build command is needed and the publish directory is the repo root).

## Receiving enquiries by email (optional)

1. Create a free access key at [web3forms.com](https://web3forms.com) using the enquiry email address.
2. Paste it into `SETTINGS.web3formsKey` in `src/app.js` and rebuild.

---

Brand names and logos are trademarks of their respective owners.
