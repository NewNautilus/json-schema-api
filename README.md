[JSON Schema API](https://apify.com/lazymac/json-schema-api?fpr=data)

# JSON Schema API

Generate JSON schemas from data, validate JSON, diff schemas, convert to TypeScript/mock data/docs, merge schemas, and extract from OpenAPI specs.

## Input

- `tool` (string): Tool — `generate_schema`, `validate_json`, `diff_schemas`, `schema_to_typescript`, `schema_to_mock`, `merge_schemas`, `schema_to_docs`, `extract_openapi`
- `data` (object): Data to generate schema from or validate
- `schema` (object): JSON Schema for validation/conversion
- `schemaA`, `schemaB` (object): Schemas for diff
- `schemas` (array): Array of schemas to merge
- `spec` (string): OpenAPI spec to extract from
- `title` (string): Title for generated schema or docs

## Output

Returns generated schema, validation results, diff, TypeScript types, mock data, documentation, or extracted schemas.