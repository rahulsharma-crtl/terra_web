# Terra Watch – Change Detection Workbench

A web interface for **Terra Watch: Temporal AI for Land Use Change Detection** (Project Work Phase-II, 22AIM74, Dept. of AIML, New Horizon College of Engineering).

Upload an earlier (T1) and a later (T2) image of the same location. The workbench compares the pair, outlines each changed region, builds a change mask, estimates the changed area in hectares and explains the changes in plain language.

## Features

- T1 / T2 image upload (click or drag and drop)
- Detection parameters from the project: detection threshold, minimum blob size, smoothing, upscale factor, lighting correction
- Views: overlay with numbered regions, side by side, binary change mask, difference heatmap
- Per-region category, description, confidence and area (ha), at 0.5 m per pixel
- Exports: mask PNG, overlay PNG, GeoJSON (pixel coordinates) and a text report

## Project structure

```
index.html        Web interface (single page, no build step)
api/analyze.js    Serverless function that calls the vision model with the server-side key
vercel.json       Function settings (60 s timeout)
```

## Deploying on Vercel

1. Import this repository in Vercel (**Add New → Project**). Framework preset: **Other**. No build command.
2. In **Settings → Environment Variables**, add:
   - `GEMINI_API_KEY`: the API key (required)
   - `GEMINI_MODEL`: optional; defaults to `gemini-2.5-flash`
3. Redeploy so the variables take effect.

The key is read only by `api/analyze.js` on the server and is never sent to the browser.

## Running locally

Run `vercel dev` in the project folder with `GEMINI_API_KEY` set, then open the local URL.
