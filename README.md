# BiopsyBrowser

This repository contains the [MoBIE](https://github.com/mobie/mobie) project for the BiopsyBrowser, a resource for exploring biopsy image data and the segmentations and tables derived from it.
MoBIE is a platform for exploring and sharing multi-modal big image data.

> **Status:** work in progress. The MoBIE project files have not been added yet, and the remote OME-Zarr URLs are not yet minted: every `TODO-OME-ZARR-URL` below is a placeholder.

## Opening the project

In Fiji, with the MoBIE update site enabled, run `Plugins > MoBIE > Open > Open MoBIE Project...` and enter

```
https://github.com/FrancisCrickInstitute/biopsy-browser
```

MoBIE reads the project metadata from this repository and streams the image data from the remote OME-Zarr stores listed below.
The repository has to be public for this to work.

## Data storage

The MoBIE project lives in the folder `data`, following the [MoBIE project specification](https://mobie.github.io/specs/mobie_spec.html):

- `data/project.json`: lists the datasets in the project and the default dataset.
- `data/<dataset>/dataset.json`: the sources (images, segmentations, tables) and views of one dataset.
- `data/<dataset>/images`: local image data, if any. Large image data is not under version control; it is stored as OME-Zarr in a remote object store and referenced by URL from `dataset.json`.
- `data/<dataset>/tables`: tab-separated tables with attributes derived from the segmentations. The tables for a segmentation are stored in `tables/<segmentation-name>` and must contain at least `default.tsv`.
- `data/<dataset>/misc`: miscellaneous data, such as bookmarks.

### Remote image data

The image data is served as OME-Zarr from:

| Dataset | Source | OME-Zarr URL |
| --- | --- | --- |
| TODO | TODO | `https://TODO-OME-ZARR-URL/<dataset>/images/<source>.ome.zarr` |

In `dataset.json`, each image source references its remote store through `ome.zarr.s3`, for example:

```json
"<source>": {
  "image": {
    "imageData": {
      "ome.zarr": {"relativePath": "images/ome-zarr/<source>.ome.zarr"},
      "ome.zarr.s3": {"s3Address": "https://TODO-OME-ZARR-URL/<dataset>/images/<source>.ome.zarr"}
    }
  }
}
```

Replace the placeholders once the URLs are minted.

### Versioning

As in the [PlatyBrowser](https://github.com/mobie/platybrowser-project), changes to the data follow a scheme inspired by [semantic versioning](https://semver.org/), with releases tagged `vMAJOR.MINOR.PATCH`:

- `PATCH`: derived data is updated, e.g. a corrected segmentation or new columns in a table.
- `MINOR`: new derived data is added, e.g. a new segmentation, table or view.
- `MAJOR`: a new modality or specimen is added.

## Citation

TODO: add the publication or DOI to cite when using this resource.

## Contributing data

To contribute data to this resource, please open an issue in this repository.
