# KayseriNobetciEczaneler

A lightweight web page that lists the on-duty (nobetci) pharmacies in Kayseri, Turkey.

## Overview

The page loads the current list of on-duty pharmacies from the Kayseri municipality open-data API and shows them as cards with name, address, phone number and duty type. It was built with plain HTML and JavaScript and was also packaged as a mobile app; this repository contains the web page and the privacy policy text used for it.

## Features

- Loads the pharmacy list from the Kayseri municipality open-data API (through a public CORS proxy).
- Card layout with name, address, a tap-to-call phone link and the duty type.
- Live search box that filters pharmacies by name.
- Tapping a card opens Google Maps directions to the pharmacy.
- Shows today's date and a loading screen while data is fetched.

## Tech stack

- HTML, JavaScript (`fetch`, async/await)
- Bootstrap 5 and Google Fonts (Poppins), loaded from CDNs
- Kayseri municipality open-data API, Google Maps links

## Getting started

1. Clone the repository.
2. Open `index.html` in a browser (an internet connection is required).
3. If the list does not load, the public proxy or the API endpoint used in `index.html` may have changed; update the URL in `fetchEczaneler()`.

## Project structure

```
index.html   Page markup, styles and application script
privacy      Privacy policy text (HTML fragment)
```

## Notes

This is an early project from 2023, kept here for reference.
