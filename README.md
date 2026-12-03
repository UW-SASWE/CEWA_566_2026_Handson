# SWOT Hands-On Sessions (CEWA 566, 2026)

Hands-on notebooks for working with satellite water-level data from the SWOT mission, built
around real reservoirs, real irrigation canals and real ground gauges. Everything runs in
**Google Colab**: a Google account is enough, and each notebook downloads the data it needs.

> Satellites now measure water levels everywhere. These sessions are about learning when to
> believe them.

## Notebooks

Run them in order. Each one can also be opened on its own.

| Notebook | Session | What you do | Open |
|---|---|---|---|
| `00_setup_and_data.ipynb` | before Session 1 (5 min) | Check the environment and download the course data | [Open in Colab](https://colab.research.google.com/github/UW-SASWE/CEWA_566_2026_Handson/blob/main/00_setup_and_data.ipynb) |
| `01_hydrocron_and_insitu.ipynb` | 1 | SWOT reservoir levels from NASA Hydrocron compared with USGS gauges | [Open in Colab](https://colab.research.google.com/github/UW-SASWE/CEWA_566_2026_Handson/blob/main/01_hydrocron_and_insitu.ipynb) |
| `02_canal_intro_and_pixc_extraction.ipynb` | 2 | From a global canal map to a canal water-level record built from raw SWOT pixels | [Open in Colab](https://colab.research.google.com/github/UW-SASWE/CEWA_566_2026_Handson/blob/main/02_canal_intro_and_pixc_extraction.ipynb) |
| `03_terrain_and_gravity.ipynb` | 3 | Terrain, gravity-fed canals, the confidence score, and the full pipeline on a canal of your choice anywhere in the world | [Open in Colab](https://colab.research.google.com/github/UW-SASWE/CEWA_566_2026_Handson/blob/main/03_terrain_and_gravity.ipynb) |
| `04_how_good_is_swot.ipynb` | 4 | How good is SWOT on lakes, rivers and canals, and how a lake, river and canal move together as one system | [Open in Colab](https://colab.research.google.com/github/UW-SASWE/CEWA_566_2026_Handson/blob/main/04_how_good_is_swot.ipynb) |
| `appendix_python_reference.ipynb` | optional | A tour of the Python used in the sessions | [Open in Colab](https://colab.research.google.com/github/UW-SASWE/CEWA_566_2026_Handson/blob/main/appendix_python_reference.ipynb) |

`docs/` has a cell-by-cell description of the code in Sessions 1 to 3.

## Before Session 3

Session 3 downloads SWOT pixel data live, which needs a free NASA Earthdata account:
<https://urs.earthdata.nasa.gov/users/new>. The notebook asks for the login when it runs;
nothing is stored in the notebook.

## Data

- `data/` and release [v1](https://github.com/UW-SASWE/CEWA_566_2026_Handson/releases/tag/v1):
  course data (`swot_course_data.zip`, `swot_course_session3.zip`, `swot_course_session4.zip`) and one GRAIN canal file per
  country (`<country>_GRAIN_v_1_1_agricultural.parquet`). The notebooks download what they need.

Sources (all public):

- SWOT lake and river products via NASA PO.DAAC **Hydrocron**
- SWOT **Pixel Cloud** (`SWOT_L2_HR_PIXC_2.0`) via NASA Earthdata
- **USGS NWIS** gauge records
- **SWOT River Database (SWORD) v17b**, Zenodo record [15299138](https://zenodo.org/records/15299138)
- **NAIP** aerial imagery (USDA) and **NLCD 2021** land cover (MRLC)
- **GRAIN v1.1** global irrigation canal inventory, Zenodo record
  [23067127](https://zenodo.org/records/23067127), CC-BY-4.0
  (explore it in the [GRAIN Visualizer](https://uw-saswe.github.io/GRAIN-Visualizer/))
- **Copernicus GLO-30** DEM (AWS open data) and **USGS 3DEP** lidar
- Published canal confidence scores, *Geophysical Research Letters* (2026),
  doi:[10.1029/2026GL124090](https://doi.org/10.1029/2026GL124090)

## License

Code in this repository is released under the MIT License (see `LICENSE`). Data keep the
licenses of their original sources listed above.
