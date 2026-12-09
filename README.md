# Les 2 Alpes Weather Intelligence

Spanish-language, mobile-first weather dashboard for Les Deux Alpes. Static website hosted with GitHub Pages.

## Features
- Open-Meteo hourly forecasts at 1,650m, 2,600m and 3,500m.
- Attempts Météo-France, ECMWF and ICON model series; unavailable responses are skipped and Best Match is used if all model requests fail.
- 72-hour forecast in morning / midday / night periods and seven-day snowfall outlook.
- Approximate snowline interpolation and a heuristic powder-day score.
- Links to official resort webcams, snow report, Snow-Forecast and Windy for manual cross-checking.

## Publish with GitHub Pages
1. Open this repository → **Settings** → **Pages**.
2. Under **Build and deployment**, choose **Deploy from a branch**.
3. Choose branch **main** and folder **/(root)**, then **Save**.
4. GitHub will display the published website URL in the Pages section.

Expected URL: https://scotiepipen23.github.io/-les2alpes-weather-intelligence/

Commits to `main` automatically trigger deployment. It may take a short time for each update to appear.

## Local preview
Run `python3 -m http.server 8080` from the repository folder and open http://localhost:8080.

## Editing
For small changes, edit `index.html` in GitHub and commit to `main`. For larger changes, create a branch, test locally, then merge into `main`.

## Security
The repository and site are intentionally public. The frontend calls the public Open-Meteo endpoint directly; no API key or backend secret is used. Never commit passwords, tokens or private keys.

## Data quality and limitations
- Weather data is forecast model output, not on-mountain observations.
- Model endpoints may change or be unavailable; Best Match fallback is included.
- Snowline is interpolated from temperature and is not a measured rain/snow boundary.
- Powder score is a simple snowfall/wind heuristic, not a guarantee of conditions.
- Webcam and external forecast pages are links for manual validation; no scraping or automated image analysis is performed.
- Not an avalanche forecast, road report or lift-status feed. Check official safety bulletins and resort operations information.
- Open-Meteo attribution is required and free use is subject to its current terms and fair-use limits. Check current terms before commercial use or high-volume requests.

Sources: [Open-Meteo](https://open-meteo.com/en/docs), [Les 2 Alpes webcams](https://www.les2alpes.com/hiver/live/webcams/), [resort snow report](https://www.skipass-2alpes.com/fr/meteo).
