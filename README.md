# WTDAM English wind turbine inspection reports

This local package pairs 10,853 original wind turbine images with English
translations of their archived 24-field assessment reports. The original
8,683 training and 2,170 test examples, image bytes, split order, and
difficulty grades are preserved.

- `annotations/` contains the individual English JSON reports.
- `dataset_train.json` and `dataset_test.json` contain English ShareGPT system,
  user, and assistant messages. Their relative image paths point to `images/`.
- `records/` contains the same English report objects as JSON Lines.
- `metadata/field_schema.json` defines the English keys and canonical categories.
- `metadata/manifest.csv` links all files and stores original and English report hashes.
- `metadata/quality_flags.csv` records translated source-label exceptions.
- `checksums.sha256` verifies the packaged files.

The 24 English field names follow Table 1 and Appendices 1.1–1.2 of the
manuscript. The three additional fusion audit fields are outside the 24-field
records. For Image Quality, reports and scoring both use Low, Medium, and High.
The four archived aliases are normalized using the existing ordinal mapping. Insufficient visual evidence is a field-specific
abstention value where the schema permits it. Multi-label connectors preserve
the source relationship where it is expressed. Semicolons separate list items.

Controlled labels and keys use the same mapping across representations. Free
text was translated locally. The English edition is derived from the Chinese
archive used in the paper, and it does not represent a new training or scoring
run. Ambiguous and out-of-schema source values remain visible in English.
The original Chinese files and the translation model are separate from this
review package. See `RIGHTS_AND_SOURCES.md` for the source and rights status.
