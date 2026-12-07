# Rental Property Schema

A shared, Hugo-independent content model for PropertySuiteHQ rental-property themes and tools.

This repository is being developed from real implementations in the General Rental Reference, Student Rental Reference, and Apartments theme projects. The initial work is an evidence-based field inventory and a set of design questions; it is not yet a finalized schema or a compatibility promise.

## Status

The schema is under discovery and review. See [the implementation inventory](docs/implementation-inventory.md) for the current findings and open decisions.

No theme or site should migrate to a new field model until the schema decisions are reviewed and agreed.

## Goals

- Define a consistent vocabulary for rental properties, buildings, and independently rentable units.
- Preserve useful existing content and avoid requiring fields customers do not have.
- Keep site/business configuration separate from property content.
- Provide a stable input model for Dwelling, Campus, Apartments, and the Real Estate JSON-LD component.
- Document migration and compatibility paths before changing existing sites.

## Related implementations

- [Apartments Hugo theme](https://github.com/propertysuite-hq/apartment-theme)
- [Dwelling theme](https://github.com/propertysuite-hq/dwelling-theme)
- [Campus theme](https://github.com/propertysuite-hq/campus-theme)
- [Real Estate JSON-LD](https://github.com/propertysuite-hq/realestate-jsonld)
- General Rental Reference and Student Rental Reference are private reference sites used to validate real-world content patterns.

## Development

Work through changes in pull requests. The schema version and machine-readable validation contract will be introduced only after the field model and examples are agreed.