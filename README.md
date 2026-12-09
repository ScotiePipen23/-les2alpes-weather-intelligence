# Les 2 Alpes Weather Intelligence

A simple, Spanish-language mountain forecast dashboard for Les Deux Alpes. Hosted as a static website with GitHub Pages.

## V2 dashboard

The dashboard is intentionally kept focused on four sections:

1. **Snowfall timeline:** 3-hour snowfall bars for the next 72 hours, with an elevation selector.
2. **Elevation heatmap:** 6-hour snowfall windows for the base (1,650m), middle mountain (2,600m) and upper mountain (3,500m).
3. **Model agreement:** side-by-side 72-hour snowfall totals from the available model feeds, with a median summary and min/max spread.
4. **Rider reports:** external links to community observations from Skipass LIVE, Skiinfo and OnTheSnow. Rider reports remain separate from the numerical forecast.

## Forecast data

The frontend requests hourly data from the Open-Meteo Forecast API for three representative elevations. It attempts these model feeds:

- Météo-France Seamless
- ECMWF IFS 0.25°
- ICON Seamless

Unavailable model feeds are skipped. If all selected model requests fail at an elevation, the app requests Open-Meteo Best Match for that elevation.

The dashboard calculates the median snowfall across the available model feeds for each time window. It also displays the minimum-to-maximum spread. This is a simple comparison summary, not a calibrated probability forecast or a statistically validated weighted blend. The feeds may differ in resolution, update time and underlying modelling approach.

## Community reports

The rider-report section links to:
- [Skipass LIVE](https://www.skipass.com/live/les-deux-alpes/)
- [Skiinfo – Les 2 Alpes](https://es.skiinfo.com/alpes-septentrionales/les-2-alpes/ski-report-reviews)
- [OnTheSnow – Les 2 Alpes](https://www.onthesnow.co.uk/northern-alps/les-2-alpes/ski-report-reviews)

These are external pages. The app does not scrape, store or republish user comments. Check the date of the actual outing and the piste/sector described. Skiinfo and OnTheSnow may display overlapping or syndicated reports, so they should not automatically be treated as independent observations.

## Publish with GitHub Pages

1. Open this repository → **Settings** → **Pages**.
2. Under **Build and deployment**, choose **Deploy from a branch**.
3. Choose branch **main** and folder **/(root)**, then **Save**.
4. GitHub displays the published website URL in the Pages section.

Expected URL: https://scotiepipen23.github.io/-les2alpes-weather-intelligence/

Commits to `main` automatically trigger deployment. It may take a short time for each update to appear.

## Local preview

Run `python3 -m http.server 8080` from the repository folder and open http://localhost:8080.

## Updating

For small changes, edit `index.html` in GitHub and commit to `main`. GitHub Pages republishes the site automatically.

## Security and privacy

- The repository and website are intentionally public.
- The frontend calls the public Open-Meteo endpoint directly; no API key or backend secret is used.
- Do not commit passwords, tokens, private keys or personal information.
- Rider reports are opened on their original third-party websites. This MVP does not copy user content into the dashboard.

## Limitations and safety

- Forecast model output is not an on-mountain observation.
- The median across available feeds is a simple consensus summary, not a validated probability or weighted forecast.
- Snowfall estimates can vary with model resolution, update cycle, or snow-to-water conversion and local terrain effects.
- The 1,650m / 2,600m / 3,500m points are representative elevation bands, not piste-level forecasts.
- Rider reports are subjective and may be stale or refer to one particular sector.
- Webcam, resort snow report, Windy and Snow-Forecast links are manual cross-checks; webcam images are not analysed automatically.
- This is not an avalanche forecast, road report or lift-status feed. Check official safety bulletins, local conditions and resort operations information.

## Attribution and API terms

Weather data is provided via [Open-Meteo](https://open-meteo.com/). Attribution is required. API access and free-use limits are subject to the current [Open-Meteo terms](https://open-meteo.com/en/terms). Check the current terms before commercial use or high-volume requests.
