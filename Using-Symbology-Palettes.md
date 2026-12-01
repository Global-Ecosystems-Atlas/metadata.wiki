## Overview

This repository includes pre-built colour palettes for classifying **Global Ecosystems Atlas (GEA)** raster data in both **ArcGIS Pro** (`.lyrx`) and **QGIS** (`.qml`) formats. These palettes live in the [`palettes`](https://github.com/Global-Ecosystems-Atlas/metadata/tree/main/colour_palettes) folder and can be applied to your own GEA raster layers (EFG, Biome, and Realm classifications) to keep symbology consistent across maps and outputs.

## ArcGIS Pro (.lyrx)

1. Open an ArcGIS palette in GitHub
   - [EFG palette](https://github.com/Global-Ecosystems-Atlas/metadata/blob/main/colour_palettes/latest/arcgis_efg_palette.lyrx)
   - [Biome palette](https://github.com/Global-Ecosystems-Atlas/metadata/blob/main/colour_palettes/latest/arcgis_biome_palette.lyrx)
   - [Realm palette](https://github.com/Global-Ecosystems-Atlas/metadata/blob/main/colour_palettes/latest/arcgis_realm_palette.lyrx)
2. Click the three dots (⋯) in the top-right corner, and download the `.lyrx` file
3. Open ArcGIS Pro and load your raster data
4. Right-click the raster layer in the **Contents** pane and select **Symbology**
5. Select the three-line menu in the top-right corner of the **Symbology** pane and click **Import from layer file**
6. In the file explorer, navigate to the downloaded `.lyrx` file, select it and click **OK**
7. The raster data should now display with the colour palette applied

## QGIS (.qml)

1. Open a QGIS palette in GitHub
   - [EFG palette](https://github.com/Global-Ecosystems-Atlas/metadata/blob/main/colour_palettes/latest/qgis_symbology_efg.qml)
   - [Biome palette](https://github.com/Global-Ecosystems-Atlas/metadata/blob/main/colour_palettes/latest/qgis_symbology_biome.qml)
   - [Realm palette](https://github.com/Global-Ecosystems-Atlas/metadata/blob/main/colour_palettes/latest/qgis_symbology_realm.qml)
2. Click the three dots (⋯) in the top-right corner, and download the `.qml` file
3. Open QGIS and load your raster data
4. Right-click the raster layer in the **Layers** panel and select **Properties**
5. In the **Layer Properties** window, go to the **Symbology** tab
6. At the bottom of the **Symbology** panel, click the **Style** menu and select **Load Style**
7. In the file explorer, navigate to the downloaded `.qml` file, select it and click **Load**
8. Click **OK** (or **Apply**) to close the Properties window
9. The raster data should now display with the colour palette applied

## Notes

- Make sure the raster's classification values (e.g. class codes) match those expected by the palette, otherwise colours may not map correctly.
- If a palette doesn't appear to apply cleanly, check that your raster is symbolized as **Unique Values** (QGIS) or a comparable classified renderer (ArcGIS) before importing the style.