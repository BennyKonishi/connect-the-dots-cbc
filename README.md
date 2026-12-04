# Connect the Dots: Student Journalists' Open Letter to the CBC

Campaign site for the national open letter from Canadian student newspapers asking CBC News to connect extreme weather to fossil fuel-driven climate change.

Organized by Esme Finley, Vivienne Ponsford and Benny Konishi (University of Toronto) with Dr. Tara Mahoney (SFU Community-Engaged Research Initiative).

## Updating the dashboard

All campaign numbers, papers, links and dates live in one block near the bottom of `index.html`, under the comment `CAMPAIGN DATA`. Edit that block only:

- `updated`: the "Last updated" date
- `tiles`: headline numbers
- `papers`: one entry per signing paper. `status` is `"Published"`, `"Signed"` or `"Coming"`; add `url` once a paper publishes
- `timeline`, `tracker`, `media`, `links`: the other dashboard sections
- `contactEmail`: shows a sign-up email in the footer when filled in
- `mapKey`: your free CARTO basemap key (carto.com/basemaps/apikey); the map tiles will not load without it

## Files

- `index.html`: the whole page
- `img/`: story and link images
- `vendor/leaflet/`: map library (Leaflet 1.9.4, BSD-2-Clause)

Map tiles © OpenStreetMap contributors © CARTO.
