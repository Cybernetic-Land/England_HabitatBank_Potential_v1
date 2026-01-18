# England Habitat Bank Potential Assessment Tool v1

A Google Earth Engine (GEE) powered interactive mapping tool for assessing **Biodiversity Net Gain (BNG)** habitat creation potential across England. This tool helps identify optimal locations for habitat banking by analyzing environmental constraints, agricultural land classification, and vegetation health trends.

![Python](https://img.shields.io/badge/Python-3.10+-blue.svg)
![GEE](https://img.shields.io/badge/Google%20Earth%20Engine-Enabled-green.svg)
![License](https://img.shields.io/badge/License-MIT-yellow.svg)

## 🌍 Overview

This tool provides a comprehensive analysis framework for:
- **Constraint Mapping**: Identifies protected areas (AONI, SSSI, SAC, SPA, Ancient Woodland, Ramsar, NNR)
- **BNG Opportunity Scoring**: 3-factor model (Location + Soil + Water) for habitat creation potential
- **NDVI Analysis**: Multi-temporal vegetation health assessment with trend analysis
- **Interactive Visualization**: Click-to-inspect hexagon analysis with RGB change detection

## 🚀 Features

### 1. Hexagonal Grid Analysis
- Dynamic H3 hexagon generation based on zoom level
- Click any hexagon to view detailed analysis
- Color-coded BNG potential ratings (Exceptional → Very Low)

### 2. Environmental Constraint Detection
- **Protected Areas**: AONI, SSSI, SAC, SPA
- **Ancient Woodland**: Irreplaceable habitat identification
- **Ramsar Sites**: Wetland protection zones
- **National Nature Reserves**: NNR overlap detection

### 3. BNG Habitat Potential Scoring (0-100%)
| Factor | Points | Weight |
|--------|--------|--------|
| 📍 Location (Network Enhancement Zone) | 1-10 pts | ~55% max |
| 🌱 Soil (Agricultural Land Classification) | 0-5 pts | ~28% max |
| 💧 Water (Chalk River Proximity) | 0-3 pts | ~17% max |

**Formula**: `(Location + Soil + Water) / 18 × 100%`

### 4. NDVI Historical Analysis
- **Multi-year data**: 2019 to present
- **Seasonal analysis**: Summer (Jun-Aug) & Winter (Dec-Feb)
- **Trend detection**: Increasing, Declining, or Stable
- **RGB Change Map**: 
  - Red = 5 years ago
  - Green = 2 years ago  
  - Blue = Current year

## 📋 Requirements

### Python Dependencies
```
earthengine-api
geemap
h3
ipywidgets
ipyleaflet
numpy
```

### Google Earth Engine
- Valid GEE account with project access
- Authenticated Earth Engine session

## 🛠️ Installation

1. **Clone the repository**
```bash
git clone https://github.com/YOUR_USERNAME/England_HabitatBank_Potential_v1.git
cd England_HabitatBank_Potential_v1
```

2. **Create conda environment** (recommended)
```bash
conda create -n habitat_bank python=3.10
conda activate habitat_bank
```

3. **Install dependencies**
```bash
pip install earthengine-api geemap h3 ipywidgets ipyleaflet numpy
```

4. **Authenticate Google Earth Engine**
```bash
earthengine authenticate
```

5. **Configure your GEE project**
Update the project ID in `map.ipynb`:
```python
ee.Initialize(project='your-gee-project-id')
```

## 📁 Project Structure

```
England_HabitatBank_Potential_v1/
├── map.ipynb              # Main interactive notebook
├── README.md              # This file
├── LICENSE                # MIT License
└── requirements.txt       # Python dependencies (optional)
```

## 🎯 Usage

1. **Open Jupyter Notebook**
```bash
jupyter notebook map.ipynb
```

2. **Run the main cell** (Cell 7) to initialize the map

3. **Draw an analysis area**
   - Select the Pentagon ⬠ tool
   - Draw a polygon on the map
   - Wait for analysis to complete

4. **Inspect hexagons**
   - Click any hexagon to view detailed BNG analysis
   - Use the Season dropdown to toggle Summer/Winter NDVI
   - Expand "All Years" for historical data

## 🗺️ Data Sources

| Dataset | Source | Usage |
|---------|--------|-------|
| Protected Areas (AONI) | Natural England | Constraint mapping |
| SSSI | Natural England | Constraint mapping |
| SAC/SPA | Natural England | Constraint mapping |
| Ancient Woodland | Natural England | Constraint mapping |
| National Habitat Networks | Natural England | BNG location scoring |
| Agricultural Land Classification | Natural England | Soil quality scoring |
| Chalk Rivers | Environment Agency | Water bonus scoring |
| Sentinel-2 SR | ESA/Copernicus | NDVI analysis |

## 📊 Interpreting Results

### BNG Potential Ratings

| Rating | Score | Color | Interpretation |
|--------|-------|-------|----------------|
| Exceptional | ≥83% | 🟣 Purple | Prime habitat creation sites |
| Very High | 67-83% | 🔴 Red | Excellent opportunity |
| High | 50-67% | 🟠 Orange | Good potential |
| Moderate | 33-50% | 🟡 Yellow | Fair opportunity |
| Low | 17-33% | 🟢 Green | Limited potential |
| Very Low | 0-17% | 🔵 Blue | Minimal suitability |

### NDVI RGB Change Map

| Color | Meaning |
|-------|---------|
| Red tones | Vegetation decline (was higher 5 years ago) |
| Blue tones | Vegetation increase (healthier now) |
| Green tones | Peak vegetation 2 years ago |
| White | Stable high NDVI |
| Dark | Stable low NDVI |

## ⚠️ Known Issues

- Some datasets (SSSI, SAC, SPA, Ramsar, NNR) have coordinate shift issues in visualization but work correctly for overlap analysis
- Summer 2026 NDVI may show N/A if satellite data is not yet available

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 🤝 Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

## 📧 Contact

For questions or feedback, please open an issue on GitHub.

---

**Disclaimer**: This tool is for preliminary assessment purposes only. Professional ecological surveys should be conducted before any habitat creation projects.
