# Palate Pilot

A React restaurant browser with a search field, filter chips, and restaurant cards.

## Preview

[![Palate Pilot showing sample restaurant cards and filters](screenshots/preview.jpg)](screenshots/preview.jpg)

The screenshot uses sample restaurant data and a local food image. Live results depend on the external listing service.

## Run locally

Run `npm ci` and `npm start`, then open the address printed by Parcel.

The entry point is `src/App.js`. The restaurant list and filters live in `src/components/CardContainer.js`, and the service URLs are in `src/util/constants.js`.
