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
- Define inheritance and derived search terms without tying the schema to Hugo's list/single presentation terminology or reserved front matter keys.
- Provide a consistent input model for PropertySuiteHQ themes and tools, including the Real Estate JSON-LD component.

## Relationship to other standards

Rental Property Schema is designed for a specific layer of the publishing workflow: the structured content an organization maintains for its own rental-property website. It is not intended to replace broader real-estate data-exchange standards, building ontologies, or search-engine structured-data vocabularies.

The following projects address related problems at different layers:

### Schema.org

[Schema.org](https://schema.org/) provides a vocabulary for describing entities and relationships on the web. Its [RealEstateListing](https://schema.org/RealEstateListing) type describes a real-estate listing page, while types such as [Apartment](https://schema.org/Apartment), [Accommodation](https://schema.org/Accommodation), and [Offer](https://schema.org/Offer) can describe the property and the offer to rent or sell it.

**How it differs:** Schema.org is an output vocabulary for publishing structured data on web pages, commonly as JSON-LD. It does not define a website's authoring model, Hugo front matter, or inheritance rules between site defaults, buildings, and rental units.

**How they fit together:** Rental Property Schema provides the source content model. A theme or integration can map that content to appropriate Schema.org types and properties when generating JSON-LD. The mapping is not necessarily one-to-one; it should reflect the meaning of the available content and avoid emitting unsupported or unknown values.

### RESO Data Dictionary

The [Real Estate Standards Organization (RESO) Data Dictionary](https://www.reso.org/data-dictionary/) standardizes real-estate data resources, fields, and lookup values to support consistent data exchange among multiple listing services, brokers, vendors, and other real-estate systems. It is designed for broad interoperability and includes a much wider range of fields and concepts than a typical property website needs.

**How it differs:** RESO is an industry data standard for real-estate systems and data exchange. Rental Property Schema is a compact content model for publishing residential rental information on websites. It does not implement the RESO Web API or claim RESO certification or conformance.

**How they fit together:** Some concepts may overlap, such as property characteristics, bedrooms, bathrooms, amenities, and listing information. A future integration could map selected fields between the two models when a real exchange use case exists. Similar field names should not be assumed to have identical definitions or semantics.

### RealEstateCore

[RealEstateCore](https://www.realestatecore.io/) is an open ontology for describing real estate, buildings, building systems, facilities, operations, and related data. It helps connect concepts across property management, building information modeling, building management systems, and IoT.

**How it differs:** RealEstateCore focuses on representing buildings and their operational and technical context. Rental Property Schema focuses on the content needed to describe and publish rental properties and rental offerings.

**How they fit together:** They may complement one another where a property website needs to publish selected building or facility information sourced from operational systems. Rental Property Schema does not attempt to model building automation, sensors, equipment, or a complete digital twin.

### Other rental-listing JSON schemas

Other projects publish JSON Schema definitions for rental listings, often to support data extraction, listing feeds, or a particular application. These can be useful references, but their field requirements and assumptions are specific to their intended use cases.

Rental Property Schema focuses on reusable website content, including the relationships between buildings, individual units, and grouped offerings, plus inheritance rules for shared information. It is not intended to be a universal rental-listing exchange format.

### Summary

| Project | Primary purpose | Relationship to Rental Property Schema |
| --- | --- | --- |
| Rental Property Schema | Website authoring model for rental-property content | Defines the source content structure |
| Schema.org | Structured data vocabulary for web pages and entities | A possible output target for JSON-LD |
| RESO Data Dictionary | Standardized real-estate data exchange | A possible mapping target for integrations |
| RealEstateCore | Building, facility, and operational ontology | Complementary for building and systems data |
| Other rental-listing schemas | Application-specific listing or extraction records | Related references, not assumed to be interchangeable |

These are complementary models, not interchangeable schemas. This project does not currently claim formal alignment, certification, or complete field-level equivalence with any of them. Any future mappings should be documented and tested as explicit integrations rather than changing the core content model solely to imitate another vocabulary.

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
