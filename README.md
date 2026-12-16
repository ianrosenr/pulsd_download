# pulsd_download

The site https://ianrosenr.github.io/pulsd_download/ (restaurant deals from Pulsd NYC).

- `pulsd_scraper` runs in the homelab. It writes `index.html`, `brunch.html` and `listings.html` to the public bucket `pulsd-pages-k7q2`.
- `.github/workflows/publish.yml` gets the pages each day at 10:30 UTC and publishes them with the `.csv` files of this repo.
- To publish at once, start the workflow `publish` by hand.
