# AENFT

A responsive NFT minting and collection landing page built with HTML, CSS, Bootstrap, JavaScript, and SCSS.

## Pages

- `index.html` - Default NFT landing page
- `index-2.html` - Alternative landing page layout
- `index-3.html` - Landing page with an additional news section
- `blog.html` - Blog listing page
- `blog-details.html` - Individual blog post layout

## Features

- Responsive desktop and mobile layouts
- Light and dark theme toggle
- Sticky navigation and smooth section scrolling
- NFT minting, roadmap, team, FAQ, and contact sections
- Wallet connection modal
- Counters, sliders, accordions, hover effects, and animations
- Prebuilt blog and blog-detail pages

## Technology

- HTML5
- CSS3 and SCSS
- Bootstrap 5
- JavaScript and jQuery
- Slick slider
- WOW.js
- jQuery counter

## Getting Started

This is a static project with no build step or package installation required.

1. Clone or download the project.
2. Open `index.html` directly in a browser, or start a local server:

```bash
python -m http.server 8000
```

3. Visit `http://localhost:8000`.

## Project Structure

```text
Aenft/
├── index.html
├── index-2.html
├── index-3.html
├── blog.html
├── blog-details.html
└── assets/
    ├── css/      # Compiled stylesheets
    ├── img/      # Images and SVG assets
    ├── js/       # JavaScript and plugins
    └── sass/     # SCSS source files
```

## Customization

- Update page content and links in the HTML files.
- Edit compiled styles in `assets/css/style.css`.
- Edit SCSS source files in `assets/sass/` when recompiling styles.
- Replace images in `assets/img/`.
- Customize behavior in `assets/js/main.js`.
- Replace `#` link placeholders with real URLs before deployment.

## Notes

The included wallet, minting, waitlist, and social controls are presentation elements. Blockchain transactions, wallet-provider connections, and form/backend integrations are not implemented in this template.


