# khola-data-2: map layers for Khola

Prepared map layers of Nepal, read by the [Khola website](https://bisheshkhanal036-afk.github.io/khola/). The layers are shared between [khola-data-1](https://github.com/bisheshkhanal036-afk/khola-data-1) and [khola-data-2](https://github.com/bisheshkhanal036-afk/khola-data-2) to keep each repository small enough for GitHub Pages.

| To find | Go to |
|---|---|
| **The website** | [Open Khola](https://bisheshkhanal036-afk.github.io/khola/) |
| **Source code, methods and limitations** | [FloodHUBnepal](https://github.com/bisheshkhanal036-afk/FloodHUBnepal) |
| **Full credits and licences** | [DATA-LICENCES.txt](DATA-LICENCES.txt) |

## Layers in this repository

| Folder in `layers/` | Contents | Unit | Type | Value from stored code *c* | No data | Licence |
|---|---|---|---|---|---|---|
| `dem_slope` | Slope | degrees | uint8 | `c * 0.36` | 255 | CC BY 4.0, with Copernicus terms for filled gaps |
| `twi` | Topographic wetness index | none | uint8 | `c * 0.125` | 255 | CC BY 4.0, with Copernicus terms for filled gaps |
| `drainage_density` | Drainage density | km/km² | uint8 | `c * 0.1` | 255 | CC BY 4.0, with Copernicus terms for filled gaps |
| `building_density` | Share of nearby ground covered by buildings | 0 to 1 | uint8 | `(c / 254) ** 2` | 255 | ODbL 1.0 |
| `population_density` | Population density | people/km² | uint16 | `(c / 40) ** 2` | 65535 | CC BY 4.0; CC BY 3.0 IGO |
| `worldcover_land_cover` | Land cover | WorldCover class | uint8 | `c` | 255 | CC BY 4.0 |

## Format

- **Files:** each layer is split into 7 GeoTIFF files, `r0.tif` to `r6.tif`, which together cover Nepal.
- **Grid:** 30 m cells in UTM Zone 45N (EPSG:32645).
- **Values:** stored as whole-number codes to keep the files small. Use the formula in the table to get real values. They are rounded, so do not treat them as exact copies of the sources.

```python
import numpy as np
import rasterio

with rasterio.open("layers/building_density/r0.tif") as src:
    c = src.read(1).astype(float)
c[c == 255] = np.nan
values = (c / 254) ** 2
```

## Before you use them

The layers were cut, resampled and rounded for flood susceptibility mapping. For other work, go to the original sources. The providers do not endorse Khola. Each layer keeps its source's licence, and the MIT licence of the Khola code does not cover them.
