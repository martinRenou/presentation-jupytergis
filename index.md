---
title: "JupyterGIS"
subtitle: "Collaborative, in-browser GIS built on Jupyter"
authors:
  - name: "Martin Renou"
    orcid: "0009-0002-3422-9156"
    affiliations:
      - "QuantStack"
title-slide-attributes:
  data-background-color: "#0e1f26"
  data-notes: |
    Hello everyone!
format:
  revealjs:
    theme: ["default", "assets/css/theme.scss"]
    css: "assets/css/slides.css"
    include-after-body:
      - "assets/js/videos.html"
      - "assets/js/github-link.html"
    highlight-style: "github"
    code-line-numbers: false
    footer: "[jupytergis.readthedocs.io](https://jupytergis.readthedocs.io) · [github.com/geojupyter/jupytergis](https://github.com/geojupyter/jupytergis)"
    auto-stretch: true
    slide-number: "c/t"
    transition: "none"
    background-transition: "none"
    center: false
---

## About me

:::::: about
::: {}
<dl>
  <dt>Role</dt>
  <dd>Technical Director at <a href="https://quantstack.net">QuantStack</a>, since 2018</dd>
  <dt>Project Jupyter</dt>
  <dd>Software Steering Council, representing Voilà · Jupyter Distinguished Contributor</dd>
  <dt>Co-created</dt>
  <dd>
    <a href="https://github.com/voila-dashboards/voila">Voilà</a>,
    <a href="https://github.com/jupyter-xeus/xeus-python">xeus-python</a>,
    <a href="https://github.com/jupyter-widgets-contrib/ipycanvas">ipycanvas</a>
  </dd>
  <dt>Maintainer</dt>
  <dd>
    <a href="https://github.com/geojupyter/jupytergis">JupyterGIS</a>,
    <a href="https://github.com/jupyterlite">JupyterLite</a>,
    <a href="https://github.com/jupyter-widgets/ipywidgets">ipywidgets</a>,
    <a href="https://github.com/jupyter-widgets/ipyleaflet">ipyleaflet</a>,
    <a href="https://github.com/bqplot/bqplot">bqplot</a>,
    <a href="https://github.com/jupytercad">JupyterCAD</a>,
    <a href="https://conda-forge.org/">conda-forge</a>
  </dd>
  <dt>Currently</dt>
  <dd>Working on <a href="https://github.com/notebook-link">Notebook.link</a> and <a href="https://github.com/geojupyter/jupytergis">JupyterGIS</a></dd>
  <dt>GitHub</dt>
  <dd><a href="https://github.com/martinRenou"><code>martinRenou</code></a></dd>
</dl>
:::
::::::


## QuantStack {.intro-slide}

<img src="assets/images/quantstack.svg" alt="QuantStack" class="nostretch intro-logo intro-logo-wide" />

::: {.lead}
An open-source software company for scientific computing and data science.
:::

<dl class="intro-facts">
  <dt>Founded</dt>
  <dd>2016, in France. A fully distributed team of open-source developers.</dd>
  <dt>Model</dt>
  <dd>Funded by grants and companies to build open-source software, upstream</dd>
  <dt>Contributes to</dt>
  <dd class="intro-sublist">
    <span>Jupyter tools</span>
    <span>
      <a href="https://github.com/jupyterlab/jupyterlab">JupyterLab</a>,
      <a href="https://github.com/jupyter/notebook">Jupyter Notebook</a>,
      <a href="https://github.com/jupyterlite">JupyterLite</a>,
      <a href="https://github.com/voila-dashboards/voila">Voilà</a>,
      <a href="https://github.com/jupyter-widgets">jupyter-widgets</a>,
      <a href="https://github.com/jupyterlab/jupyter-collaboration">jupyter-collaboration</a>,
      <a href="https://github.com/jupyterlab/jupyter-ai">Jupyter AI</a>,
      <a href="https://github.com/jupyterlab/jupyter-ai-lite">Jupyter AI Lite</a>
    </span>
    <span>Packaging tools</span>
    <span>
      <a href="https://github.com/conda-forge">conda-forge</a>,
      <a href="https://github.com/mamba-org/mamba">mamba</a>,
      <a href="https://github.com/emscripten-forge">emscripten-forge</a>
    </span>
    <span>Computing tools</span>
    <span>
      <a href="https://github.com/xtensor-stack/xtensor">xtensor</a>,
      <a href="https://github.com/xtensor-stack/xsimd">xsimd</a>,
      <a href="https://github.com/apache/arrow">Apache Arrow</a>
    </span>
  </dd>
  <dt>Geospatial</dt>
  <dd>
    <a href="https://github.com/jupyter-widgets/ipyleaflet">ipyleaflet</a>, and now
    <a href="https://github.com/geojupyter/jupytergis">JupyterGIS</a>
  </dd>
</dl>

:::notes
QuantStack is the company leading JupyterGIS development. Everything we build is open source,
and most of it lands directly in the upstream projects.
:::


## Project Jupyter {.intro-slide}

<img src="assets/images/jupyter.svg" alt="Jupyter" class="nostretch intro-logo" />

::: {.lead}
Open standards and tools for interactive computing, in any language.
:::

<div class="intro-split intro-split-wide">
<dl class="intro-facts">
  <dt>Origins</dt>
  <dd>Grew out of <a href="https://github.com/ipython/ipython">IPython</a> (2001), became <a href="https://github.com/jupyter">Project Jupyter</a> in 2014</dd>
  <dt>Standards</dt>
  <dd>The <a href="https://github.com/jupyter/nbformat">notebook format</a> and the <a href="https://github.com/jupyter/jupyter_client">kernel protocol</a>: Python, R, Julia, C++ and many more</dd>
  <dt>Tools</dt>
  <dd>
    <a href="https://github.com/jupyterlab/jupyterlab">JupyterLab</a>,
    <a href="https://github.com/jupyter/notebook">Jupyter Notebook</a>,
    <a href="https://github.com/jupyterhub/jupyterhub">JupyterHub</a>,
    <a href="https://github.com/jupyterlite">JupyterLite</a>,
    <a href="https://github.com/jupyter-widgets/ipywidgets">ipywidgets</a>
  </dd>
  <dt>Community</dt>
  <dd>Open governance, millions of users, from classrooms to supercomputers</dd>
</dl>
<div>
<video class="intro-screenshot" src="assets/videos/jupyterlab-notebooks.mp4" controls muted loop playsinline data-autoplay></video>

<div class="intro-logo-row">
  <img src="assets/images/jupyterlab.svg" alt="JupyterLab" class="nostretch" />
  <img src="assets/images/jupyterlite.svg" alt="JupyterLite" class="nostretch" />
  <img src="assets/images/voila.svg" alt="Voilà" class="nostretch" />
</div>
</div>
</div>

::: footer
JupyterLab: a finished report next to a notebook in progress
:::

:::notes
Jupyter is an open-source platform for interactive computing: you write code, run it, and
see the results right next to your notes and charts, all in one document in your browser.

The video: on the left, a finished report with tables and charts. On the right, a notebook in
progress: two lines of pandas, run the cell, and a bar chart appears.

Jupyter is the platform JupyterGIS builds on: the document model, collaboration, kernels and
the browser-only JupyterLite distribution all come from the Jupyter ecosystem.
:::


## JupyterGIS: build a map with an AI agent {#jupytergis-ai}

<video class="r-stretch" src="assets/videos/jupytergis-ai.mp4" controls muted loop playsinline data-autoplay></video>

::: footer
From an empty file to a 3D map of Vancouver, one chat message at a time
:::

:::notes
The agent starts from an empty map and adds a satellite basemap, flies to downtown
Vancouver tilted in 3D, and adds land value for each city block. It extrudes and colors
the blocks by value and adds terrain so the mountains rise behind the city. Finally it
takes a screenshot of its own map to check the result.
:::


## JupyterGIS: share their story {#jupytergis}

<video class="r-stretch" src="assets/videos/jupytergis-nepal-flood-specta.mp4" controls muted loop playsinline data-autoplay></video>

::: footer
The 3D Nepal flood story map, by [@arjxn-py](https://notebook.link/@arjxn-py/3d-nepal-flood), presented with Specta on Notebook.link
:::

:::notes
In-browser GIS with real-time collaboration. Built on Jupyter, but usable on its own.
Flagship project of the GeoJupyter community.

The video: a JupyterGIS story map in 3D (MapLibre), satellite imagery draped on terrain.
Scrolling flies through the 26 August 2026 flood: where the slope broke off, the steep
gorge, the valleys with before/after images, the wave down the river, and the barrier
lakes it left.
:::


## A GIS that lives in Jupyter

::: {.lead}
Runs in JupyterLab, Jupyter Notebook and JupyterLite.
:::

::: {.numbered .two-col}
1. Real-time **collaborative** map editing
2. **Many geo formats**, local or remote
3. **QGIS project** import and export
4. **Python and R APIs** to script maps
5. **Live tiles** from Xarray, with Jupyter Tiler
6. **Story maps**: tell a story with your map
7. A new **GPU rendering engine**, with 3D
8. Runs **fully in the browser**
:::

```bash
pip install jupytergis   # or: mamba install -c conda-forge jupytergis
```

:::notes
These eight points are the outline of the talk.
:::


## Who is behind it

<div class="funding-item">
  <p>
    Started from a
    <a href="https://www.esa.int">European Space Agency</a>
    grant: <em>Real-time collaboration and collaborative editing for GIS workflows with
    Jupyter and QGIS.</em>
  </p>
  <img src="assets/images/esa.jpeg" class="funding-logo esa-logo" />
</div>

<div class="funding-item">
  <p>
    Multiple grants from the
    <a href="https://cnes.fr/en">Centre National d'Études Spatiales</a> (CNES).
  </p>
  <img src="assets/images/cnes.png" class="funding-logo cnes-logo" />
</div>

<div class="funding-item">
  <p>
    Development led by <a href="https://quantstack.net">QuantStack</a>, with
    <a href="https://www.simula.no">Simula Research Lab</a> and
    <a href="https://developmentseed.org">Development Seed</a>.
  </p>
  <img src="assets/images/quantstack.svg" alt="QuantStack" class="funding-logo quantstack-logo" />
</div>

<div class="funding-item">
  <p>
    <a href="https://dse.berkeley.edu">Schmidt DSE @ UC Berkeley</a> has a
    <strong>research software engineer</strong> working full-time on JupyterGIS.
  </p>
  <img src="assets/images/schmidt-dse.svg" alt="Schmidt DSE, UC Berkeley" class="funding-logo dse-logo" />
</div>


# <span class="section-number">01</span>Collaborative GIS editing {.section-slide background-color="#0e1f26"}

::: section-sub
Google Docs, for maps.
:::


## One document, many editors

Built on [**jupyter-collaboration**](https://github.com/jupyterlab/jupyter-collaboration):
a `.jGIS` file is a shared [Yjs](https://yjs.dev) document, synced in real time between
everyone who opens it.

:::incremental
- Edit layers, sources and symbology together, without conflicts
- See everyone's **cursor** on the map
- **Follow** a collaborator's viewport
- **Annotate** and comment on map locations
- Python kernels are collaborators too
:::

```bash
pip install jupytergis jupyter-collaboration
```

:::notes
The document model is a CRDT. Every client (browser tab or Python kernel) holds a copy
and syncs updates through the Jupyter server. That's why the Python API is "just another
collaborator".
:::


## Live cursors {#collab-cursors}

<video class="r-stretch" src="assets/videos/jupytergis-collab-cursors.mp4" controls muted loop playsinline data-autoplay></video>

::: footer
JupyterGIS with jupyter-collaboration: Léa on the left, Hugo on the right
:::

:::notes
Two JupyterLab windows on the same france.jGIS document. Each person sees the other's
pointer live, with a name tag in their color.
:::


## Follow mode {#collab-follow}

<video class="r-stretch" src="assets/videos/jupytergis-collab-follow.mp4" controls muted loop playsinline data-autoplay></video>

::: footer
JupyterGIS with jupyter-collaboration: Léa on the left, Hugo on the right
:::

:::notes
Léa clicks Hugo's avatar in the map toolbar: her map gets his color as a border and tracks
his viewport, all the way to Mont Blanc, where the hiking trails appear. She clicks again
to stop following.
:::


## Concurrent edits {#collab-edit}

<video class="r-stretch" src="assets/videos/jupytergis-collab-edit.mp4" controls muted loop playsinline data-autoplay></video>

::: footer
JupyterGIS with jupyter-collaboration: Léa on the left, Hugo on the right
:::

:::notes
Hugo opens Edit Symbology on the regions layer and switches the color map from cool to
hot. Léa's map and legend update at the same moment: the document is a shared CRDT.
:::


## Annotations {#collab-annotate}

<video class="r-stretch" src="assets/videos/jupytergis-collab-annotate.mp4" controls muted loop playsinline data-autoplay></video>

::: footer
JupyterGIS with jupyter-collaboration: Léa on the left, Hugo on the right
:::

:::notes
Léa right-clicks Mont Blanc, Add Annotation: "Tour du Mont Blanc this summer?". It shows
up on Hugo's map, he replies "Yes! Let's book the huts." and Léa sees the reply in her
popup.
:::


# <span class="section-number">02</span>Geo formats {.section-slide background-color="#0e1f26"}

::: section-sub
Vector and raster, local files or remote URLs, rendered in the browser.
:::


## Supported formats

::::::::columns
:::::{.column width=50%}
### Vector

- GeoJSON
- Shapefile
- GeoParquet
- GeoPackage
- Vector tiles (MVT, PMTiles)
:::::

:::::{.column width=50%}
### Raster

- XYZ tiles, WMS, WMTS
- GeoTIFF and Cloud-Optimized GeoTIFF
- GeoPackage rasters
- GeoZarr
- Images, hillshade, terrain
:::::
::::::::

:::fragment
Plus **STAC** catalog search and **OpenEO** process graphs.
:::

:::notes
Rendering is done client-side with OpenLayers. COGs are streamed by range requests,
so you only fetch what's on screen.
:::


## GeoJSON: load and style vector data

<video class="r-stretch" src="assets/videos/jupytergis.mp4" controls muted loop playsinline data-autoplay></video>

::: footer
Running in JupyterLite, on Notebook.link
:::

:::notes
- Dark basemap from the Layer Browser
- USGS live earthquake feed (past month, M4.5+) as a GeoJSON layer, straight from its URL
- Symbology editor: color ramp + radius by magnitude
- Fly to the strongest quake, identify tool shows its attributes
:::


## Cloud-optimized GeoTIFF

<video class="r-stretch" src="assets/videos/jupytergis-geotiff.mp4" controls muted loop playsinline data-autoplay></video>

::: footer
Running in JupyterLite, on Notebook.link
:::

:::notes
- Copernicus 30 m elevation of the Swiss Alps, a COG read with range requests
  (through Notebook.link's CORS proxy)
- Plain white at first: raw elevation values
- "hot" color map in the symbology editor, then zoom on the peaks
:::


# <span class="section-number">03</span>QGIS interoperability {.section-slide background-color="#0e1f26"}

::: section-sub
Open a QGIS project and edit it together, in real time.
:::


## QGIS {.intro-slide}

<img src="assets/images/qgis.svg" alt="QGIS" class="nostretch intro-logo" />

::: {.lead}
The leading free and open-source desktop GIS.
:::

<div class="intro-split">
<dl class="intro-facts">
  <dt>Origins</dt>
  <dd>Started in 2002, an OSGeo project</dd>
  <dt>Features</dt>
  <dd>View, edit and analyze vector and raster data, with a huge processing toolbox</dd>
  <dt>Extensible</dt>
  <dd>Python API (PyQGIS) and a large plugin ecosystem</dd>
  <dt>Relation to JupyterGIS</dt>
  <dd>JupyterGIS reads and writes QGIS project files, and follows its conventions</dd>
</dl>
<img src="assets/images/qgis-screenshot.jpg" alt="The QGIS desktop application" class="nostretch intro-screenshot" />
</div>

::: footer
Screenshot: [QGIS Hub](https://hub.qgis.org/screenshots/1), CC0 · Map data © OpenStreetMap contributors
:::

:::notes
QGIS is the reference open-source GIS. JupyterGIS does not replace it: it brings GIS to the
browser and to Jupyter, and stays interoperable through the .qgz project format.
:::


## Open and save QGIS projects

QGIS projects (`.qgs`, `.qgz`) are **first-class documents**, just like `.jGIS` files.

::::::::columns
:::::{.column width=55%}
- **Open them in the UI**, like any file
- **Collaborate** on them in real time
- **Export** any `.jGIS` document to QGIS
:::::

:::::{.column width=45%}
Or from Python:

```python
doc = GISDocument("project.qgz")
doc.export_to_qgis("exported.qgz")
```
:::::
::::::::

:::{.fragment .status-grid}
::: {}
[Round-trips]{.label}

- Raster and vector tiles
- GeoTIFF
- GeoJSON, GeoPackage
- Layer tree and groups
- Opacity and visibility
:::

::: {.warn}
[Partial]{.label}

- Symbology: best-effort translation
- Advanced QGIS features are not supported
- GeoZarr and OpenEO layers are skipped on export, with a warning
:::

::: {.no}
[Requires a server]{.label}

- Not yet available in JupyterLite
:::
:::

:::notes
Not only the Python API: the jupytergis-qgis extension registers .qgs/.qgz as a
collaborative document type. Double-click a QGIS project and several people can edit it
together, as with .jGIS files, and it is saved back as a QGIS project. Export to QGIS is
also a command in the UI.

The goal isn't to replace QGIS but to work alongside it: open a colleague's QGIS
project in Jupyter, collaborate on it, send it back.
:::


# <span class="section-number">04</span>Python API {.section-slide background-color="#0e1f26"}

::: section-sub
Script maps from a notebook. The kernel is just another collaborator.
:::


## Build maps from a notebook

```python
from jupytergis import GISDocument, constant

doc = GISDocument("my_map.jGIS")  # opens or creates the file
await doc.ready()

doc.add_raster_layer(url="https://tile.openstreetmap.org/{z}/{x}/{y}.png")
doc.add_geojson_layer(
    name="Ship Trajectories",
    path="https://openlayers.org/en/latest/examples/data/geojson/ship-trajectories.json",
    symbology=[constant("red").encoding("stroke")],
)
doc.add_geotiff_layer(name="Sentinel-2", url="https://.../TCI.tif")

doc.sidecar()  # open the map next to the notebook
```

:::fragment
Edits from Python show up **live** for everyone who has the map open.
:::

:::notes
Same document model as the UI. Python edits and UI edits go through the same shared
document.
:::


## Data-driven symbology

A small grammar, inspired by Vega-Lite.

```python
from jupytergis import field, ClassificationMode

doc.add_geojson_layer(
    path="data/eq.geojson",
    symbology=[
        field("mag").encoding("radius"),
        field("felt")
        .colormap("viridis", domain=[1, 9000],
                  mode=ClassificationMode.LOGARITHMIC, n_shades=10)
        .encoding("fill"),
    ],
)
```

:::fragment
Plus conditional rules, heatmaps, and Python expressions evaluated per feature or per pixel.

```python
when(field("mag") >= 6).constant("red").encoding("fill")
```
:::


## Symbology from Python

<video class="r-stretch" src="assets/videos/jupytergis-symbology.mp4" controls muted loop playsinline data-autoplay></video>

::: footer
Running in JupyterLite, on Notebook.link
:::

:::notes
Examples adapted from examples/99-Symbology.ipynb, each cell draws a map in its output:

- viridis color ramp + size by magnitude on the earthquakes
- a when() rule that keeps only M6+
- a heatmap of ship tracks off Gothenburg
- a per-pixel python_expr classifying the Alps elevation GeoTIFF
  (lakes / pastures / forest / rock / snow)
:::


# <span class="section-number">05</span>R API {.section-slide background-color="#0e1f26"}

::: section-sub
The same maps, from an R notebook.
:::


## Build maps from R

[r-jupytergis](https://github.com/geojupyter/r-jupytergis) brings a `GISDocument` to R,
on the [xeus-r](https://github.com/jupyter-xeus/xeus-r) kernel.

```r
library("jupytergis")

doc <- GISDocument$new("france_hiking.jGIS")

doc$add_raster_layer(url = "https://tile.openstreetmap.org/{z}/{x}/{y}.png",
                     name = "OpenStreetMap")
doc$add_geojson_layer(path = "https://.../ne_10m_roads.geojson")
doc$add_geotiff_layer(path = "https://.../elevation.tif")
```

:::incremental
- Same `.jGIS` documents, same frontend as the Python API
- Same CRDT engine: [Yrs](https://github.com/y-crdt/y-crdt) through its R bindings,
  [Yr](https://github.com/y-crdt/yr), so R edits are collaborative too
- Raster, vector tiles, GeoJSON, GeoParquet, GeoPackage, GeoTIFF, GeoZarr, WMS, OpenEO
:::

:::notes
Early-stage project, built on r-ywidgets (the R port of ypywidgets).
Needs JupyterLab with the xeus-r kernel and jupytergis >= 0.16 for the frontend.
OpenEO layers integrate with the openeo R client.
:::


# <span class="section-number">06</span>Jupyter Tiler {.section-slide background-color="#0e1f26"}

::: section-sub
Lazy tiling services, spawned from the kernel and displayed live.
:::


## What is a tile? {#what-is-a-tile .nostretch}

<div class="tile-pyramid">
<figure class="tile-level">
<div class="tile-grid" style="--n:1">
<div><img src="assets/images/tiles/0/0/0.png" alt=""><span>0/0/0</span></div>
<div class="tile-screen" style="left:5.3%; top:13.2%; width:90.0%; height:44.0%"><em>your screen</em></div>
</div>
<figcaption><strong>Zoom 0</strong> · 256 px · 1 tile<br><b>1 loaded</b></figcaption>
</figure>
<figure class="tile-level fragment" data-fragment-index="1">
<div class="tile-grid" style="--n:2">
<div><img src="assets/images/tiles/1/0/0.png" alt=""><span>1/0/0</span></div>
<div><img src="assets/images/tiles/1/1/0.png" alt=""><span>1/1/0</span></div>
<div class="off"><img src="assets/images/tiles/1/0/1.png" alt=""><span>1/0/1</span></div>
<div class="off"><img src="assets/images/tiles/1/1/1.png" alt=""><span>1/1/1</span></div>
<div class="tile-screen" style="left:27.8%; top:24.2%; width:45.0%; height:22.0%"><em>your screen</em></div>
</div>
<figcaption><strong>Zoom 1</strong> · 512 px · 4 tiles<br><b>2 loaded</b></figcaption>
</figure>
<figure class="tile-level fragment" data-fragment-index="2">
<div class="tile-grid" style="--n:4">
<div class="off"><img src="assets/images/tiles/2/0/0.png" alt=""><span>2/0/0</span></div>
<div class="off"><img src="assets/images/tiles/2/1/0.png" alt=""><span>2/1/0</span></div>
<div class="off"><img src="assets/images/tiles/2/2/0.png" alt=""><span>2/2/0</span></div>
<div class="off"><img src="assets/images/tiles/2/3/0.png" alt=""><span>2/3/0</span></div>
<div class="off"><img src="assets/images/tiles/2/0/1.png" alt=""><span>2/0/1</span></div>
<div><img src="assets/images/tiles/2/1/1.png" alt=""><span>2/1/1</span></div>
<div><img src="assets/images/tiles/2/2/1.png" alt=""><span>2/2/1</span></div>
<div class="off"><img src="assets/images/tiles/2/3/1.png" alt=""><span>2/3/1</span></div>
<div class="off"><img src="assets/images/tiles/2/0/2.png" alt=""><span>2/0/2</span></div>
<div class="off"><img src="assets/images/tiles/2/1/2.png" alt=""><span>2/1/2</span></div>
<div class="off"><img src="assets/images/tiles/2/2/2.png" alt=""><span>2/2/2</span></div>
<div class="off"><img src="assets/images/tiles/2/3/2.png" alt=""><span>2/3/2</span></div>
<div class="off"><img src="assets/images/tiles/2/0/3.png" alt=""><span>2/0/3</span></div>
<div class="off"><img src="assets/images/tiles/2/1/3.png" alt=""><span>2/1/3</span></div>
<div class="off"><img src="assets/images/tiles/2/2/3.png" alt=""><span>2/2/3</span></div>
<div class="off"><img src="assets/images/tiles/2/3/3.png" alt=""><span>2/3/3</span></div>
<div class="tile-screen" style="left:39.0%; top:29.7%; width:22.5%; height:11.0%"><em>your screen</em></div>
</div>
<figcaption><strong>Zoom 2</strong> · 1024 px · 16 tiles<br><b>2 loaded</b></figcaption>
</figure>
</div>

Zooming in **doubles the size of the world** in pixels: too big for one image,
so it is cut into **256 × 256 px tiles**, addressed by **zoom / x / y**.

::: {.tile-callout .fragment data-fragment-index="2"}
**The map only loads the tiles on screen.** <span>At zoom 10: 262,144 px wide, a million tiles</span>
:::

::: tile-credit
Map tiles © [OpenStreetMap](https://www.openstreetmap.org/copyright) contributors
:::

:::notes
Why tiles: a web map has one image of the world per zoom level, and each zoom level
doubles its width and height. Zoom 0: the whole world in 256 px. Zoom 1: 512 px.
Zoom 2: 1024 px. Zoom 10: 262,144 px wide, far too big to send as one image.

So each level is cut into 256 px squares: zoom z has 2^z × 2^z tiles, addressed by
z/x/y: zoom, column, row from the top-left.

The three maps are drawn at the same size, the screen frame is the same screen at each
level: as the world doubles, the screen covers half as much of it. The map only fetches
the tiles under the screen: 1, then 2, then 2 here. The number of tiles loaded stays
small whatever the zoom; it is what makes the tiler lazy: it computes only the tiles
asked for. 10/516/378, the tile requested in "How it works", is inside 2/2/1.
:::


## Any DataArray becomes a tiled map layer

Turn an [Xarray](https://xarray.dev) `DataArray` into a layer: the kernel spawns a
**lazy tiling service**, and JupyterGIS displays it live.

```python
import xarray as xr
from jupytergis import GISDocument

doc = GISDocument()

ds = xr.open_zarr("s3://.../sentinel-2.zarr")   # lazy, nothing loaded yet
ndsi = (ds.green - ds.swir16) / (ds.green + ds.swir16)

await doc.add_data_array_layer(ndsi, name="NDSI",
                               colormap_name="blues", colormap_range=(0, 1))
```

::: muted
`pip install "jupytergis[tiler]"`
:::

:::notes
Works with any custom computation on a DataArray: no need to precompute or export a
GeoTIFF first.
:::


## How it works {.nostretch}

<div class="seq">
<div class="seq-lane browser">Browser · JupyterGIS map</div>
<div></div>
<div class="seq-lane kernel">Python kernel · TiTiler + Xarray</div>

<div class="seq-step browser fragment" data-fragment-index="1"><span class="n">1</span>The map <strong>asks for a tile</strong>: one small square of the world, at one zoom level</div>
<div class="seq-msg right fragment" data-fragment-index="1"><code>GET …/10/516/378.png</code><span class="arrow"></span><span class="via">through the Jupyter server proxy</span></div>
<div></div>

<div></div><div></div>
<div class="seq-step kernel fragment" data-fragment-index="2"><span class="n">2</span><strong>TiTiler receives the request</strong>, inside the kernel, next to your data</div>

<div></div><div></div>
<div class="seq-step kernel fragment" data-fragment-index="3"><span class="n">3</span><strong>Xarray computes that area only</strong>, at that resolution: lazy Dask, nothing else is read</div>

<div></div>
<div class="seq-msg left fragment" data-fragment-index="4"><code>PNG, 256 × 256 px</code><span class="arrow"></span></div>
<div class="seq-step kernel fragment" data-fragment-index="4"><span class="n">4</span><strong>TiTiler responds</strong> with the tile, colored with your colormap</div>

<div class="seq-step browser fragment" data-fragment-index="5"><span class="n">5</span><strong>You get the tile</strong> on the map. Pan or zoom: new tiles, same loop</div>
<div></div><div></div>
</div>

::: {.muted .fragment}
Only what is on screen gets computed · Built on [TiTiler](https://developmentseed.org/titiler/) by Development Seed, via [jupyter-tiler](https://github.com/geojupyter/jupyter-tiler) · Needs a real kernel: not in JupyterLite
:::

:::notes
Walk through the loop step by step (one click per step):

1. The map needs a tile: z/x/y is a square of the world at a zoom level (here zoom 10, over
   the Pyrenees). The request goes through the Jupyter server proxy, so it also works on
   JupyterHub, not only on localhost.
2. TiTiler is a web server running in a thread of the kernel, so it sees your variables.
3. Xarray slices the DataArray to that square, at that resolution, and Dask computes only that.
4. TiTiler applies the colormap and sends back a PNG.
5. The map draws it. Every pan or zoom triggers the same loop for the new tiles.

The tile server is registered as a raster source in the document, so collaborators
see the layer too.

Limitation: computation still happens at full resolution, no use of overviews yet.
:::


## Snow in the Pyrenees, 2024 vs 2022

<video class="r-stretch" src="assets/videos/jupytergis-tiler.mp4" controls muted loop playsinline data-autoplay></video>

::: footer
Local JupyterLab with a Python kernel: Jupyter Tiler needs a real kernel
:::

:::notes
Sentinel-2 L2A from the Planetary Computer STAC catalog, over Andorra, Cerdanya and
Ariège, late April to late June. Lazy Dask arrays (odc-stac), about 7400 x 2900 pixels
at 20 m.

- NDSI 2024, as a viridis layer, straight from the DataArray
- Snow mask (NDSI > 0.4): 2024 in blue, 2022 in orange, with a custom colormap
- The map sits next to the notebook (doc.sidecar)
- Result: 1,328 km² of snow in 2024 vs 355 km² in 2022

Nothing exported to GeoTIFF: the kernel serves the tiles through jupyter-server-proxy.
Long computations are cut from the video.
:::

# <span class="section-number">07</span>OpenEO {.section-slide background-color="#0e1f26"}

::: section-sub
Earth observation processing on the backend, displayed tile by tile.
:::

## A snow classifier, computed by openEO {#openeo-snow}

<video class="r-stretch" src="assets/videos/jupytergis-openeo.mp4" controls muted loop playsinline data-autoplay></video>

<a class="cta" href="https://notebook.link/@martinRenou/jupytergis-openeo-gallery">
  <img src="assets/images/notebook-link-logo.svg" alt="" class="notebook-link-logo" />
  Try it on Notebook.link
</a>

::: footer
[openEO](https://openeo.org) process graph from a notebook, running in JupyterLite on Notebook.link
:::

:::notes
A notebook builds an openEO process graph (NDSI/NDVI snow classifier on Sentinel-2 over
the Pyrenees, CDSE backend) and adds it with add_openeo_tile_layer. The backend computes
each tile on demand; long waits are cut from the video.
A red "HTTP 500" toast may flash: one tile failed on the backend and was retried.
:::


# <span class="section-number">08</span>Story maps {.section-slide background-color="#0e1f26"}

::: section-sub
Turn a map into a scrolling narrative, and share it as a web page.
:::


## Build a story map

<video class="r-stretch" src="assets/videos/jupytergis-story.mp4" data-playback-rate="1.75" controls muted loop playsinline data-autoplay></video>

::: footer
Running in JupyterLite, on Notebook.link
:::

:::notes
Built from scratch in the Story Editor: satellite basemap, Natural Earth rivers styled
in cyan, then a six-segment "Vertical Scroll" story about the Rhine.

Each segment saves a map view, and can add a title, photos and markdown, and override
layer visibility and symbology. Text-only segments are full-screen markdown chapters.

Plays at 1.75x by default (about 2.5 minutes). Scrub through it rather than playing it all.
:::


## Present it, and share it!

<video class="r-stretch" src="assets/videos/jupytergis-story-specta.mp4" controls muted loop playsinline data-autoplay></video>

::: footer
The Rhine story, presented with Specta on Notebook.link
:::

:::notes
Specta renders notebooks and JupyterGIS documents as clean web apps, without the
JupyterLab interface. Scrolling the page drives the map from one segment to the next.
:::


## Our release notes are a story map

<video class="r-stretch" src="assets/videos/jupytergis-announcement-specta.mp4" controls muted loop playsinline data-autoplay></video>

<a class="cta" href="https://notebook.link/@martinRenou/jupytergis-announcement">
  <img src="assets/images/notebook-link-logo.svg" alt="" class="notebook-link-logo" />
  Read it on Notebook.link
</a>

::: footer
Presented with Specta, on Notebook.link
:::

:::notes
The JupyterGIS 0.16 announcement is itself a JupyterGIS story map, presented with Specta.
It covers the redesigned story maps, OpenEO layers, Xarray layers via Jupyter Tiler and the
new symbology model.
:::


# <span class="section-number">09</span>A new rendering engine {.section-slide background-color="#0e1f26"}

::: section-sub
MapLibre + deck.gl: GPU rendering, and maps in 3D.
:::


## From OpenLayers to MapLibre + deck.gl

[Feature preview]{.badge}

We are moving from [OpenLayers](https://openlayers.org) to [MapLibre GL](https://maplibre.org)
combined with [deck.gl](https://deck.gl): GPU-accelerated rendering.

::::::::columns
:::::{.column width=50%}
:::incremental
- **Much faster** rendering of large datasets
- **3D**: 3D Tiles, 3D data, terrain
- Same `.jGIS` documents, same Python API
:::
:::::

:::::{.column width=50%}
Opt in per document:

```python
doc = GISDocument(map_adapter="maplibre")
```

::: muted
Work in progress: not every layer type and tool is supported yet.
:::
:::::
::::::::

:::notes
Still WIP, available as a feature preview. OpenLayers remains the default.

Not yet supported in the MapLibre adapter: story maps, draw tool, layer comparison,
Shapefile / GeoParquet / GeoPackage / GeoZarr / OpenEO sources.
:::


## 3D in action {#deckgl-3d}

<video class="r-stretch" src="assets/videos/jupytergis-3d.mp4" controls muted loop playsinline data-autoplay></video>

::: footer
MapLibre + deck.gl adapter, running in JupyterLite on Notebook.link
:::

:::notes
About 4,600 Vancouver city blocks (GeoJSON from the deck.gl examples), extruded with
deck.gl on a tilted dark basemap. The document uses the MapLibre adapter.

- Height comes from the new "elevation" encoding: sqrt(valuePerSqm) * 6, a Vega expression
- Edit Symbology: color the blocks by "growth" with a Viridis color map (quantile classes)
- Edit Symbology again: switch the elevation expression to Python, valuePerSqm ** 0.5 * 20

All in the UI, all in the browser: GPU rendering keeps it smooth while the camera rotates.
:::


# <span class="section-number">10</span>AI agents {.section-slide background-color="#0e1f26"}

::: section-sub
An AI assistant in JupyterLab and JupyterLite, that can edit your map.
:::


## Jupyter AI Lite

[Jupyter AI Lite](https://github.com/jupyterlab/jupyter-ai-lite): the **Jupyternaut** persona
of [Jupyter AI](https://github.com/jupyterlab/jupyter-ai), running **in the browser**.

:::incremental
- Chat and code completions in JupyterLab, Notebook 7 and **JupyterLite**
- Bring your own model provider
- **Tool calling**: the agent discovers and runs **JupyterLab and JupyterGIS commands**
- **Skills**: markdown files that teach the agent a workflow
- Sensitive commands can require **your approval** before they run
:::

```bash
pip install jupyter-ai-lite
```

:::notes
Needs JupyterLab >= 4.5 or Notebook >= 7.5. Providers come from the Vercel AI SDK.

Built-in tools: discover_commands, execute_command, browser_fetch, discover_skills,
load_skill. Other extensions can register their own tools through IToolRegistry.
Approval is the commandsRequiringApproval setting.

Live demo in JupyterLite: jupyterlab.github.io/jupyter-ai-lite/lab
:::


## From a prompt to a notebook {#ai-notebook}

<video class="r-stretch" src="assets/videos/jupyter-ai-lite-notebook.mp4" controls muted loop playsinline data-autoplay data-playback-rate="2"></video>

::: footer
Jupyternaut in JupyterLite, on Notebook.link
:::

:::notes
Prompt: "create a notebook with a linear regression example using scikit-learn".

Jupyternaut builds the notebook through JupyterLab commands: the chat shows its
"Execute Command ... add-cell" tool calls, then a summary. Run All: scikit-learn isn't
installed, so a dialog offers to install it into the in-browser environment, on the fly.
Every cell runs: synthetic house prices, train/test split, metrics, the fitted line,
residuals, predictions, and a comparison with a polynomial fit.

Model: Mistral devstral-2512. No server: the agent, the kernel and the package install
all run in the browser. Not a JupyterGIS example yet: same mechanism, other commands.
:::


## From a prompt to a map {#ai-jupytergis}

<video class="r-stretch" src="assets/videos/jupyter-ai-lite-jupytergis.mp4" controls muted loop playsinline data-autoplay></video>

::: footer
Jupyternaut and JupyterGIS in JupyterLite, on Notebook.link
:::

:::notes
Prompt: a JupyterGIS project with an OpenStreetMap basemap and three Natural Earth
GeoJSON layers: world countries, major rivers and populated places.

Jupyternaut discovers the JupyterGIS commands, creates World_Map_Project.jGIS, then adds
the basemap and the three layers one by one (newRasterWithParams, newGeoJSONWithParams):
the map fills in live. Then toggling layers, zooming into the Mediterranean and the
Balkans, and saving.

No generated code: the assistant drives JupyterGIS directly through its commands.
Same assistant as on the previous slide.
:::

# <span class="section-number">11</span>In the browser {.section-slide background-color="#0e1f26"}

::: section-sub
JupyterLite: Jupyter on WebAssembly, no server needed.
:::


## JupyterLite

[JupyterLite](https://jupyterlite.readthedocs.io) runs Jupyter **entirely in the browser**,
with Python compiled to WebAssembly.

:::incremental
- Zero install: share a link, it just works
- Static hosting: GitHub Pages, Read the Docs...
- JupyterGIS's Python API works in the in-browser Python kernel
- Without a server: no real-time collaboration (yet? 😉), no QGIS import/export (yet!), no server-side tiling (yet?)
:::

:::fragment
**Every screencast in this talk ran in JupyterLite**, on Notebook.link, except Jupyter Tiler.
:::

::: notes
Next slide: Notebook.link, then demo time.
:::

## Notebook.link

Notebook.link is a **free service** to share **Jupyter Notebooks** and other Jupyter Documents like **JupyterGIS**.

::: numbered
1. **Customize your environment**: conda packages from emscripten-forge, solved in the browser, locked
2. **Build your content**: notebooks, data files, maps and dashboards, with persistent storage
3. **Ship it with a link**: one simple link to share with others: full JupyterLab view, a single document, or a presentation view
:::

<a class="cta" href="https://notebook.link/github/geojupyter/jupytergis/lab/?path=examples%2Ffrance_hiking.jGIS">
  <img src="assets/images/notebook-link-logo.svg" alt="" class="notebook-link-logo" />
  Try JupyterGIS on Notebook.link
</a>

:::notes
Built by QuantStack on JupyterLite. Any public GitHub repo opens with
notebook.link/github/<org>/<repo>, which is how the link above works.

- Kernels for Python, R, C++ and GNU Octave (xeus), plus an in-browser terminal
- Environments are solved client-side with mambajs (rattler), packages hosted on prefix.dev
- A CORS proxy lets remote data "just work": the GeoTIFF screencast reads a Copernicus
  bucket that sends no CORS headers
- Presentation view is Specta, as in the story map slides
- Remote kernels (linux-64) for packages that don't build for WebAssembly

Then: demo time.
:::


## 1. Customize your environment {#notebook-link-compose}

<video class="r-stretch" src="assets/videos/notebook-link-compose.mp4" controls muted loop playsinline data-autoplay></video>

::: footer
A "Data science" environment with numpy, pandas, matplotlib and an R kernel, solved in the browser
:::

:::notes
A new environment: add numpy, pandas, matplotlib and xeus-r (an R kernel) to the YAML.
It is solved in the browser as you type, then the lock file appears and it is saved.
:::


## 2. Build your content {#notebook-link-build}

<video class="r-stretch" src="assets/videos/notebook-link-build.mp4" controls muted loop playsinline data-autoplay></video>

::: footer
A new project on the Python scientific stack, opened in JupyterLab in the browser
:::

:::notes
A new project, "Spiral explorer", on the Python Scientific Stack environment, launched in
JupyterLab running in the browser. A notebook with a markdown title and Matplotlib code
that draws a spiral, saved as spiral.ipynb. Files are stored in the cloud.
:::


## 3. Ship it with a link {#notebook-link-share}

<video class="r-stretch" src="assets/videos/notebook-link-share.mp4" controls muted loop playsinline data-autoplay></video>

::: footer
A link to one notebook, from a snapshot of the project, opened in the single-document view
:::

:::notes
Make a link to spiral.ipynb from a snapshot of the project. Anyone who opens it gets the
single-document view, and Run All draws the chart again, in their browser.
:::


## Get involved

::: numbered
1. Chat with us on the [Jupyter Zulip](https://jupyter.zulipchat.com/#narrow/channel/471314-geojupyter)
2. Join a [hackathon or community meeting](https://geojupyter.org/calendar)
3. [Report bugs, request features](https://github.com/geojupyter/jupytergis/issues), open pull requests
4. [Sign up for an interview](https://geojupyter.org/interviews/sign-up) about your use of GIS
:::

<a class="cta" href="https://notebook.link/github/geojupyter/jupytergis">
  <img src="assets/images/notebook-link-logo.svg" alt="" class="notebook-link-logo" />
  Try JupyterGIS in your browser
</a>


# Thank you {.section-slide background-color="#0e1f26"}

<div class="thanks-qrcode">
  <img src="assets/images/qrcode.png" alt="QR code linking to the slides" class="nostretch" />
  <a href="https://martinrenou.github.io/presentation-jupytergis">Slides: martinrenou.github.io/presentation-jupytergis</a>
</div>

::: section-sub
[jupytergis.readthedocs.io](https://jupytergis.readthedocs.io)<br/>
[github.com/geojupyter/jupytergis](https://github.com/geojupyter/jupytergis)
:::
