# defakon.se

The website for Defakon Renting AB: two plain HTML pages and a stylesheet. There is nothing to build or update.

- `index.html` is the home page and `prensio/index.html` the Prensio page. The menu and footer are in both, so change them in both.
- `style.css` holds the styling, `img/` the photos and `fonts/` the fonts.
- To preview, run `python3 -m http.server` here and open http://localhost:8000.

## Publishing

Every change on `main` is published as it is by `.github/workflows/publish.yml`. Under Settings > Pages, the source must be GitHub Actions.

When the site moves to defakon.se, remove the `noindex` line from both pages. The domain's DNS is managed in Microsoft 365: change only the website records and leave every email record as it is.

This repository is public. Don't put anything private in it.
