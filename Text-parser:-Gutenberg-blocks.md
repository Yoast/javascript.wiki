[draft]

## Data available in the analysis 

For all supported blocks, the following data is sent to the analysis:
- `attributes`
  - `content`: The main HTML-content of the block (e.g. paragraph, heading content).
  - any other block-specific attributes, see below
- `clientId`: locally unique block identifier, used for e.g. markings.
- `name`: type of block, e.g. `core/paragraph` for Gutenberg paragraphs.

Additional supported/unsupported attributes for specific block types are listed below.

✅...supported
🚫...not supported

## Supported block types
- image
  - ✅ `alt`: 
  - 🚫 `caption`: 
- paragraph
- heading
  - ✅ `level`: Heading level, used in single-H1-assessment. 
