# data/

This folder is intentionally empty in the repository. Raw detector data are **not** committed (see `.gitignore`).

## What goes here

When you run `Gravitational_Wave_Signal_Analysis.ipynb`, it obtains 32 seconds of GW150914 strain data (GPS 1126259446 to 1126259478, sampled at 4096 Hz) for each LIGO detector, trying in order:

1. **GWOSC directly** through `gwpy.timeseries.TimeSeries.fetch_open_data`. GWpy caches these downloads in its own cache directory (by default under `~/.astropy/cache`), not in this folder.
2. **A local file in this folder**, if present.
3. **The official GWOSC tutorial files**, downloaded into this folder:
   - `H-H1_LOSC_4_V2-1126259446-32.hdf5` (LIGO Hanford, about 1.0 MB)
   - `L-L1_LOSC_4_V2-1126259446-32.hdf5` (LIGO Livingston, about 1.0 MB)

   Source: https://github.com/losc-tutorial/LOSC_Event_tutorial (GWOSC's GW150914 tutorial repository).

## Manual download (only if automatic retrieval fails)

Download the 32-s, 4 kHz HDF5 files for H1 and L1 from the GW150914 event page,
https://gwosc.org/eventapi/html/GWTC-1-confident/GW150914/ ,
and place them here. If the file names differ from the two above, either rename them or edit `TUTORIAL_FILES` in Section 2.3 of the notebook.

## File format

GWOSC HDF5 files contain the strain time series (`strain/Strain`), its start time and sample spacing, and data-quality and injection bitmasks. The notebook reads them with `TimeSeries.read(path, format="hdf5.gwosc")`.

Data use: GWOSC data are released under the Creative Commons Attribution 4.0 International licence. Please keep the acknowledgement in `references/references.md` when reusing them.
