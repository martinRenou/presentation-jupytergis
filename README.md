# JupyterGIS presentation

_JupyterGIS: collaborative, in-browser GIS built on Jupyter_

A tour of [JupyterGIS](https://jupytergis.readthedocs.io) features:

- **Real-time collaborative GIS editing** with
  [jupyter-collaboration](https://github.com/jupyterlab/jupyter-collaboration): shared
  documents, live cursors, follow mode and spatial annotations.
- **Python API**: build and edit maps from a notebook, with the kernel acting as a
  collaborator, and a data-driven symbology grammar.
- **Geo formats**: GeoJSON, Shapefile, GeoParquet, GeoPackage, vector tiles/PMTiles,
  GeoTIFF/COG, GeoZarr, WMS/WMTS and more.
- **QGIS interoperability**: partial import/export of `.qgs`/`.qgz` projects.
- **JupyterLite**: JupyterGIS running entirely in the browser, e.g. on
  [Notebook.link](https://notebook.link).

## How to use this repo

### Slides & website (powered by Quarto)

Use the existing [Pixi](https://pixi.prefix.dev/latest/) tasks to preview the website:

```bash
pixi run preview
```


