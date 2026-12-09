# Rental Property Schema

A shared, Hugo-independent content model for PropertySuiteHQ rental-property themes and tools.

Rental Property Schema defines a consistent content model for rental properties, buildings, independently rentable units, and grouped rental offerings. It is intended to provide a common foundation for themes and supporting tools without tying the model to Hugo-specific implementation details.

## Status

**Current version: [v1.0.0](https://github.com/propertysuite-hq/rental-property-schema/releases/tag/v1.0.0)**

Version 1.0.0 establishes the initial canonical rental-property content model and its machine-readable JSON Schema. The project uses semantic versioning; changes to the model and validation contract are managed through pull requests and versioned releases.

- [Canonical schema documentation](SCHEMA.md)
- [JSON Schema validation file](schema/property-page.schema.json)
- [Implementation inventory and background](docs/implementation-inventory.md)
- [Examples](examples/)

## Goals

- Define a consistent vocabulary for rental properties, buildings, and independently rentable units.
- Support standalone properties, parent/building pages, individual units, and grouped offerings for equivalent units.
- Preserve useful content while avoiding unnecessary required fields.
- Keep site/business configuration separate from rental-property content.
- Define inheritance and derived search terms without tying the schema to Hugo's list/single layout terminology.
- Provide a consistent input model for PropertySuiteHQ themes and tools, including the Real Estate JSON-LD component.

## Related projects

- [Apartments Hugo theme](https://github.com/propertysuite-hq/apartment-theme)
- [Dwelling theme](https://github.com/propertysuite-hq/dwelling-theme)
- [Campus theme](https://github.com/propertysuite-hq/campus-theme)
- [Real Estate JSON-LD](https://github.com/propertysuite-hq/realestate-jsonld)

## Validation

The JSON Schema at [`schema/property-page.schema.json`](schema/property-page.schema.json) describes the supported rental-page front matter structure and can be used by editors, scripts, and CI workflows to validate content.

The JSON Schema validates an individual page's front matter. It does not evaluate Hugo page relationships or resolve inherited values across site defaults, buildings, and rental pages. Those behaviors are defined in [SCHEMA.md](SCHEMA.md) and implemented by consuming themes or tools.

## Development

Changes are developed through pull requests. Please consult [SCHEMA.md](SCHEMA.md) before proposing changes so that the canonical field definitions and inheritance rules remain consistent.

Releases are versioned and documented on the [GitHub Releases page](https://github.com/propertysuite-hq/rental-property-schema/releases).
