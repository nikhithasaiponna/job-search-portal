# Job Search Portal

A lightweight, file-based job search portal for tracking tech companies by city.

## What this is
- `companies.js` — the single source of truth; holds all company data structured by city
- `overland_park_companies.html` — the UI; loads `companies.js` directly (no server needed, open as a file in any browser)

## How it works
- Companies are organized under `COMPANIES_DATA.cities` — an array of city objects, each with a list of companies
- Each company has a `name`, `website`, optional `careers_url`, and optional `skip: true` flag
- The UI renders company cards with a "View Jobs" button (green) when `careers_url` is set, or "Jobs URL pending" (grey) when not
- A city tab bar at the top lets you switch between cities; adding a new city just requires appending to the `cities` array in `companies.js`

## Workflow
- To update a careers URL: edit the relevant company entry in `companies.js`
- To add a new city: append a new city object with its companies array to `COMPANIES_DATA.cities` in `companies.js`
- To skip/hide a company: set `"skip": true` on the entry
