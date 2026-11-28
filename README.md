[![medRxiv](https://img.shields.io/badge/medRxiv-2025.08.29.25334660-blue)](https://doi.org/10.1101/2025.08.29.25334660)

# BiopsyBrowser

This repository contains the [MoBIE](https://github.com/mobie/mobie) project for the BiopsyBrowser, a resource for exploring biopsy image data and the segmentations and tables derived from it.
For details, see [A nanopathology pipeline for clinical research across scales using human tissue](https://www.medrxiv.org/content/10.1101/2025.08.29.25334660v1).
MoBIE is a platform for exploring and sharing multi-modal big image data.

> **Status:** work in progress. The project currently contains two biopsies, `EM04652_02` and `EM04654`; further samples (e.g. `EM04629`) will be added as their image data becomes available in the BioImage Archive.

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

The image data is served as OME-Zarr from the [BioImage Archive](https://www.ebi.ac.uk/bioimage-archive/), accession [S-BIAD2606](https://www.ebi.ac.uk/biostudies/BioImages/studies/S-BIAD2606). The full list of addresses is also in [`bia_s3_links.csv`](bia_s3_links.csv).

| Dataset | Sources | Views |
| --- | --- | --- |
| `EM04652_02` | 19 | 60 |
| `EM04654` | 35 | 185 |

<details><summary>Source → OME-Zarr URL</summary>

| Dataset | Source | OME-Zarr URL |
| --- | --- | --- |
| `EM04652_02` | `EM04652_02_hydratedHiTT` | `https://livingobjects.ebi.ac.uk/bioimaging-integrator-data/S-BIAD2606/d6266a28-58f3-4de7-b961-33b0567c090b/32874e1b-e47f-4ce2-8080-84f80ad5ef20.ome.zarr` |
| `EM04652_02` | `EM04652_02_hydratedHiTT_glomeruli_segmentation` | `https://livingobjects.ebi.ac.uk/bioimaging-integrator-data/S-BIAD2606/ffa78f3c-4b46-4f5f-85b6-5ce9b4564d50/6d27eb3a-ab68-46af-b992-442aa2529f67.ome.zarr` |
| `EM04652_02` | `EM04652_02_slice015_CD16_side1_AF647` | `https://livingobjects.ebi.ac.uk/bioimaging-integrator-data/S-BIAD2606/e9027491-969d-4d15-8793-bde95a1c437c/26f12adc-4e3b-47ac-b03f-35d07728f044.ome.zarr` |
| `EM04652_02` | `EM04652_02_slice015_CD16_side1_AF647-to_resinHiTT_TPS` | `https://livingobjects.ebi.ac.uk/bioimaging-integrator-data/S-BIAD2606/1d0f88b9-24fa-4339-884e-7117371c7696/2a29112e-1042-49d8-92aa-1fcc015d4a23.ome.zarr` |
| `EM04652_02` | `EM04652_02_slice015_CD16_side1_H33342` | `https://livingobjects.ebi.ac.uk/bioimaging-integrator-data/S-BIAD2606/d92fe33b-08be-46cd-9943-658af8e69406/f1712f7f-9bb6-4b62-963b-337731a06046.ome.zarr` |
| `EM04652_02` | `EM04652_02_slice015_CD16_side1_H33342-to_resinHiTT_TPS` | `https://livingobjects.ebi.ac.uk/bioimaging-integrator-data/S-BIAD2606/5a16cc4a-ee2c-4bc7-a990-ea220130491c/dfce4a6f-feab-4a0f-b385-e8e16ba27728.ome.zarr` |
| `EM04652_02` | `EM04652_02_slice015_CD16_side2_AF647` | `https://livingobjects.ebi.ac.uk/bioimaging-integrator-data/S-BIAD2606/1496bcd9-200e-4c8b-aefa-fca423519918/16e9483c-8c23-4849-862e-070eb8ebf890.ome.zarr` |
| `EM04652_02` | `EM04652_02_slice015_CD16_side2_AF647_PTCs_ROI` | `https://livingobjects.ebi.ac.uk/bioimaging-integrator-data/S-BIAD2606/83d50a42-dad3-4a2c-889d-e01fd8032c9c/dfaeae2e-f12a-4de3-9c9b-7934a3c6f433.ome.zarr` |
| `EM04652_02` | `EM04652_02_slice015_CD16_side2_AF647_glom_part1` | `https://livingobjects.ebi.ac.uk/bioimaging-integrator-data/S-BIAD2606/0f7682c2-e353-4ecc-9feb-06c8f7238152/6033cddb-a210-4d40-925c-f87bc860cac5.ome.zarr` |
| `EM04652_02` | `EM04652_02_slice015_CD16_side2_AF647_glom_part2` | `https://livingobjects.ebi.ac.uk/bioimaging-integrator-data/S-BIAD2606/f472f1ae-7ab8-4427-88c2-084503a7bcea/92242c45-f65d-4aac-b917-972739ab19bd.ome.zarr` |
| `EM04652_02` | `EM04652_02_slice015_CD16_side2_H33342` | `https://livingobjects.ebi.ac.uk/bioimaging-integrator-data/S-BIAD2606/9f92b2c2-089a-4a1f-addb-47c6c5e1468a/66bf1759-6f0e-4467-8baa-6b086afe89f6.ome.zarr` |
| `EM04652_02` | `EM04652_02_slice015_CD16_side2_H33342_PTCs_ROI` | `https://livingobjects.ebi.ac.uk/bioimaging-integrator-data/S-BIAD2606/f51a3817-ad62-4da9-bf8b-fd6ca1ff1061/9f38a607-5818-4e7a-b865-969465c3f9af.ome.zarr` |
| `EM04652_02` | `EM04652_02_slice015_CD16_side2_H33342_glom_part1` | `https://livingobjects.ebi.ac.uk/bioimaging-integrator-data/S-BIAD2606/5ee3163d-9cec-4337-a136-eb948c7f19df/06a0dc97-deef-4722-94bc-46dffd250a69.ome.zarr` |
| `EM04652_02` | `EM04652_02_slice015_CD16_side2_H33342_glom_part2` | `https://livingobjects.ebi.ac.uk/bioimaging-integrator-data/S-BIAD2606/a4a561bd-c7da-414d-812b-7631861cd559/3f98b9ca-5650-4da4-8bd8-5f7b01004e20.ome.zarr` |
| `EM04652_02` | `EM04652_02_slice015_SBFSEM_G0` | `https://livingobjects.ebi.ac.uk/bioimaging-integrator-data/S-BIAD2606/2c374c57-c049-4b70-9774-0ca687e798f3/6c22ba35-bb60-4905-b397-8c59ee376377.ome.zarr` |
| `EM04652_02` | `EM04652_02_slice015_SBFSEM_G1` | `https://livingobjects.ebi.ac.uk/bioimaging-integrator-data/S-BIAD2606/523bbb71-3b35-4628-85cc-e72c52b243de/84adb919-5ee6-43c2-8a86-0badf408ae19.ome.zarr` |
| `EM04652_02` | `EM04652_02_slice015_autoFl` | `https://livingobjects.ebi.ac.uk/bioimaging-integrator-data/S-BIAD2606/68d34be0-2f6d-40c6-aa54-9d94ae666b92/8e507ae6-4c14-49b1-85d7-0a9937caa63c.ome.zarr` |
| `EM04652_02` | `EM04652_02_slice015_resinHiTT` | `https://livingobjects.ebi.ac.uk/bioimaging-integrator-data/S-BIAD2606/9dcd02eb-c3f3-4f74-926c-fb17f94cc830/97cea204-5b1f-4188-a25d-d46b2549c0d4.ome.zarr` |
| `EM04652_02` | `EM04652_02_slice015_resinHiTT_SBFSEM_targeting_segmentation` | `https://livingobjects.ebi.ac.uk/bioimaging-integrator-data/S-BIAD2606/ea4489ef-98a7-4bce-884c-aa1cf80c8da1/e58d6a26-fa1f-42fa-bafb-8b5cb30a9a3d.ome.zarr` |
| `EM04654` | `EM04654_hydratedHiTT` | `https://livingobjects.ebi.ac.uk/bioimaging-integrator-data/S-BIAD2606/14151a5a-747f-40cc-8418-8fce0a7888da/e9075c8e-53ba-4308-a5e6-f34fa81993bd.ome.zarr` |
| `EM04654` | `EM04654_hydratedHiTT_glomeruli_segmentation` | `https://livingobjects.ebi.ac.uk/bioimaging-integrator-data/S-BIAD2606/8329ca83-b7f2-43cb-83ba-d0278bc9b44a/5bd7f517-5dfd-4410-a18e-0a900d1710ee.ome.zarr` |
| `EM04654` | `EM04654_slice009_CD16_side1_AF647` | `https://livingobjects.ebi.ac.uk/bioimaging-integrator-data/S-BIAD2606/182034dd-f499-40b8-afca-882ae16054d1/ec04c435-0836-4d8a-b28b-a23999597ae7.ome.zarr` |
| `EM04654` | `EM04654_slice009_CD16_side1_H33342` | `https://livingobjects.ebi.ac.uk/bioimaging-integrator-data/S-BIAD2606/b3fb84d3-538f-4077-b18f-11457e70d8ae/871c775c-3f41-4dd4-8e44-97fdfda06c6e.ome.zarr` |
| `EM04654` | `EM04654_slice009_CD16_side2_AF647` | `https://livingobjects.ebi.ac.uk/bioimaging-integrator-data/S-BIAD2606/d83b4336-d736-4a7e-bbe1-f58f448a0f81/16360717-a58a-4b1e-814d-eb90b9c5b1ae.ome.zarr` |
| `EM04654` | `EM04654_slice009_CD16_side2_H33342` | `https://livingobjects.ebi.ac.uk/bioimaging-integrator-data/S-BIAD2606/8c7bf774-3e22-48b7-96f9-2eb4a7c7343b/62b7ed15-dc68-4cf0-8ddf-2cfb67053ada.ome.zarr` |
| `EM04654` | `EM04654_slice009_autoFl` | `https://livingobjects.ebi.ac.uk/bioimaging-integrator-data/S-BIAD2606/9d124a65-543c-45f7-a7e9-dea2dabf4faa/e1d37c6a-4d63-4364-8adf-cf88d04c9e2a.ome.zarr` |
| `EM04654` | `EM04654_slice009_resinHiTT` | `https://livingobjects.ebi.ac.uk/bioimaging-integrator-data/S-BIAD2606/61eaa30c-60cb-4605-b582-dca68f70c5f1/b5da7f69-c95b-4112-a8a6-97235d12a9cf.ome.zarr` |
| `EM04654` | `EM04654_slice010_CD16_side1_AF647` | `https://livingobjects.ebi.ac.uk/bioimaging-integrator-data/S-BIAD2606/849c2230-bc48-4b09-b696-01836c692a99/3dcad669-cb7c-456c-b9d7-56f4009ea96b.ome.zarr` |
| `EM04654` | `EM04654_slice010_CD16_side1_H33342` | `https://livingobjects.ebi.ac.uk/bioimaging-integrator-data/S-BIAD2606/33e50722-7e5f-4e26-9822-331177fe1864/f561b7d3-737d-4888-8441-0e6aaa26acc4.ome.zarr` |
| `EM04654` | `EM04654_slice010_CD16_side2_AF647` | `https://livingobjects.ebi.ac.uk/bioimaging-integrator-data/S-BIAD2606/40aa6d4f-ebd2-4f54-94f3-916bef04dab3/c64c73fe-ecab-490b-8c35-1c39a15d6ee3.ome.zarr` |
| `EM04654` | `EM04654_slice010_CD16_side2_H33342` | `https://livingobjects.ebi.ac.uk/bioimaging-integrator-data/S-BIAD2606/72c88e50-e157-43b2-81c1-51783d631695/21a2a3b7-40d0-4f62-b10c-cd08005e49ff.ome.zarr` |
| `EM04654` | `EM04654_slice010_autoFl` | `https://livingobjects.ebi.ac.uk/bioimaging-integrator-data/S-BIAD2606/d68e6327-9112-4a40-83ea-7b555cf4130e/72f3ae01-aa77-4a47-9def-adf8a99b6b4a.ome.zarr` |
| `EM04654` | `EM04654_slice010_resinHiTT` | `https://livingobjects.ebi.ac.uk/bioimaging-integrator-data/S-BIAD2606/c853aec9-d446-4340-ad58-242e7dd13248/d66bf15f-110a-4c9c-9a2d-aa7df1eb8056.ome.zarr` |
| `EM04654` | `EM04654_slice011_CD16_side1_AF647` | `https://livingobjects.ebi.ac.uk/bioimaging-integrator-data/S-BIAD2606/a309eca9-8005-4b0b-8a5b-e32f1e7f5b35/c2f5e7a8-6a6a-4333-aa8d-5304e7eb2e9d.ome.zarr` |
| `EM04654` | `EM04654_slice011_CD16_side1_AF647-to_resinHiTT_TPS` | `https://livingobjects.ebi.ac.uk/bioimaging-integrator-data/S-BIAD2606/7e5e9540-340a-40a2-9779-469616d04475/b9c30bba-8ecd-4d36-b08d-07ba528b02b9.ome.zarr` |
| `EM04654` | `EM04654_slice011_CD16_side1_H33342` | `https://livingobjects.ebi.ac.uk/bioimaging-integrator-data/S-BIAD2606/3cda122c-e4e5-4988-9ec7-ccf947842dc9/0d866730-ed1a-449f-b9d8-8fd99d55e4bb.ome.zarr` |
| `EM04654` | `EM04654_slice011_CD16_side1_H33342-to_resinHiTT_TPS` | `https://livingobjects.ebi.ac.uk/bioimaging-integrator-data/S-BIAD2606/06b46f1d-e47c-4599-b3a9-fbae43f75eec/0731edb3-6e46-4e64-91fa-b09b7c08a79f.ome.zarr` |
| `EM04654` | `EM04654_slice011_CD16_side2_AF647` | `https://livingobjects.ebi.ac.uk/bioimaging-integrator-data/S-BIAD2606/712e8e51-1df8-4ca8-9473-8b2d65c8b22f/8c778e82-4e66-4314-b4f5-fcd84f65c1d2.ome.zarr` |
| `EM04654` | `EM04654_slice011_CD16_side2_AF647-to_resinHiTT_TPS` | `https://livingobjects.ebi.ac.uk/bioimaging-integrator-data/S-BIAD2606/13ff32aa-1727-4bbc-bc12-04ea4e297333/7fe03745-3c5c-43ad-a19e-ca93ec51c6a2.ome.zarr` |
| `EM04654` | `EM04654_slice011_CD16_side2_H33342` | `https://livingobjects.ebi.ac.uk/bioimaging-integrator-data/S-BIAD2606/edd1ae6c-867d-424d-9194-057e84dce81d/e4303913-4328-4442-ae83-3b2f942b365d.ome.zarr` |
| `EM04654` | `EM04654_slice011_CD16_side2_H33342-to_resinHiTT_TPS` | `https://livingobjects.ebi.ac.uk/bioimaging-integrator-data/S-BIAD2606/43536851-5e1e-4e65-9ddd-46a1c79f5c41/3a2118e2-8299-415d-bd2b-1f1c13baa44c.ome.zarr` |
| `EM04654` | `EM04654_slice011_SBFSEM_G0` | `https://livingobjects.ebi.ac.uk/bioimaging-integrator-data/S-BIAD2606/7c2b532c-4542-478a-a0cb-5f13177a7004/40304158-b7ab-486d-869d-7a05b55be4c0.ome.zarr` |
| `EM04654` | `EM04654_slice011_SBFSEM_G0_blood_cells_mask` | `https://livingobjects.ebi.ac.uk/bioimaging-integrator-data/S-BIAD2606/fb7e5b93-b675-4303-bdda-8bb34c536e23/f342fb04-783a-4bd4-b1ad-3e22cae63c66.ome.zarr` |
| `EM04654` | `EM04654_slice011_SBFSEM_G1` | `https://livingobjects.ebi.ac.uk/bioimaging-integrator-data/S-BIAD2606/ecdff653-015f-41f6-88fc-43ff0b59a928/76dd0f63-539a-44e1-9532-ddf733605493.ome.zarr` |
| `EM04654` | `EM04654_slice011_SBFSEM_G1_blood_cells_mask` | `https://livingobjects.ebi.ac.uk/bioimaging-integrator-data/S-BIAD2606/cdf05826-74fc-45b3-9cc5-ae8bcda5be0d/5561a44d-62d6-4337-a31b-e2565489754f.ome.zarr` |
| `EM04654` | `EM04654_slice011_autoFl` | `https://livingobjects.ebi.ac.uk/bioimaging-integrator-data/S-BIAD2606/1cb8e640-e94b-4edd-a051-e64d6e534cbc/ecb7c5d7-3dec-4698-b71f-4557c603d311.ome.zarr` |
| `EM04654` | `EM04654_slice011_resinHiTT` | `https://livingobjects.ebi.ac.uk/bioimaging-integrator-data/S-BIAD2606/8fd097dd-c538-4c89-8c95-9f00f841f7eb/5b16a311-46b7-4ba8-b192-01abac2f8ece.ome.zarr` |
| `EM04654` | `EM04654_slice011_resinHiTT_SBFSEM_targeting_segmentation` | `https://livingobjects.ebi.ac.uk/bioimaging-integrator-data/S-BIAD2606/9852c3c0-ab1f-467c-bdbb-25fc3b5d4472/9692c783-f56f-48ce-a25e-c19027b5995d.ome.zarr` |
| `EM04654` | `EM04654_slice012_CD16_side1_AF647` | `https://livingobjects.ebi.ac.uk/bioimaging-integrator-data/S-BIAD2606/cc39dfcf-2ba1-4fd6-a175-7b78d510f7cd/aa18f903-4109-4ca1-abfb-f8d44a93a2f7.ome.zarr` |
| `EM04654` | `EM04654_slice012_CD16_side1_H33342` | `https://livingobjects.ebi.ac.uk/bioimaging-integrator-data/S-BIAD2606/9fcbbe63-5961-4506-ac43-74d746eec7c8/6c5d0c52-c817-4556-ac84-0e2e637161bf.ome.zarr` |
| `EM04654` | `EM04654_slice012_CD16_side2_AF647` | `https://livingobjects.ebi.ac.uk/bioimaging-integrator-data/S-BIAD2606/ed4d0e1b-dd28-4b34-9063-194cc0f15b4e/b7a60455-8c59-4494-841c-2fc6760805dd.ome.zarr` |
| `EM04654` | `EM04654_slice012_CD16_side2_H33342` | `https://livingobjects.ebi.ac.uk/bioimaging-integrator-data/S-BIAD2606/391560b7-a029-4b60-81c4-39729a167d60/6c8092a4-680e-43eb-8dfb-f956a66a931e.ome.zarr` |
| `EM04654` | `EM04654_slice012_autoFl` | `https://livingobjects.ebi.ac.uk/bioimaging-integrator-data/S-BIAD2606/c86b94f2-0f15-4af8-b096-6c2ca08c19fa/8f0e042e-0d37-42ff-b0d5-4f99fcca3424.ome.zarr` |
| `EM04654` | `EM04654_slice012_resinHiTT` | `https://livingobjects.ebi.ac.uk/bioimaging-integrator-data/S-BIAD2606/772fedf9-f16d-422f-96c3-f6594600dea5/e054ceeb-04fd-4928-8e5c-5fc06437ddf2.ome.zarr` |

</details>

In `dataset.json`, each image source references its remote store through `ome.zarr.s3`, for example:

```json
"<source>": {
  "image": {
    "imageData": {
      "ome.zarr": {"relativePath": "images/<source>.ome.zarr"},
      "ome.zarr.s3": {"s3Address": "https://livingobjects.ebi.ac.uk/bioimaging-integrator-data/S-BIAD2606/<uuid>/<uuid>.ome.zarr"}
    }
  }
}
```

The `ome.zarr` entry lets MoBIE open a local copy of the data; `ome.zarr.s3` is used when the project is opened from GitHub.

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
