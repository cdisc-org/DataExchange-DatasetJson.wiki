## Validation using Node.js
To validate Dataset-JSON files using Node.js, library ajv can be used.
Install ajv-cli using the instructions from the ajv [repository](https://github.com/ajv-validator/ajv-cli):

`npm install -g ajv-cli`

#### Validate a single dataset

`ajv -s schema/dataset.schema.json -d adsl.json`

#### Validate multiple datasets using the [find](https://man7.org/linux/man-pages/man1/find.1.html) util (for *nix systems)

`find folderWithJsonFiles -name "*.json" -exec ajv --strict=false -s schema/dataset.schema.json -d {} \;`