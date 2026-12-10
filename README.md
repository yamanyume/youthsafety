# Developmentally Safe AI for Youth: Workshop Series

Source for the workshop series website. Plain HTML and CSS with no build step: edit a file, push, and GitHub Pages serves it.

## Layout

```
index.html                  Home page: intro, workshop cards, listserv, team bios
assets/
  css/style.css             One stylesheet for every page
  img/organizers/           Organizer photos
  img/themes/               City artwork for workshop heroes (<city>-pattern.svg, <city>-skyline.svg)
workshops/
  chi2026/                  CHI 2026, Barcelona (index.html, writeup.html, writeup.pdf)
  assets2026/               ASSETS 2026, Vila Nova de Gaia
  2026_assets/              Redirect to assets2026/ (old URL, keep it so published links still work)
  chi2027/                  CHI 2027, Pittsburgh
```

Workshop folders are named `<venue><year>` in lowercase. Each workshop page's URL is `workshops/<folder>/index.html`, and that URL tends to end up in proposals and CFP emails, so don't rename a folder once it's been shared. If you have to, leave a redirect page at the old path the way `2026_assets/` does.

## Adding a workshop

1. Copy `workshops/chi2027/` to a new folder, e.g. `workshops/chi2028/`.
2. Update the title, hero, dates, call for participation, organizers, contact, and footer.
3. Add a card for it in the `workshop-grid` section of `index.html`.
4. Pick a hero theme (below). Without one, the hero uses the default navy background.

When a workshop's submissions close, follow the CHI 2026 and ASSETS 2026 pages: add a `status-text` line in the hero, a `closed-badge` on the Call for Participation heading, and swap the submit button for the disabled "Submissions Closed" one.

## City themes

Each workshop hero gets a subtle pattern and skyline for its host city:

```html
<header class="hero city-theme theme-pgh">
```

Existing themes are `theme-bcn` (Barcelona), `theme-porto` (Vila Nova de Gaia / Porto), and `theme-pgh` (Pittsburgh). To add a city, copy one of the theme blocks at the end of `style.css`, rename it, and add `<city>-pattern.svg` and `<city>-skyline.svg` to `assets/img/themes/`. Skylines use a 1200×140 viewBox and are cropped to the center on phones, so keep the landmark you most want visible near the middle.

## Organizer photos

Photos go in `assets/img/organizers/`. GitHub Pages treats file names as case-sensitive even though Windows does not, so make sure the `src` in the HTML matches the file name exactly, including capitals and the extension.

## Accessibility

Every page should keep the skip link (`<a href="#main" class="skip-link">`), `<main id="main">`, and alt text on every image. Workshop pages also keep the breadcrumb `<nav aria-label="Breadcrumb">`.
