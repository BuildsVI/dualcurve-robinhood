# DualCurve — protocol site

Static site. No build step, no dependencies to install.

```
index.html    the whole app (all 8 screens)
support.js    runtime it loads
_ds/          Modernist design-system stylesheet + bundle
vercel.json   caching headers
```

## Run locally

Open `index.html` in a browser, or serve the folder:

```bash
python3 -m http.server 8000
```

## Deploy

Push this folder to a GitHub repo, then import the repo on Vercel.
Framework preset: **Other**. Build command: none. Output directory: `./`


