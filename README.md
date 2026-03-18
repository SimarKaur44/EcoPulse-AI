# EcoPulse AI 🌍🔥

> Geospatial Heat Intelligence — See the heat. Cut the cost.

[![IGARSS 2026](https://img.shields.io/badge/Research-IGARSS%202026-blue)](https://github.com/SimarKaur44/EcoPulse-AI)
[![AI Summit 2026](https://img.shields.io/badge/Presented%20At-AI%20Summit%202026-orange)](https://github.com/SimarKaur44/EcoPulse-AI)
[![License](https://img.shields.io/badge/License-MIT-green)](LICENSE)

---

## What is EcoPulse AI?

EcoPulse AI is a geospatial heat intelligence platform that uses satellite imagery from **Google Earth Engine** to analyse Land Surface Temperature (LST) and vegetation cover for any location on Earth.

Draw a region of interest → get a thermal heatmap → receive an AI-generated report estimating energy cost impact and green cover scores.

---

## Features

- **Global Search** — Find and analyse any location worldwide
- **Interactive ROI Selection** — Draw custom regions of interest on the map
- **LST Heatmap Generation** — Land Surface Temperature visualisation from satellite data
- **Thermal Zone Analysis** — Identifies hottest and coolest zones, computes temperature differential
- **AI Report Engine** — Estimates electricity cost wasted on cooling heat-stressed zones
- **NDVI Score** — Vegetation health index for the selected region
- **LEED-aligned Green Cover Score** — Benchmarks urban greenery against sustainability standards

---

## Tech Stack

| Layer | Technology |
|---|---|
| Satellite Data | Google Earth Engine (GEE) |
| Backend | Python |
| Frontend | HTML / CSS / JavaScript |
| AI Report | Gemini / OpenAI API |
| Deployment | GitHub Pages / GEE App |

---

## How It Works

```
User selects location
        ↓
GEE fetches Landsat/MODIS LST data
        ↓
Heatmap rendered on interactive map
        ↓
Hottest / coolest zones identified
        ↓
AI report: temp diff → energy cost estimate → NDVI + LEED score
```

---

## Getting Started

```bash
# Clone the repo
git clone https://github.com/SimarKaur44/EcoPulse-AI.git
cd EcoPulse-AI

# Install dependencies
pip install -r requirements.txt

# Set up Google Earth Engine authentication
earthengine authenticate

# Run the app
python app.py
```

---

## Research & Recognition

- **IGARSS 2026** — Abstract accepted; research chapter in Wiley volume (Remote Sensing & AI)
- **AI Summit 2026** — Live presentation at Bharat Mandapam, New Delhi; attracted investor interest
- **IILM Ideathon** — 1st place, Open Innovation track

---

## Use Cases

- **Universities & Campuses** — Identify heat zones driving electricity overconsumption
- **Urban Planners** — Prioritise greening interventions in high-LST zones
- **Real Estate & LEED Consultants** — Green cover scoring for certification
- **Smart City Programs** — Ward-level thermal monitoring at scale

---

## Team

**Simarpreet Kaur** — B.Tech, IILM University Greater Noida
Remote Sensing · Geospatial AI · Civic Tech

---

## License

MIT License — free to use, modify, and distribute with attribution.

---

*Built with 🛰️ satellite data and a lot of coffee.*
