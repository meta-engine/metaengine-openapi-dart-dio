# Changelog

## [2.0.1]

Updates YamlDotNet to 18.1.2 for OpenAPI YAML parsing. See [GHSA-r5w3-c3gf-w53h](https://github.com/advisories/GHSA-r5w3-c3gf-w53h).

## [2.0.0]

Generated Dart clients decode integer JSON values for double fields, retain nullable list elements and omit absent query parameters. Distinct inline unions with conflicting names now use the owning model name as a prefix.

**Migration** Update imports and type references for renamed unions. For example, an order authorization error may use `OrdersAuthorize400DetailsItemUnion` in place of `DetailsItemUnion`.

## [1.0.2]

- Update the bundled Dart/Dio generator to 1.0.1.

## [1.0.1]

- Add an Orders example that generates and analyzes a Dio client.

## [1.0.0]

- Release the Dart Pub CLI with `MetaEngine.Dart.OpenApi.Dio` 1.0.0.
- Generate typed Dart/Dio clients and models from OpenAPI JSON or YAML files and HTTP(S) URLs.
- Configure Dio timeouts and OAuth2 refresh with client credentials or authorization code.
- Generate native HTTP QUERY requests with typed bodies from OpenAPI 3.2 query operations.
