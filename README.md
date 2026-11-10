[![medRxiv](https://img.shields.io/badge/medRxiv-2025.08.29.25334660-blue)](https://doi.org/10.1101/2025.08.29.25334660)

# BiopsyBrowser

This repository contains the [MoBIE](https://github.com/mobie/mobie) project for the BiopsyBrowser, a resource for exploring biopsy image data and the segmentations and tables derived from it.
For details, see [A nanopathology pipeline for clinical research across scales using human tissue](https://www.medrxiv.org/content/10.1101/2025.08.29.25334660v1).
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

If you use this resource, please cite:

Burrell A, Lawson M, Ronchi P, Xiong X, Albers J, McLean A, Willicombe M, Moran L, Hounsome J, Jones M, Ross G, de Folter J, Hartley M, Uhlmann V, Strange A, Schwab Y, Duke E, Roufosse C, Collinson L. A nanopathology pipeline for clinical research across scales using human tissue. *medRxiv* (2025). [doi:10.1101/2025.08.29.25334660](https://doi.org/10.1101/2025.08.29.25334660)

## Contributing data

To contribute data to this resource, please open an issue in this repository.

## License

The contents of this repository are licensed under the [Creative Commons Attribution 4.0 International License (CC-BY 4.0)](https://creativecommons.org/licenses/by/4.0/); see [LICENSE](LICENSE).

The biopsy data in this resource has been anonymised and approved for deposition in a public repository.

The repository currently contains no code. If code (e.g. processing or analysis scripts) is added in future, it should be released under a separate open-source software licence, such as MIT or BSD-3-Clause, and this section should state which licence covers which files.
