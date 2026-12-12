# marinersguide-navwarn

[![On GitHub's Eye View](https://img.shields.io/badge/on-GitHub's_Eye_View-39d0ff)](https://johnnythetank.github.io/githubs-eye-view/#layers=coastal-navigation-warnings)

Navigational warning data feed for **Mariner's Guide PH**.

A GitHub Action runs `scripts/navwarn.mjs` every 3 hours, collects the NAVAREA
and coastal navigational warnings, and commits the result to `navwarn/`.
GitHub Pages serves it so the app can download only the areas near a route.

- `navwarn/index.json` — list of areas with counts, file names and bounding boxes
- `navwarn/<area>.json` — warnings in force for one area
- `navwarn/tr-cache.json` — English translation cache for non-Latin warnings

Source: [SeaLagom](https://www.sealagom.com), which collects the broadcasts of
the NAVAREA coordinators and the coastal authorities. NAVTEX / SafetyNET
broadcasts and official charts remain the authority.

This repository is data only — the app itself lives elsewhere.
