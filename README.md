# Korekce responzivity - Hladík SOČ 2026

Competition submission for SOČ 2026 - Responsivity Correction Analysis

## Files Included

### Main Analysis Notebook
- `fast and cameras responsivity normalisation and comparison.ipynb` - Main Jupyter notebook containing the complete analysis

### Data Files
- `camera_responsivity_red_channel.csv` - Red channel camera responsivity correction data
- `camera_responsivity_green_channel.csv` - Green channel camera responsivity correction data
- `camera_responsivity_blue_channel.csv` - Blue channel camera responsivity correction data
- `mini wawelenghts fast spec responsivity.txt` - Fast spectrometer responsivity data (all responsivities for mini spectrometer wavelenghts)

### Code Dependencies
- `golem_data_loader/` - Python module for loading GOLEM tokamak data
  - `golem_data_loader.py` - Main loader module
  - `golem_data_loader.pyi` - Type hints
  - `__init__.py` - Package initialization
  - `data/ilx511b_spectral_sensitivity.csv` - Additional spectral sensitivity data
  - Documentation: `README.md`, `QUICKSTART.md`

## Analysis Overview

This submission performs responsivity correction and temporal comparison of fast spectrometry and fast camera diagnostics from the GOLEM tokamak. The analysis includes:

1. **Data Loading**: Fast spectrometry (WHOLE spectrum) and fast camera data (radial/vertical)
2. **Responsivity Correction**: Application of LCS×CRS and LCC×CRC correction factors
3. **Temporal Comparison**: Normalized comparison of corrected signals across diagnostics
4. **Visualization**: Multiple plot types showing raw vs corrected data

## Usage

1. Ensure Python 3.x with required packages: numpy, matplotlib, golem_data_loader
2. Open the Jupyter notebook
3. Modify `SHOT_TO_ANALYZE` variable for desired shot number
4. Set `CAMERA_CHANNEL` to 'red', 'green', or 'blue'
5. Run all cells to generate analysis

## Key Functions

- `load_all_data()` - Loads spectrometry and camera data
- `plot_whole_lcs_crs_comparison()` - Raw vs corrected comparison plots
- `plot_raw_vs_corrected_comparison()` - Unified comparison plot
- `plot_mini_spectrometer_segments()` - Mini spectrometer analysis

## Author
Štěpán Hladík
SOČ 2026 Submission
