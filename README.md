# ExploreEase Travel Website

This folder contains the completed website files for the F3T2 12 Computing: Authoring a Website assignment.

## Files
- `index.html` - Home page
- `destinations.html` - Destinations page
- `packages.html` - Packages page with comparison table
- `gallery.html` - Travel gallery page
- `contact.html` - Contact and enquiry form page
- `css/style.css` - Shared stylesheet
- `js/script.js` - Navigation and form validation script
- `images/` - Original SVG images created for the website

## Local preview with Python
Run this command inside the folder:

```bash
python -m http.server 8000
```

Then open `http://localhost:8000` in your browser.

## Deployment
Upload all files to a GitHub repository and enable GitHub Pages from the repository settings.

## Visual design refresh ("Golden Hour")
The site keeps the same five pages, structure and accessibility features, with an upgraded look and feel:
- **Identity:** a dusk-coastal "golden hour" palette (deep ocean navy, teal sea, warm sand, sunset coral) with a setting-sun motif carried across pages.
- **Typography:** Fraunces (display serif) paired with Plus Jakarta Sans (body), loaded from Google Fonts with system fallbacks.
- **Hero:** an atmospheric gradient sky with a soft glowing sun, a tilted "postcard" illustration and a small trust strip.
- **Components:** glass header, gradient icon tiles, hover-lift destination cards, a restyled comparison table, a gallery with a click-to-zoom lightbox, and a redesigned enquiry form.
- **Motion:** gentle scroll-reveal and hover micro-interactions that respect `prefers-reduced-motion`, and that degrade gracefully if JavaScript is unavailable.
- **Illustrations:** the seven SVG scenes were redrawn as layered golden-hour artwork (no external image dependencies).

The site remains fully static — no build step or dependencies beyond the optional web font.
