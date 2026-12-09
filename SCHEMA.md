# Rental Content Model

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

**Availability direction:** A rental is treated as available unless it is explicitly marked unavailable. Listings remain published and discoverable when unavailable. The optional `availability` object supports `status: available` or `status: unavailable`. The optional `available_from` date is only used with `status: unavailable`.

## 2. Hugo presentation is not schema

Hugo's **list** and **single** are presentation/layout concepts:

- A parent/building page commonly uses a list layout to show child rental units.
- An individual unit commonly uses a single layout.
- A standalone rental can use a single layout without a parent.
- A grouped offering may be rendered using whichever layout best presents that site's content.

Do not add schema values such as `list` or `single` to describe the kind of rental entity. Themes decide layouts from content relationships and their own presentation rules.

## 3. Canonical field listing

This model uses optional structured fields. Customers should only provide information they collect and choose to publish.

| Field | Type | Meaning |
|---|---|---|
| `title` | string | Visible page title and heading (`h1`) |
| `seo.title` | string | Optional HTML document title override |
| `seo.description` | string | Optional meta description override |
| `basics.bedrooms` | non-negative integer | Number of bedrooms represented by this page |
| `basics.baths.full` | non-negative integer | Number of full bathrooms |
| `basics.baths.partial` | non-negative integer | Number of partial bathrooms |
| `features` | string array | Tenant-friendly descriptive statements |
| `amenities` | string array | Structured amenities and characteristics |
| `parking` | string array | Structured parking arrangements |
| `tags` | string array | Additional descriptive/search terms |
| `info.pets` | boolean | Whether pets are permitted, subject to the site's stated policy |
| `info.occupancy` | non-negative integer | Maximum permitted occupancy, when known |
| `deposit` | object | Optional deposit terms |
| `rates` | object array | Optional published rental rates |
| `availability` | object | Optional availability status and future date |
| `featured` | boolean | Optional editorial promotion flag; defaults to false and is not inherited |
| `unitLayout.levels` | positive integer | Number of internal levels within the rental |
| `unitLayout.description` | string | Optional description of the internal arrangement |
| `floor` | string or number | Physical floor/location within the building |
| `floorplans` | object array | Optional floorplan images and unit associations |
| `units` | array | Physical unit identifiers represented by a grouped offering |
| `unitsCompare` | object array | References to comparable rental pages |

Hugo metadata such as `date`, `draft`, and `aliases` remains governed by Hugo and the consuming site. Site/business identity and configuration are separate from rental-page content.

### Naming and value notes

- Use `basics.bedrooms`, not legacy `basics.beds` or a flat `bedrooms` field.
- Use `basics.baths.full` and `basics.baths.partial` for separate counts. Do not store decimal bathroom totals as canonical data; derive totals for display when needed.
- `title` supplies the visible page heading. `seo.title` and `seo.description` independently override the HTML document title and meta description; each can be omitted and receive sensible theme-generated defaults.
- `features` are readable, tenant-facing statements (for example, “A large living room for entertaining”). `amenities` are structured characteristics (for example, dishwasher or washer/dryer). `parking` remains separate.
- `info.pets` is a simple optional boolean. `false` means pets are not permitted; `true` means pets are permitted subject to the site's actual policy. An omitted value inherits where configured.
- `featured` is an optional editorial flag, defaults to `false`, and is not inherited. It is independent of availability; a listing can be featured even when unavailable, though a site may choose not to promote it.
- Keep maximum occupancy at `info.occupancy`.
- A grouped offering may include a `units` array of actual physical identifiers. Values need not be consecutive; do not replace this with a count or inferred range.
- All fields are optional unless a nested object is supplied, in which case its required members are described below.

The internal arrangement fields use the Hugo-safe parent key `unitLayout`. The shorter name `layout` is reserved by Hugo for selecting a page template and must not be used for rental content front matter.

These are the agreed canonical names and meanings for the initial shared model. Legacy field aliases and migration handling will be addressed separately.

## 4. Inheritance and merge behavior

Resolve inherited values from least specific to most specific:

1. Site defaults
2. Parent building
3. Individual rental unit

A more specific scalar value replaces the inherited value. An omitted value inherits from the next less-specific level.

- **Scalar values** such as `info.occupancy`, deposit, pet permission, availability, and other single values replace inherited values.
- **Additive lists** such as `features`, `amenities`, and `parking` combine values from site → building → rental, removing duplicates. A list at a more specific level adds values; it does not clear inherited values.
- An empty list contributes no additional values. Since it has no effect, omit empty lists rather than including them.
- **Explicit false and zero are values.** For example, `info.pets: false` must override a parent value of `true`, and a zero-valued amount must not be mistaken for a missing value.
- `tags` are supplemental search terms. Effective search terms can be derived from explicit tags and inherited structured data.

The theme must distinguish an omitted value from an explicitly supplied `false` or `0`; generic truthiness/default behavior must not erase those overrides.

## 5. Tags and search

`tags` is a supplemental field for descriptive terms that do not already have a suitable structured field. The effective search collection can be derived from:

- Explicit `tags`
- `amenities`
- `parking`
- Selected structured facts where useful to the site's search experience (for example, bedroom count or pet permission)

Do not require duplicate values in front matter. Search tags do not have to be rendered as visible badges. This is a discovery/filtering convenience, not a claim that a large keyword list independently improves SEO.

## 6. Optional rates and deposits

Pricing is optional. Omit `rates` when no rates are published. When supplied, `rates` is an array so a rental can publish more than one rate option.

Each rate has:

- `amount`: numeric amount
- `period`: the duration covered by the rate (for example, `month` or `semester`)
- `basis`: what the amount applies to (for example, `per_person` or `per_unit`)

Example:

```yaml
rates:
  - amount: 450
    period: month
    basis: per_person
  - amount: 4000
    period: semester
    basis: per_person
```

Currency can default from site configuration (for example, USD); it does not need to be repeated on every rate initially. The period describes the duration covered, not a particular calendar semester or date range.

A deposit is separate from rent rates and is an optional single object. When specified, it requires `type`, `amount`, `period`, and `basis`.

Fixed deposit example:

```yaml
deposit:
  type: fixed
  amount: 500
  period: one_time
  basis: per_unit
```

Rent-multiple deposit example:

```yaml
deposit:
  type: rent_multiple
  amount: 1
  period: month
  basis: per_unit
```

Initially supported deposit types are `fixed` and `rent_multiple`. Percentage-based deposits are not part of the initial model. Both rates and deposits inherit from site → building → rental, with more-specific values replacing inherited values.

## 7. JSON-LD relationship

This content model is not intended to copy Schema.org field names. The JSON-LD component should map canonical fields to the appropriate Schema.org types and fields. For example, bedroom and full/partial bathroom values can be mapped to structured-data fields without making Schema.org naming the frontmatter vocabulary.

Site/business identity (company name, contact details, postal address, and business-level Schema.org type) remains site configuration, separate from an individual rental page.

## 8. Shared rental-page capabilities

These capabilities can be useful across rental themes; they are not limited to the Apartments theme.

- **Layout and floor:** `unitLayout.levels` describes the number of internal levels within a rental. `unitLayout.description` optionally describes the arrangement. `floor` identifies the rental's physical floor/location within its building. These are separate concepts.
- **Floorplans:** Use an optional `floorplans` array. Each entry represents one image and can include `units` (an optional array of physical unit identifiers), `filename`, `caption`, and optional `alt`. Multiple entries may reference the same units, such as separate ground- and second-floor drawings. If `units` is omitted, the floorplan applies to the rental page/offering as a whole. The floor/level can be identified in the caption; a separate structured floor/level field on each entry is not needed initially.
- **Comparisons:** The existing `unitsCompare` field is the starting point for a shared comparison capability. Each entry references another rental page by `url`. An optional `title` supplies a display label; if omitted, the theme uses the referenced page's `title`. The theme should retrieve selected information from the referenced page rather than requiring authors to duplicate it. Comparisons can link rentals within the same building or across buildings and locations.
- **Media inheritance:** Building-level page-bundle images are automatically included in child rental galleries. Rental-specific page-bundle images are added to the inherited building images. This initial behavior does not require authors to duplicate image references in front matter.
- **FAQs:** FAQ content is not part of the initial shared schema. The field was observed in the Apartments theme, but no practical use case has been established. It remains a possible future theme capability and can be revisited when a real need arises.

Kitchen details do not need a separate structured section initially. Use `amenities` for individual items such as appliances and `features` for tenant-friendly descriptions.

## 9. Not defined yet

The following areas are intentionally outside the initial model or still need implementation-level decisions:

- Exact allowed values and presentation labels for rate `period` and `basis`.
- Whether site-wide media inheritance has a practical use case. Building-to-rental image inheritance is agreed.
- Exact comparison display fields and presentation. The reference format and title fallback are agreed.
- Gallery integration strategy: whether the standalone Gallery & Lightbox should be consumed as a Hugo Module or included as a vendored/copy-based component.
- JSON-LD mapping from the canonical rental fields to Schema.org.
- Legacy field conversion details and the migration plan for existing content. The direction is to migrate the Apartments theme to a new version and then update Apartment Reference Site, rather than retain permanent support for competing legacy field names.
- Whether `combo` from the Apartments archetype represents a reusable content concept or a theme-specific presentation detail.

FAQ schema is deferred because no actual use case has been identified; it is not an open requirement for the initial model.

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
