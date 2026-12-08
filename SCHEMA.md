# Rental Content Model — Draft

**Status:** Provisional proposal for review  
**Schema maturity:** Pre-release; field names and semantics may change  
**Scope:** Rental page front matter shared by PropertySuiteHQ themes and tools

This document defines the first proposed canonical vocabulary based on the reviewed General Rental Reference, Student Rental Reference, Apartments theme, and Apartment Reference Site use cases. It is Hugo-independent in meaning, even though the initial implementation is intended for Hugo content front matter.

## 1. Content page patterns

The model must support these patterns without requiring customers to reorganize their content:

- **Standalone rental:** One page describes one rentable house, apartment, duplex, or other space.
- **Parent building:** A page groups related child rental units and stores information shared by those units. The parent is not automatically available for rent as a whole.
- **Individual rental unit:** A page describes one independently identifiable rentable space.
- **Grouped rental offering:** One page describes multiple equivalent physical units. The grouping may be by a unit-number range (for example, units 3–6) or by unit type (for example, all 1-bedroom apartments, as on Apartment Reference Site).

A grouped offering is not one oversized physical unit. It is acceptable to use one page when the units share the characteristics prospective tenants need to compare. Create individual pages when meaningful differences in features, floor plan, media, rental terms, availability, or tenant selection make that useful. The schema does not require a page or record for every physical unit.

A building and a rental are distinct concepts, but a physical space may be both. A standalone house, for example, is a building that can itself be offered as a rental. A building may also contain multiple rentals offered independently. The content model should support building-level information and rental-level information without requiring separate pages or records in every case. A rental can represent one rentable space or a grouped offering; a separate “rental offering” entity is not needed for the current model.

**Availability direction:** A rental is treated as available unless it is explicitly marked otherwise. Listings may remain published and discoverable even when they are not currently available, since they can help prospective tenants plan for a future term. The exact availability field representation remains open.

## 2. Hugo presentation is not schema

Hugo's **list** and **single** are presentation/layout concepts:

- A parent/building page commonly uses a list layout to show child rental units.
- An individual unit commonly uses a single layout.
- A standalone rental can use a single layout without a parent.
- A grouped offering may be rendered using whichever layout best presents that site's content.

Do not add schema values such as `list` or `single` to describe the kind of rental entity. Themes decide layouts from content relationships and their own presentation rules.

## 3. First canonical field proposal

The first draft uses a small set of structured fields and preserves the useful separation already present in the source sites.

| Field | Type | Meaning |
|---|---|---|
| `basics.bedrooms` | non-negative integer | Number of bedrooms represented by this page |
| `basics.baths.full` | non-negative integer | Number of full bathrooms |
| `basics.baths.partial` | non-negative integer | Number of partial bathrooms |
| `amenities` | string array | Features and conveniences associated with the rental/unit |
| `parking` | string array | Parking arrangements; kept separate from amenities |
| `info.deposit` | non-negative number | Deposit amount, when known and published |
| `info.pets` | boolean | Whether pets are permitted, using the current source model |
| `info.occupancy` | non-negative integer | Maximum permitted occupancy, when known |
| `tags` | string array | Additional descriptive/search terms not already represented by structured fields |

All fields are optional. A site should not need to provide data it does not collect or publish. Hugo page metadata such as `title`, `date`, `draft`, and `aliases` remains governed by Hugo and the consuming site.

### Naming notes

- Use `basics.bedrooms` rather than the legacy `basics.beds` or top-level `bedrooms`.
- Use `basics.baths.full` and `basics.baths.partial` for separate full and partial bathroom counts. Do not store a decimal bathroom total as canonical data; derive a total for display or structured-data output.
- Keep deposit, pet permission, and occupancy under `info` in this first draft to retain a clear grouping of rental-specific information.
- Keep `amenities` and `parking` separate. Do not require customers to repeat those values in `tags`.

These are the agreed canonical names for the initial shared model. Legacy field aliases and migration handling will be addressed separately.

## 4. Inheritance and merge behavior

Resolve inherited values from least specific to most specific:

1. Site defaults
2. Parent building
3. Individual rental unit

A value explicitly set at a more specific level takes precedence over the inherited value.

- **Scalar values** such as bedroom count, occupancy, deposit, or pet permission replace the inherited value.
- **Amenities and parking** combine inherited parent values with values specific to the unit, de-duplicating equivalent entries. A theme may define display ordering, but should not silently discard either source.
- **Explicit false and zero are values.** For example, `info.pets: false` must override a parent value of `true`, and `info.deposit: 0` must override a non-zero inherited deposit. Template truthiness/default helpers must not treat these as absent.
- **Missing values** inherit from the next less-specific level.

The behavior of an explicitly empty amenities/parking array is not yet settled. It must be defined before implementations use an empty array to mean either “clear inherited values” or “no local additions.”

## 5. Tags and search

`tags` is a supplemental field for descriptive terms that do not already have a suitable structured field. The effective search collection can be derived from:

- Explicit `tags`
- `amenities`
- `parking`
- Selected structured facts where useful to the site's search experience (for example, bedroom count or pet permission)

Do not require duplicate values in front matter. Search tags do not have to be rendered as visible badges. This is a discovery/filtering convenience, not a claim that a large keyword list independently improves SEO.

## 6. Optional pricing

Pricing is optional and must not be required by the shared content model. If a price is supplied, its period and pricing basis must also be identified; a bare amount is ambiguous.

Keep these concepts separate:

- **Period:** how long the price covers or how often it recurs, such as `month` or `semester`.
- **Basis:** what the amount applies to, such as `per_person` or `per_unit`.

For example, a monthly per-person rate and a semester per-unit rate are different arrangements. Do not assume every rental publishes pricing, or that all prices are monthly, semester-based, or per person.

A candidate structure is:

```yaml
pricing:
  amount: 450
  currency: USD
  period: month
  basis: per_person
```

This is illustrative, not yet a finalized schema contract. The allowed period and basis values, support for ranges or multiple rate options, and the treatment of deposits remain to be agreed after reviewing actual use cases across Apartments, Dwelling, and Campus. The existing Apartments fields (`semesterRate`, `rate_period`, `deposit`, and related aliases) should be handled as a migration/compatibility concern, not copied wholesale into the common model.

## 7. JSON-LD relationship

This content model is not intended to copy Schema.org field names. The JSON-LD component should map canonical fields to the appropriate Schema.org types and fields. For example, bedroom and full/partial bathroom values can be mapped to structured-data fields without making Schema.org naming the frontmatter vocabulary.

Site/business identity (company name, contact details, postal address, and business-level Schema.org type) remains site configuration, separate from an individual rental page.

## 8. Shared rental-page capabilities

These capabilities should be available to rental themes generally, rather than being reserved for the Apartments theme. Their final field names and presentation details still need to be specified:

- **Kitchen details:** No separate kitchen section is planned initially. Use `amenities` for specific items (such as appliances) and `features` for tenant-friendly descriptions.
- **Layout and floor:** Keep a rental's internal layout separate from its location within a building. `layout.levels` is the number of internal levels within the rental; `layout.description` is an optional human-readable description of the arrangement. `floor` identifies the rental's physical floor/location within the building.
- **Floorplans:** Use an optional `floorplans` array. Each entry represents one floorplan image and can include `units` (an optional array of physical unit identifiers), `filename`, `caption`, and `alt`. Multiple entries may reference the same units—for example, separate ground- and second-floor drawings for the same apartments. If `units` is omitted, the floorplan applies to the rental page/offering as a whole. Each image has its own caption and alt text. The floor or level can be identified in the caption; a separate structured floor/level field is not needed initially.
- **FAQs:** reusable question-and-answer content for a rental or building.
- **Comparisons:** references to other rental pages that should be presented as comparable alternatives. A theme can resolve those references and display selected information from each target page, rather than requiring authors to duplicate that information.

The existing Apartments theme's `unitsCompare` demonstrates the comparison use case. The shared model should support comparisons across units in the same building and across rentals in different buildings or locations. Comparisons can support internal navigation and help visitors discover relevant alternatives.

## 9. Not defined yet

The following areas remain open and should not be inferred from this draft:

- Exact availability field name and supported status values.
- General pricing structure and rate periods.
- Richer pet policies and pet deposits.
- Media inheritance and shared-gallery behavior.
- SEO metadata conventions.
- Exact field names and reference format for FAQs and shared comparisons.
- Legacy field aliases and migration strategy.

## 10. Hugo content examples

The [examples directory](examples/) uses a Hugo-like content tree to make page relationships explicit:

```text
examples/
├── standalone-rental/
│   └── index.md
├── multi-unit-building/
│   ├── _index.md
│   ├── unit-a.md
│   └── unit-b.md
└── grouped-unit-type/
    └── index.md
```

- `standalone-rental/index.md` is a standalone rental.
- `multi-unit-building/_index.md` is the parent branch bundle; `unit-a.md` and `unit-b.md` are child rental-unit pages.
- `grouped-unit-type/index.md` represents multiple equivalent apartments grouped by type.

These are illustrative Hugo content examples, not a required folder structure for customers or a migration prescription.
