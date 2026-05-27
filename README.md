# Straya Building Static Website

This is a simple static HTML website for Straya Building / Straya Renovation. It has no WordPress, PHP, database, backend, build tool, or external image hotlinks.

Pages:

- `index.html` - Home
- `about.html` - About Us
- `contact.html` - Contact Us

## Company Details Used

Visible in `ABN/abn.jpeg`:

- Entity name: STRAYA BUILDING AND CONSTRUCTION PTY LTD
- ABN: 40 690 564 231
- ACN: 690 564 231
- Entity type: Australian Private Company
- ABN status: Active from September 1, 2025
- GST: Registered from September 1, 2025
- Main business location: VIC 3106

Provided by the project brief:

- Email: info@strayabuilding.com.au
- Phone: 0410 451 119
- Address: 129 Greensborough Rd, Macleod VIC 3085
- Business type: Commercial and residential builder

## Folder Structure

```text
/
  index.html
  about.html
  contact.html
  README.md
  assets/
    css/
      style.css
    js/
      main.js
    images/
      logo/
        straya-building-logo.jpeg
      stock/
        residential-renovation.jpg
        commercial-builder.jpg
        construction-detail.jpg
      local/
```

## Local Use

Open `index.html` directly in a browser. The site uses relative links, so it works from the file system, GitHub, or Hostinger `public_html`.

## Upload To GitHub

1. Create a new GitHub repository.
2. Upload `index.html`, `about.html`, `contact.html`, `README.md`, and the full `assets` folder.
3. Commit the files to the main branch.

Optional command line flow:

```bash
git init
git add .
git commit -m "Add static Straya Building website"
git branch -M main
git remote add origin YOUR_GITHUB_REPOSITORY_URL
git push -u origin main
```

## Deploy To Hostinger

1. Open Hostinger File Manager or connect by FTP/SFTP.
2. Go to the domain's `public_html` folder.
3. Upload `index.html`, `about.html`, `contact.html`, `README.md`, and the full `assets` folder into `public_html`.
4. Make sure `index.html` is directly inside `public_html`, not inside another nested folder.
5. Visit the domain and check the Home, About Us, Contact Us, phone, email, and Google Maps links.

## Photo Credits

No external images are hotlinked. All website images are saved locally under `assets/images/`.

- `assets/images/logo/straya-building-logo.jpeg` - supplied in the project `logo/` folder.
- `assets/images/stock/residential-renovation.jpg` - Pexels photo by Brett Jordan: https://www.pexels.com/photo/residential-home-construction-and-renovation-28885519/
- `assets/images/stock/commercial-builder.jpg` - Pexels photo by CK Seng: https://www.pexels.com/photo/urban-construction-site-with-high-rise-building-32710597/
- `assets/images/stock/construction-detail.jpg` - Pexels photo by This Viktọ: https://www.pexels.com/photo/men-working-on-a-construction-site-while-wearing-hard-hats-10202856/

The files in `Photoes/` were reviewed as design references only. They appear to be phone screenshots of search/image results with visible interface overlays and third-party sources, so they were not used as website content.

## Contact Form Note

The contact form is static and uses `mailto:info@strayabuilding.com.au`. This opens the visitor's email application. For direct website submissions, connect a backend endpoint or form service later, such as Formspree, Netlify Forms, Basin, or a Hostinger-supported form handler.

## Missing Information Or Assumptions

- Builder licence details were not visible in the supplied files and were not invented.
- Insurance, project portfolio, staff profiles, testimonials, awards, and years-in-business claims were not supplied and were not invented.
- The address was supplied in the brief; the ABN image only showed main business location as `VIC 3106`.
- The visual design uses the logo's black and gold identity with white, charcoal, and warm neutral supporting colours.
