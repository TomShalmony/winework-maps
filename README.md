# WineWork - Wine Region Maps

Interactive wine region maps for Winework's wine education platform.

## Features

- **11 interactive maps**: 8 country-level maps + 3 French sub-region zooms
- **Countries**: France, Italy, Spain, Portugal, Australia, New Zealand, USA, Israel
- **French sub-regions**: Burgundy, Bordeaux, Rhone Valley
- **PNG download** for any map
- **D3.js** powered SVG rendering with educational wine region markers

## Tech Stack

- Pure HTML + CSS + Vanilla JavaScript (single `index.html` file)
- D3.js + TopoJSON for map rendering
- Natural Earth data for country boundaries
- No backend required

## Running Locally

Simply open `index.html` in a browser, or serve it with any static file server:

```bash
npx serve .
```

## Deployment

Hosted on Vercel as a static site — no build step required.
