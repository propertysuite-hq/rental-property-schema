# Implementation Field Inventory

**Status:** Working inventory — review required  
**Purpose:** Record the fields and content relationships present in the current implementations before proposing a canonical rental-property schema.

This document describes observed implementation behavior. It does not declare that every field is current, desirable, or part of the future schema. Field names and casing are preserved as found in source.

## Sources reviewed

| Implementation | Role in the product family | Evidence reviewed |
|---|---|---|
| General Rental Reference | Existing general rental-property site; reference for Dwelling | Content front matter, site parameters, listing/detail templates, gallery, amenities/basic/additional-info partials |
| Student Rental Reference | Existing student rental site; reference for Campus | Content front matter, site parameters, detail template, JSON-LD partial |
| Apartments Hugo Theme | Existing commercial theme; reference product and Apartment Reference Site implementation | README, apartment archetype, apartment detail layout, pricing partial |
| Real Estate JSON-LD | Shared structured-data component | README and unit/property partials |

The reference implementation sites contain substantially overlapping property content. The same representative property examples were found in both sites. The student site additionally has page-level `meta.title` and `meta.description` on some content.

## 1. Current property-content fields

### Common page metadata and editorial fields

| Field | Observed use | Notes / status |
|---|---|---|
| `title` | Human-readable property, building, or unit title | Core Hugo page metadata; retain concept |
| `date` | Present in many reference implementation content files | Hugo content metadata; not a rental-domain attribute |
| `draft` | Present on some reference implementation pages | Hugo publishing control |
| `aliases` | Legacy URL paths | Hugo redirect support; site migration concern, not property schema |
| `meta.title` | Student site SEO title | Site/theme SEO convention; differs from Apartments theme's documented `seoTitle` |
| `meta.description` | Student site SEO description | Same distinction as above |
| `summary` | Apartments theme lead/card/JSON-LD summary; JSON-LD component reads it | Not consistently used in reference implementation examples |
| `description` | Apartments theme supports a description fallback for metadata/body | Distinct from `summary` in implementation |
| `subtitle` | Apartments theme visible subtitle | Presentation field |
| `video` | reference implementation page-level video URL | reference implementation template supports it; may be an optional media field |
| `tags` | reference implementation search/related-content matching; JSON-LD keywords; Apartments theme JSON-LD keywords | Semantics are mixed; see section 5 |

### Physical characteristics

| reference implementation field | Apartments / JSON-LD field | Observed meaning |
|---|---|---|
| `basics.beds` | `bedrooms` | Bedroom count |
| `basics.baths` | `baths.full` + `baths.partial` | reference implementation sometimes stores a decimal total (e.g. 1.5); Apartments stores full and partial counts separately |
| `basics.half-bath` | `baths.partial` | reference implementation legacy spelling; not consistently used |
| `info.occupancy` | `occupancy` | Maximum/permit occupancy in examples |
| — | `kitchens` | Apartments theme quick-facts field |
| — | `level` | Apartments theme quick-facts label rendered as “Layout” |
| — | `type` | Apartments archetype sets this to `apartments`; JSON-LD component also uses `type` as schema.org @type override. These are different concepts and should not be conflated. |

**Important mismatch:** reference implementation's `basics.baths` can be a decimal total, whereas the Apartments theme and standalone JSON-LD component model full and partial bathrooms separately. The canonical representation needs to be explicit about whether it stores a total, components, or both (with one derived).

### Features and property details

| Field | Observed use | Notes |
|---|---|---|
| `amenities` | reference implementation list of features/conveniences; parent and child lists are unioned for display | Structured list currently used for display |
| `parking` | reference implementation list of parking arrangements; parent and child lists are unioned for display | Separate from amenities in current templates |
| `features` | Apartments theme list displayed in a Features section | Similar concept to amenities, but not necessarily identical in intended use |
| `tags` | Additional descriptive terms; sometimes overlaps amenities/parking | Used by reference implementation related-content logic and search; also JSON-LD keywords |
| `info.deposit` | reference implementation deposit; can fall back to parent/site default in the detail partial | Monetary value in examples; site-level defaults also exist |
| `deposit` | Apartments theme deposit | Pricing-related field |
| `info.pets` | reference implementation boolean | False/true semantics need care; current template's `default` fallback can make explicit false difficult to use as an override |
| `occupancy` / `info.occupancy` | Maximum occupancy | Different nesting between implementations |
| `semesterRate` / `semester_rate` | Apartments theme pricing partial | Student-oriented pricing field; partial accepts multiple key spellings |
| `rate_period` / `ratePeriod` | Apartments theme pricing period, defaulting to semester | Potentially generalizable as a period enum, but current theme is semester-focused |
| `currency` | Apartments theme pricing partial | Optional; defaults to USD |
| `combo` | Apartments archetype | Present in archetype; actual usage not yet established |
| `layout` | Apartments archetype | Present in archetype; actual usage not yet established |

### Media, comparison, and supporting content

| Field / mechanism | Observed use | Notes |
|---|---|---|
| Page-bundle image resources | reference implementation and Apartments theme | Images are attached to the page or page bundle, not described by a single frontmatter field |
| `main.jpeg` | reference implementation templates look for parent and/or page resource by this conventional filename | Current parent/child behavior differs between reference implementation sites |
| `gallery` | Apartments theme list of gallery image references | Separate from automatic page resources |
| `floorplans` | Apartments theme list of `filename`, `caption` (README example also has `alt`) | Apartment-specific presentation/media concept |
| `faq` | Apartments theme list of `question` and `answer` | Optional content block |
| `unitsCompare` | Apartments theme links to related units using `url` and `title` | Comparison/navigation feature |
| `aliases` | reference implementation legacy URLs | Not media or property domain data |

## 2. Content relationships and observed structures

The current sites do not use one consistent file/folder pattern. The schema should describe the underlying entities and relationships without requiring customers to reorganize their Hugo content into one prescribed bundle layout.

### A. Standalone rental property

Example: General Rental Reference `content/houses/sample-property/index.md`.

- One page describes one house offered as a rental.
- The page carries the physical characteristics, amenities, parking, deposit, pet policy, occupancy, tags, and optional video.
- Images live in the page bundle.
- This is the simplest property/listing case.

### B. Building with separately described units

Example: `content/apartments/sample-building/_index.md` plus `unit-a.md`, `unit-b.md`, and `unit-c.md`.

- The parent page describes the building and shared amenities/parking/deposit/pet policy.
- Child pages represent apartments.
- Child unit pages carry their own beds/baths and descriptive content.
- reference implementation templates merge parent and child amenities and parking for display.
- Basic facts are read from the child page only.
- The detail template uses a parent `main.jpeg` as a lead image, but the gallery reads only the current page's image resources.
- Parent descriptive body content is not currently included in the unit detail page (the template contains a comment noting this gap).

### C. One address/building with multiple rental sides or units

Example: `content/houses/sample-building/_index.md` with `unit-a.md` and `unit-b.md`.

- Parent represents the shared building/address and has building-level facts and shared amenities.
- Child pages represent the two separately identifiable sides.
- The parent currently has `basics` and `info` values that may describe the building, an individual side, or a shared/representative value; child pages in this example do not have structured facts.
- The user has clarified that the two halves can be rented independently and parking is shared.
- The data model should support shared property/building facts and independent rental offerings without forcing every child to repeat shared data.

### D. One listing representing several similar units

Example: `content/apartments/sample-building/units-3-6.md`.

- One page describes a group of units (3–6) sharing beds, baths, occupancy, amenities, and descriptive details.
- Aliases point several historical unit URLs to the same page.
- This should not be mistaken for one physical unit; it is a grouped listing/offer for multiple similar units.

### E. Standalone listing represented by a flat content file

Example: `content/duplexes/105-107-kelly.md`.

- A flat Markdown file may represent a listing for a duplex.
- It has tags and aliases but no structured facts in the reviewed example.
- Do not require page bundles or child pages for all properties.

## 3. Parent/child inheritance behavior currently implemented

The current reference implementation behavior is implemented in individual templates rather than defined as a formal schema contract:

- Amenities: parent + child arrays are combined with Hugo's `union`.
- Parking: parent + child arrays are combined with Hugo's `union`.
- Deposit: child `info.deposit`, else parent `info.deposit`, else site-level `params.deposit`.
- Pets: child `info.pets` falls back to parent `info.pets` using Hugo's `default`; this can fail to preserve an explicit false override.
- Occupancy: child `info.occupancy` falls back to child `basics.beds`; parent occupancy is not used in this partial.
- Beds/baths: basic-info partial reads only the current page's `basics`.
- Images: parent main image can be used as a lead image; gallery displays current page resources only. reference implementation Student also checks for a child `main.jpeg`; General Rental Reference does not.

These are observed implementation details, not recommendations. The canonical model should distinguish inheritance rules from the raw fields themselves and define how explicit false, zero, empty, and absent values behave.

## 4. Apartments theme-specific fields

The Apartments theme currently supports a richer, more student/apartment-focused presentation:

- `subtitle`, `summary`, `description`, `seoTitle`, `cardTitle`
- `bedrooms`, `baths.full`, `baths.partial`, `occupancy`
- `semesterRate` (or accepted snake/lowercase variants), `deposit`, `currency`, `rate_period`
- `features`
- `gallery`
- `floorplans` (image filename, caption, optional alt text)
- `faq`
- `kitchens`, `level`
- `unitsCompare`
- `type`, `layout`, `combo` (archetype fields; usage needs further verification)

The README explicitly describes the theme as a product for apartment communities and multi-unit residential listings. These fields should inform optional capabilities of the shared model, but student-specific pricing or presentation should not be forced into the general rental model.

## 5. Tags, amenities, parking, and features

Current code gives these fields overlapping responsibilities:

- `amenities` and `parking` are structured lists displayed in separate sections by reference implementation.
- `features` is the Apartments theme's displayed list.
- `tags` participates in reference implementation search/related-content matching and is used as JSON-LD keywords. In the reference implementation source, it often repeats values already present in amenities or parking (e.g. “Washer/Dryer”, “Off Street Parking”).
- The reference implementation Student JSON-LD partial combines parent/child tags and amenities for `amenityFeature`, while its `keywords` output reads the current page's tags only.

A possible direction to discuss (not yet adopted): retain structured fields as the source of truth and treat explicit tags as additional descriptive/search terms. A theme could derive searchable terms from amenities, parking, and selected structured values without requiring authors to duplicate them in `tags`. Tags need not be displayed as badges. Search/SEO value should come from useful content and indexable pages, not from emitting a large keyword list.

## 6. Site configuration versus property content

The reference implementation `config/_default/params.yaml` files contain site/business-level values, including:

- `contact.phone_number`, `contact.email`, `contact.address`
- `contact.form.action`, `contact.form.method`, `contact.form.enable`
- `contact.hours`, `contact.days`
- site `description`, `meta.title`
- site-level `deposit` default
- theme/search settings such as `lunrSearch`, `hideAuthor`, `featureImage`, `mainSections`

The standalone JSON-LD component expects site-level `contact.phone` and `contact.address.street/city/state/zip/country`, plus `propertyType`. This differs from the reference implementation config shape. These are business/site configuration concerns, not per-listing content fields. The schema should define property content separately from site/business identity and JSON-LD configuration.

## 7. JSON-LD field mapping observations

The standalone Real Estate JSON-LD component currently reads a flat model:

- `summary`
- `bedrooms`
- `baths.full`, `baths.partial`
- `occupancy`
- `tags`
- `type` (schema.org type override)
- page-bundle images

The Apartments theme has its own local JSON-LD partials with similar flat fields.

The reference implementation Student local JSON-LD partial instead reads nested `basics.beds`, `basics.baths`, `info.occupancy`, `info.pets`, `info.deposit`, and combines parent/child tags and amenities. It also derives Apartment vs House from the top-level content section and emits a parent ApartmentComplex relationship for child listings.

This reinforces the need to agree on the canonical content vocabulary and entity relationships before changing JSON-LD. The JSON-LD mapping should be a separate specification: canonical rental fields map to Schema.org types/properties, but the content schema should not simply copy Schema.org naming.

## 8. Preliminary candidate concepts (not decisions)

The following concepts appear across the current implementations and should be evaluated for the shared model:

1. **Property / building** — the physical building or property that may contain one or more rentable spaces.
2. **Rental unit / space** — an independently identifiable portion that can be offered separately.
3. **Listing / rental offering** — the public-facing listing; may represent one unit or a group of equivalent units.
4. **Shared features** — amenities, parking, images, and descriptive information associated with the parent property/building.
5. **Unit-specific features** — values that differ for a particular unit.
6. **Rental terms** — rent amount, deposit, currency, rate period, pet policy, occupancy, and availability where known.
7. **Media** — page images, galleries, floorplans, video, and alt/caption metadata.
8. **Search metadata** — explicit tags and derived searchable values.

A critical unresolved question is whether the physical property and the public rental offering should be modeled as distinct concepts. This matters for a building where units can be leased separately, where the entire building may also be offered as one rental, or where a page represents several similar units.

## 9. Open questions for review

Please review these before we freeze field names or publish a schema version:

1. **Entity model:** Should we explicitly distinguish a physical property/building, a rentable unit/space, and a public listing/offer? This seems to fit the observed cases better than treating every Hugo page as a “property,” but it adds conceptual structure.
2. **Whole-property availability:** For a multi-unit building, should the model allow the building itself to be offered as one rental, in addition to (or instead of) separate units? We need to represent the real-world possibility without requiring it for every building.
3. **Grouped listings:** Should one listing be allowed to represent a set/range of equivalent units (as in units 3–6), while preserving the fact that it is multiple units rather than a single unit?
4. **Bathrooms:** Should canonical data use `baths.full` and `baths.partial` (with total derived), or a single decimal total such as `1.5`? The current implementations disagree.
5. **Bedrooms and naming:** Should the canonical field be `bedrooms` or `basics.beds`? A clear, consistent field matters more than preserving either historical shape indefinitely.
6. **Features:** Should `amenities` be the canonical term, with `features` treated as an older/theme-specific alias? Should parking remain its own field?
7. **Tags:** Confirm whether tags are additional search terms only, while search indexes can derive terms from structured property fields.
8. **Rental terms:** Do we want to define rent/pricing and availability in the initial schema even when a site does not publish those values? Apartments has semester pricing; reference implementation examples primarily show deposit and pet policy.
9. **Pet policy:** Is a boolean sufficient, or should the model allow a policy such as allowed, not allowed, case-by-case, or unknown? Should pet deposit be a separate amount?
10. **Inheritance:** Should shared property/building values be inherited by units by default, with explicit unit overrides? How should false, zero, empty arrays, and null mean “override” versus “inherit”?
11. **Media inheritance:** Should building-level photos be available to a unit gallery by default, or only when explicitly referenced? Should shared and unit-specific photos be distinguishable?
12. **SEO fields:** Should page-level SEO remain Hugo/theme presentation metadata rather than part of the rental-property schema? We should also normalize the difference between `meta.title` and `seoTitle` separately.
13. **Apartments-specific fields:** Which of `kitchens`, `level`, `combo`, `layout`, `floorplans`, `faq`, and `unitsCompare` are reusable content concepts versus theme presentation features?
14. **Legacy compatibility:** Should themes temporarily accept legacy field aliases during migration, or should migration scripts convert content once and themes support only the canonical names?

## 10. Next inventory work

This first pass focuses on representative content and the key templates. Before drafting the canonical schema, the inventory should be expanded to:

- Scan all Markdown front matter in both reference implementation sites and report field frequency and value-shape variations (including rare/legacy fields).
- Inspect the full Apartments theme templates/partials and the Apartment Reference Site consuming-site content to distinguish fields actually used from archetype/documentation-only fields.
- Review all JSON-LD call sites and actual site configuration shapes.
- Add sanitized examples for standalone properties, multi-unit buildings, an individual unit, and grouped units only after the entity model is agreed.

No production content or theme repositories have been changed as part of this inventory.
