# WTDAM wind turbine inspection dataset

This public dataset pairs 10,853 inspection images with English translations of 24-field damage assessment reports. The study used the original Chinese reports. This release preserves the images, the training and test split (8,683 and 2,170 images, respectively), and the B1–B5 difficulty labels.

## Files

- `images/` and `annotations/` contain the images and individual English JSON reports.
- `dataset_train.json` and `dataset_test.json` contain ShareGPT conversations with relative image paths. The reports are also available as JSON Lines in `records/`.
- `prompts/` contains the annotation, fusion, difficulty assessment, and fine-tuning prompts.
- `metadata/` contains the field schema, file manifest, difficulty labels, and quality flags.

See [Image sources and reuse](RIGHTS_AND_SOURCES.md) for source information and reuse terms.

`checksums.sha256` records the original release. When verifying the data, skip the entries for `README.md` and `RIGHTS_AND_SOURCES.md`, which have since been updated.
