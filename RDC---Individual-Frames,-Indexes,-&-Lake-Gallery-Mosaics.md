## Individual Frames

1. scan frame as .tif as normal. save to the normal folder structure in the normal organized location.
2. open the .tif in ArcMap and georeference as per normal instructions (saving separate world file as per normal procedures). typically, georeferencing with the most locale projection is most accurate.
3. then, with the georeferenced .tif in arcmap, export with the rules:
  * `256` populated for handling the NoData field.
  * WGS84 Web Mercator (`EPSG 3857`) Projection

These rules create and save a .tif with the proper projection, header information, and transparency for cells of no data. *Note: this process does create another world file (.tfw) but this can be ignored - we won't be using it*

4. Upload original, non-georeferenced scan to `s3://tnris-ls4/scan/grayscale/<county>/<agency>_<4 digit year>/<2 digit month>-<2 digit day>-<4 digit year>_<roll>-<frame>.tif`
5. Upload exported, georeferenced .tif from #3 to `s3://tnris-ls4/epsg3857/grayscale/<county>/<agency>_<4 digit year>/<2 digit month>-<2 digit day>-<4 digit year>_<roll>-<frame>.tif`. Only the .tif needs to be uploaded; ignore the .ovr and all other associated files which are created in the process.

## Lake Gallery Mosaics

6. Pull all the individual georeferenced frames into mosaic'n software (probably ERDAS).
7. Perform the mosaic'n functionality and export.
8. Open the export in ArcMap and perform #3 with the same rules.
9. Upload exported, georeferenced mosaic .tif from #8 to `s3://tnris-ls4/mosaic/grayscale/<county>/<agency>_<4 digit year>/mosaic.tif`. Only the .tif needs to be uploaded; ignore the .ovr and all other associated files which are created in the process.

## Indexes

10. Perform steps #1-3 as if the index is an individual frame.
11. Upload exported, georeferenced .tif from #10 to `s3://tnris-ls4/index/grayscale/<county>/<agency>_<4 digit year>/<originator>_<4 digit year>_<sheet #>.tif`. Only the .tif needs to be uploaded; ignore the .ovr and all other associated files which are created in the process.