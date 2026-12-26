# Updating Font Awesome

The first lines of `assets/css/font-font-awesome.css` tell which version is
in here. To move to another:

1. Go to https://fontawesome.com/download
2. Download the latest version "Free For Web".
3. Rename `all.css` to `font-font-awesome.css`, move into `assets/css`,
   replace `/webfonts/` with `/fonts/`.
4. Rename `webfonts` to `fonts` and move into `assets`.
5. Bring the list of brands in `layouts/partials/font-awesome/style.html` up
   to date: every class with a `::before` between the `@font-face` of "Font
   Awesome 6 Brands" and the one after it. An icon missing there is rendered
   in the wrong font, and so not at all.
