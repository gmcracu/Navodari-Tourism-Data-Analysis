# Statistical Analysis: Tourism and Built-Up Dynamics in Năvodari (2000–2025)

Supplementary materials for the article on spatial transformation of Năvodari.

## Contents

| File/Folder | Description |
|-------------|-------------|
| `navodari_analysis.ipynb` | Jupyter notebook with complete analysis |
| `navodari_analysis.py` | Python script version |
| `figures/` | All generated figures (300 DPI) |
| `tables/` | All statistical tables (CSV) |
| `requirements.txt` | Python dependencies |

## Key Results

| Indicator | Value |
|-----------|-------|
| Arrivals ↔ Built Volume (N=6) | r = 0.710 |
| Structures ↔ Built Surface (N=6) | r = 0.859* |
| Peak Tourism → Construction | r = 0.713 (lag -1) |
| Peak Construction → Tourism | r = 0.949 (lag +5) |
| R² Tourism → Construction | 0.472 (N=25) |
| R² Construction → Tourism | 0.877 (N=21) |

* p < 0.05; ** p < 0.01; *** p < 0.001

## How to Run

### Google Colab (easiest)
1. Upload `navodari_analysis.ipynb` to [Colab](https://colab.research.google.com/)
2. Run all cells

### Local
```bash
pip install -r requirements.txt
python navodari_analysis.py
