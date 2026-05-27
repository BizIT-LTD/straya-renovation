# Straya Building — Static Website

Commercial and residential builder website for **Straya Building and Construction Pty Ltd**.

Static HTML — no build system, no PHP, no WordPress. Upload folder contents directly to Hostinger `public_html`.

---

## File Structure

```
/
├── index.html
├── about.html
├── contact.html
├── assets/
│   ├── css/style.css          Single stylesheet, no frameworks
│   ├── js/main.js             Mobile nav toggle only
│   └── images/
│       ├── logo/
│       │   └── straya-building-logo.jpeg
│       └── stock/             All photography stored locally — no hotlinks
│           ├── hero-modern-builder.jpg
│           ├── residential-renovation.jpg
│           ├── commercial-construction.jpg
│           ├── building-detail.jpg
│           └── team-on-site.jpg
├── ABN/
│   └── abn.jpeg               Official ABN register screenshot (source of truth)
└── Photoes/                   Original supplied photos — not used in the live site
```

---

## Photo Credits

All stock photography is free for commercial use. No attribution required under their respective licences, but credited here for reference.

| File | Source | Licence |
|------|--------|---------|
| `hero-modern-builder.jpg` | Pexels · Photo ID 7031581 | [Pexels Licence](https://www.pexels.com/license/) |
| `residential-renovation.jpg` | Unsplash · photo-1600585154340-be6161a56a0c | [Unsplash Licence](https://unsplash.com/license) |
| `commercial-construction.jpg` | Pexels · Photo ID 11861957 | [Pexels Licence](https://www.pexels.com/license/) |
| `building-detail.jpg` | Pexels · Photo ID 210695 | [Pexels Licence](https://www.pexels.com/license/) |
| `team-on-site.jpg` | Pexels · Photo ID 1078879 | [Pexels Licence](https://www.pexels.com/license/) |

The files in `Photoes/` are phone screenshots of image search results with third-party UI overlays. They were reviewed as references only and are not used in the live site.

---

## Contact Form Note

The enquiry form on `contact.html` uses `action="mailto:..."` which opens the visitor's email application. This is front-end only — no server-side processing occurs.

**To enable direct website submissions**, connect a form service:
- [Formspree](https://formspree.io) — update `action` to your Formspree endpoint and remove `enctype`
- [Netlify Forms](https://www.netlify.com/products/forms/) — add `data-netlify="true"` attribute to `<form>`
- Custom PHP `mail()` handler if Hostinger PHP is enabled

---

## Deployment — Hostinger

1. Upload all files to `public_html/` maintaining the folder structure exactly.
2. Confirm `index.html` is in the root of `public_html/` (not inside a subfolder).
3. All image and CSS paths are relative — no URL changes required.
4. No `.htaccess` rules needed for basic static hosting.
5. Check: Home, About, Contact pages load; logo loads; mobile menu works; phone/email links are clickable.

---

## Local Use

Open `index.html` directly in a browser. Relative paths work from the file system — no server needed.

---

## Company Details (from ABN register — `ABN/abn.jpeg`)

| Field | Value |
|-------|-------|
| Entity Name | STRAYA BUILDING AND CONSTRUCTION PTY LTD |
| ABN | 40 690 564 231 |
| ACN | 690 564 231 |
| Entity Type | Australian Private Company |
| ABN Status | Active from 1 September 2025 |
| GST | Registered from 1 September 2025 |
| Main Business Location | VIC 3106 |

Contact details (from project brief):
- **Email:** info@strayabuilding.com.au
- **Phone:** 0410 451 119
- **Address:** 129 Greensborough Rd, Macleod VIC 3085

---

## Design Notes

- **Colour palette:** charcoal-black `#0b0b09` · warm gold `#c8a84a` · cream `#f6f3ec` · white `#ffffff`
- **Typography:** system UI font stack — works offline, no Google Fonts dependency
- **Responsive breakpoints:** 1024px · 768px · 480px
- **No external CSS or JS frameworks** — pure CSS Grid / Flexbox and minimal vanilla JS
- **Logo sizing:** max-height 62 px desktop · 50 px mobile (CSS-controlled, not HTML attributes)

---

## Assumptions and Omissions

- Builder licence details were not visible in supplied files and were not invented.
- Insurance, project portfolio, staff profiles, testimonials, awards, and years-in-business claims were not supplied and are not included.
- The street address (129 Greensborough Rd, Macleod VIC 3085) was supplied in the project brief; the ABN register shows main business location as VIC 3106.
