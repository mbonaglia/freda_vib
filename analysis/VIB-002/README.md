# VIB-002 analysis scripts (FREDA #1, spot jitter on the detector, 17 Dec 2026)

Copies of the scripts kept next to the data in the shared folder
`MORFEO-OAA/FREDA/FREDA LAB/vibration test/VIB-002/20261217_spot/`. Run them from its `analysis/` folder: they read
`../raw/`. Python with numpy, scipy, pandas, astropy, matplotlib. `rec*.py` need `fredalab` (repo freda-lab).

| Script | What it does |
|---|---|
| `rec.py` | records cubes with the camera setup unchanged |
| `rec_offon.py` | **sends camera commands**: AVR off, 3 cubes, AVR on, 3 cubes; needs the operator's approval each time. Local paths inside |
| `spot_jitter.py` | centroid per frame (`*_centroid.csv`); blank frames interpolated |
| `final.py` | first AVR-on series: frame rate check, line rms, noise |
| `compare.py` | AVR off vs on, spot and case accelerometer (`compare_*.csv`, `compare.png`) |
| `airy.py` | radial profile and Airy fit of the mean spot |
| `accel.py`, `mono.py` | case readings before the cubes; bench reading after them |
| `page_data.py` | data for the report page |

The frame rate must be measured on the data: the cubes are sampled at about 1000 fps, the telemetry says 1737.85.
