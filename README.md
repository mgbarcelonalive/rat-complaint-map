# US rat complaint map

Consolidates rodent-related 311 complaints from municipal open-data APIs into one schema and serves them as a filterable, exportable map.

Live: https://ton-automobiles-exciting-mas.trycloudflare.com/rat-map/

## Data
34,534 geolocated complaints. NYC points are exact (dataset erm2-nwe9); Chicago points are ZIP-centroid geocoded and flagged `geocode_accuracy=zip-centroid` so the two accuracy classes never get confused.

`data.json` is the built payload, `index.html` is the whole app, no build step. Serve the directory with any static server.

## Schema
`complaint_date, city, latitude, longitude, complaint_type, source, geocode_accuracy`