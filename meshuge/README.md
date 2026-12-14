# meshuge
Meshing Underground Geological Entities - BP Matyska

## Setup and build

Requires Python 3.11 or newer, internet access for package installation, and the prepared `data/` directory. From the repository root:

```bash
./setup_venv.sh
PYTHONPATH=src .venv/bin/python -m hlavo.deep_model.build_modflow_grid \
  --config src/config.yaml --workspace output
```

The build reads `data/uhelna_all.qgs` and its referenced GIS files. It writes `output/model_with_mine/grid_materials.npz`, `material_parameters.npz`, MODFLOW 6 input files, and `surfaces.vtm` with companion files in `surfaces/`. Open the VTM file in ParaView to inspect the raster surfaces. Generating inputs does not require the MODFLOW executable; running a simulation does.

## Working with surfaces

`src/hlavo/deep_model/qgis_reader.py` contains `ModelInputs.from_source`, which provides the boundary, grid and processed raster layers. Each raster has a masked `z_field`, local extent, pixel size, and source information. The raster samples are resampled and clipped before export; they are suitable starting data for surface approximation. The grid NPZ contains discretized material IDs rather than individual geological surface arrays. XY coordinates are local to the boundary origin; elevation remains in the source vertical coordinates.

The EPSG:5514 GeoTIFF warning may appear during loading. The correct choice between GeoTIFF CRS keys and official EPSG parameters needs verification before overriding GDAL settings.

This code is a focused extraction from HLAVO, not the complete HLAVO application.
