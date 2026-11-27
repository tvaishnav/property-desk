# Property Desk

A static web page for real estate research anywhere in the US. Enter an address and county to get a checklist of pre-filled links for Zillow, Redfin, your local MLS, the county assessor, property tax, US News schools, crime, wildfire, flood, Google Earth and Street View. Properties can be saved to a shortlist (stored in the browser's localStorage).

No build step. Everything lives in `index.html`.

## Run locally

    python3 -m http.server 8000

Then open http://localhost:8000.

## Deploy (GitHub Pages)

1. Push this repo to GitHub.
2. Repo Settings > Pages > Source: **GitHub Actions**. Pushes to `main` deploy automatically at `https://<your-username>.github.io/<repo-name>/`.

## Add a custom domain later

1. Add the domain under Settings > Pages > Custom domain.
2. At your DNS provider, add a CNAME record from your subdomain to `<your-username>.github.io`. For an apex domain, use the A records listed in GitHub's Pages docs.
3. Tick "Enforce HTTPS" once the certificate is issued.

Cloudflare Pages and Netlify also work: point them at the repo with no build command and the root as the publish directory.

## Roadmap

- Pull FEMA flood zone and USFS wildfire risk automatically.
- Geocode addresses and pull county parcel data where counties publish it.
- Optional backend plus a paid data provider (ATTOM, RentCast) for listings, tax and sale history, which covers all states.
