# Property Desk

A static web page for real estate research anywhere in the US. Start typing an address and pick it from the typeahead — the county fills in automatically — then get a checklist of pre-filled links for Zillow, Redfin, your local MLS, the county assessor, property tax, US News schools, crime, wildfire, flood, Google Earth and Street View. Properties can be saved to the Shortlist tab (stored in the browser's localStorage).

No build step. Everything lives in `index.html`.

Address suggestions come from [Photon](https://photon.komoot.io/) over [OpenStreetMap](https://www.openstreetmap.org/copyright) data: free, no API key, CORS-enabled, so it works from a static page. Coverage is OSM's, so an address that is missing there simply returns no matches and can still be typed by hand. County names are derived from the OSM record, with the local suffix (County, Parish, Borough) applied per state.

OSM often has a street but not every house on it. When you type a house number and only the street is found, the number you typed is carried onto the match and the row is labelled "Street match" rather than pretending the house was found. If the full query finds nothing, the lookup retries without the house number so a street suggestion still appears.

Once an address is chosen, the page confirms the county against the [US Census Bureau geocoder](https://geocoding.geo.census.gov/). That service sends no CORS headers, but it supports JSONP (`&callback=`), so a `<script>` tag loads it directly — no proxy, no server, no API key. Census wins when it has a match and is marked "US Census verified"; when it has no match for an address (common for newer private campuses) the OpenStreetMap county is kept and no verification claim is made. A county you type yourself is never overwritten. Coordinates from Census are stored with each saved property.

The two lookups are combined in the dropdown: when OpenStreetMap only knows the street and not the house, the Census result is offered as a "US Census" row at the top, which restores the exact house number and the address spelling Census uses. Picking that row skips the second lookup.

Brand marks for Zillow, Redfin, Google Maps, Google Earth and WildfireRisk live in `icons/` and are served locally, so the page makes no third-party requests for them. Sources without a usable public mark use inline SVG glyphs.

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
- Pull county parcel data where counties publish it.
- Optional backend plus a paid data provider (ATTOM, RentCast) for listings, tax and sale history, which covers all states.
