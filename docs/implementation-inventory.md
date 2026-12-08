# Implementation Field Inventory

**Status:** Working inventory — review required  
**Purpose:** Record the fields and content relationships present in the current implementations before proposing a canonical rental schema.

This document describes observed implementation behavior. It does not declare that every field is current, desirable, or part of the future schema. Field names and casing are preserved as found in source.

## Sources reviewed

| Implementation | Role in the product family | Evidence reviewed |
|---|---|---|
| General Rental Reference | Existing general rental site; reference for Dwelling | Content front matter, site parameters, listing/detail templates, gallery, amenities/basic/additional-info partials |
| Student Rental Reference | Existing student rental site; reference for Campus | Content front matter, site parameters, detail template, JSON-LD partial |
| Apartments Hugo Theme | Existing commercial theme; reference product and Apartment Reference Site implementation | README, apartment archetype, apartment detail layout, pricing partial |
| Real Estate JSON-LD | Shared structured-data component | README and unit/building partials |
| Gallery & Lightbox | Shared Hugo gallery component | Tool page, repository README, v1.0.0 release, and current gallery implementations in reference implementation and Apartments/Apartment Reference Site |

The reference implementation sites contain substantially overlapping rental content. The same representative rental examples were found in both sites. The student site additionally has page-level `meta.title` and `meta.description` on some content.

### Development lineage

The implementations are successive generations in one development history, not unrelated examples:

1. General Rental Reference was developed first.
2. Student Rental Reference followed, adapting and extending the General Rental Reference implementation for student rentals.
3. Apartment Reference Site followed; its development led to the reusable commercial Apartments theme.

Differences between these implementations may represent intentional improvements or legacy conventions. Review useful capabilities across all generations rather than treating the newest implementation as automatically canonical. Apartment Reference Site is particularly useful for understanding the transition from a one-off site to reusable theme architecture.

## 1. Current rental-content fields

### Common page metadata and editorial fields

| Field | Observed use | Notes / status |
|---|---|---|
| `title` | Human-readable rental, building, or unit title | Core Hugo page metadata; retain concept |
| `date` | Present in many reference implementation content files | Hugo content metadata; not a rental-domain attribute |
| `draft` | Present on some reference implementation pages | Hugo publishing control |
| `aliases` | Legacy URL paths | Hugo redirect support; site migration concern, not rental schema |
| `meta.title` | Student site SEO title | Legacy SEO override; canonical direction is `seo.title` |
| `meta.description` | Student site SEO description | Legacy SEO override; canonical direction is `seo.description` |
| `summary` | Apartments theme lead/card/JSON-LD summary; JSON-LD component reads it | Not consistently used in reference implementation examples |
| `description` | Apartments theme supports a description fallback for metadata/body | Distinct from `summary` in implementation |
| `subtitle` | Apartments theme visible subtitle | Presentation field |
| `video` | reference implementation page-level video URL | reference implementation template supports it; may be an optional media field |
| `tags` | reference implementation search/related-content matching; JSON-LD keywords; Apartments theme JSON-LD keywords | Semantics are mixed; see section 5 |

### Physical characteristics

| reference implementation field | Apartments / JSON-LD field | Observed meaning |
|---|---|---|
| `basics.beds` (legacy) | `bedrooms` | Bedroom count; canonical field is `basics.bedrooms` |
| `basics.baths` (legacy total) | `baths.full` + `baths.partial` | reference implementation sometimes stores a decimal total (e.g. 1.5); Apartments stores full and partial counts separately. Canonical fields are `basics.baths.full` and `basics.baths.partial`. |
| `basics.half-bath` | `baths.partial` | reference implementation legacy spelling; not consistently used |
| `info.occupancy` | `occupancy` | Maximum/permit occupancy in examples |
| — | `kitchens` | Apartments theme quick-facts field |
| — | `level` | Apartments theme quick-facts label rendered as “Layout” | Legacy ambiguous field; canonical concepts are `layout.levels`, `layout.description`, and `floor` |
| — | `type` | Apartments archetype sets this to `apartments`; JSON-LD component also uses `type` as schema.org @type override. These are different concepts and should not be conflated. |

**Canonical direction:** Use `basics.bedrooms` for bedroom count and `basics.baths.full` / `basics.baths.partial` for separate bathroom counts. This aligns the nested `basics` structure while preserving the established distinction between full and partial bathrooms. Do not store a decimal bathroom total as canonical data; derive a total when needed. Legacy `basics.beds` and decimal `basics.baths` values will need migration/compatibility handling.

### Features and rental details

| Field | Observed use | Notes |
|---|---|---|
| `amenities` | reference implementation list of characteristics/conveniences; parent and child lists are unioned for display | Canonical structured list for amenities |
| `parking` | reference implementation list of parking arrangements; parent and child lists are unioned for display | Separate from amenities in current templates |
| `features` | Apartments theme list displayed in a Features section | Canonical tenant-friendly descriptive statements, distinct from structured amenities |
| `tags` | Additional descriptive terms; sometimes overlaps amenities/parking | Used by reference implementation related-content logic and search; also JSON-LD keywords |
| `info.deposit` | reference implementation legacy deposit | Migrates to the canonical top-level `deposit` object |
| `deposit` | Apartments theme deposit | Legacy representation; migrate to the canonical deposit object |
| `info.pets` | reference implementation boolean | Canonical direction is optional top-level `pets`; explicit false must override inherited true |
| `occupancy` / `info.occupancy` | Maximum occupancy | Different nesting between implementations |
| `semesterRate` / `semester_rate` | Apartments theme pricing partial | Legacy rate fields; migrate to `rates` entries |
| `rate_period` / `ratePeriod` | Apartments theme pricing period, defaulting to semester | Legacy period field; migrate to each `rates` entry's `period` |
| `currency` | Apartments theme pricing partial | Site-level currency default is preferred; no per-rate currency required initially |
| `combo` | Apartments archetype | Present in archetype; actual usage not yet established |
| `layout` | Apartments archetype | Present in archetype; actual usage not yet established |

### Media, comparison, and supporting content

| Field / mechanism | Observed use | Notes |
|---|---|---|
| Page-bundle image resources | reference implementation and Apartments theme | Images are attached to the page or page bundle, not described by a single frontmatter field |
| Gallery & Lightbox component | Shared standalone Hugo component in `propertysuite-hq/gallery-lightbox`, released as v1.0.0 | Supports responsive grid or carousel presentation, optional Fancybox lightbox, page-bundle resources, captions, and alt text. Current installation docs describe copying partials, shortcode, CSS, and CDN assets into a site; it is not currently documented as a Hugo Module. |
| `main.jpeg` | reference implementation templates look for parent and/or page resource by this conventional filename | Current parent/child behavior differs between reference implementation sites |
| `gallery` | Apartments theme list of gallery image references | Separate from automatic page resources; the shared Gallery & Lightbox component accepts an image list and page resources |
| `floorplans` | Apartments theme list of `units`, `filename`, and `caption` (the example also has `alt`) | Multiple images can reference the same physical units to show different floors/levels |
| `faq` | Apartments theme list of `question` and `answer` | Observed but unused; no practical use case established, deferred from initial schema |
| `unitsCompare` | Apartments theme links to related units using `url` and optional `title` | Shared comparison capability; title falls back to referenced page title |
| `aliases` | reference implementation legacy URLs | Not media or rental-domain data |

## 2. Content relationships and observed structures

The current sites do not use one consistent file/folder pattern. The schema should describe the underlying entities and relationships without requiring customers to reorganize their Hugo content into one prescribed bundle layout.

### A. Standalone rental

Example: General Rental Reference `content/houses/sample-property/index.md`.

- One page describes one house offered as a rental.
- The page carries the physical characteristics, amenities, parking, deposit, pet policy, occupancy, tags, and optional video.
- Images live in the page bundle.
- This is the simplest rental/listing case.

### B. Building with separately described units

Example: `content/apartments/sample-building/_index.md` plus `unit-a.md`, `unit-b.md`, and `unit-c.md`.

- The parent page describes the building and shared amenities/parking/deposit/pet policy.
- Child pages represent apartments.
- Child unit pages carry their own beds/baths and descriptive content.
- reference implementation templates merge parent and child amenities and parking for display.
- Basic facts are read from the child page only.
- The detail template uses a parent `main.jpeg` as a lead image, but the gallery reads only the current page's image resources.
- The General Rental Reference and reference implementation Student gallery partials currently implement their own image-resource grids using older hugo-easy-gallery styling/lightbox conventions; each site also has a shortcode with additional directory/inner-content behavior.
- The shared Gallery & Lightbox tool provides a reusable grid/carousel implementation with optional lightbox. Its current documented API expects an image list with filename/caption/alt values and page resources. Integration should preserve useful reference implementation behavior, especially automatic discovery of page-bundle images, rather than requiring needless front matter duplication.
- Parent descriptive body content is not currently included in the unit detail page (the template contains a comment noting this gap).

### C. One address/building with multiple rental sides or units

Example: `content/houses/sample-building/_index.md` with `unit-a.md` and `unit-b.md`.

- Parent represents the shared building/address and has building-level facts and shared amenities.
- Child pages represent the two separately identifiable sides.
- The parent currently has `basics` and `info` values that may describe the building, an individual side, or a shared/representative value; child pages in this example do not have structured facts.
- The user has clarified that the two halves can be rented independently and parking is shared.
- The data model should support shared building facts and independent rental offerings without forcing every child to repeat shared data.

### D. One page representing a group or type of similar units

Examples:
- reference implementation content: `content/apartments/sample-building/units-3-6.md`, representing several similar apartments.
- Apartment Reference Site: pages grouped by apartment type, such as all 1-bedroom units or all 2-bedroom units. The existing `units` front matter value is an array of physical unit numbers (for example, `1`, `2`, `4`, `5`, `7`, `8`, `10`, `11`, and `13`), not merely a count or a continuous range.

- One page can describe multiple physical units that share the characteristics important to prospective tenants.
- The grouping may be based on a unit-number range (such as units 3–6) or a reusable unit type (such as 1-bedroom apartments).
- This is an intentional content and marketing pattern, not merely a shortcut or an incomplete set of individual unit pages.
- A grouped page must not imply that several physical units are one unusually large unit.
- Separate pages are useful when units differ materially in features, floor plan, photos, rental terms, availability, or tenant-selection requirements. There is no requirement to create an individual page for every physical unit when the units are equivalent.
- The schema should support grouped offerings without requiring a separate content record for every physical unit. Apartment Reference Site provides an existing example of a `units` array identifying the physical unit numbers represented by the grouped offering; unit numbers can be non-consecutive. The unit type can be derived from other content information or site organization when needed; no additional unit-type field is required at this stage. A count can be derived from the `units` array, so no separate count field is needed. Availability counts are not needed for current clients and are out of scope.

### E. Standalone listing represented by a flat content file

Example: `content/duplexes/105-107-kelly.md`.

- A flat Markdown file may represent a listing for a duplex.
- It has tags and aliases but no structured facts in the reviewed example.
- Do not require page bundles or child pages for all rentals.

## 3. Parent/child inheritance behavior currently implemented

The current reference implementation behavior is implemented in individual templates rather than defined as a formal schema contract:

- Amenities: parent + child arrays are combined with Hugo's `union`.
- Parking: parent + child arrays are combined with Hugo's `union`.
- Features: canonical behavior is additive inheritance alongside amenities and parking.
- Deposit: child `info.deposit`, else parent `info.deposit`, else site-level `params.deposit`.
- Pets: child `info.pets` falls back to parent `info.pets` using Hugo's `default`; this can fail to preserve an explicit false override.
- Occupancy: child `info.occupancy` falls back to child `basics.beds`; parent occupancy is not used in this partial.
- Beds/baths: basic-info partial reads only the current page's `basics`.
- Images: parent main image can be used as a lead image; gallery displays current page resources only. reference implementation Student also checks for a child `main.jpeg`; General Rental Reference does not.

These are observed implementation details, not recommendations. The agreed direction for the canonical model is site defaults → parent building → individual rental unit. A more specific value overrides an inherited value. Scalar values replace inherited values; list behavior is field-specific and is expected to combine shared and local amenities/parking. Explicit `false` and `0` are meaningful overrides and must never be treated as missing.

Lists are additive across site → building → rental. An empty list contributes no values and does not clear inherited values; omit empty lists because they add nothing.

## 4. Existing Apartments theme fields and reusable capabilities

The Apartments theme currently demonstrates several useful rental-page capabilities. They should not be classified as exclusive to apartments simply because this theme introduced them. Its gallery partials use Swiper and Fancybox-style lightbox integration; the standalone Gallery & Lightbox component was extracted from the Apartments theme as a reusable, theme-independent implementation. Apartment Reference Site is the real-world implementation used to validate this gallery behavior.

- `subtitle`, `summary`, `description`, `seoTitle`, `cardTitle`
- `bedrooms`, `baths.full`, `baths.partial`, `occupancy`
- `semesterRate` (or accepted snake/lowercase variants), `deposit`, `currency`, `rate_period`
- `features`
- `gallery`
- `floorplans` (image filename, caption, optional alt text)
- `faq` (observed field; deferred because no practical use case has been established)
- `kitchens`, `level`
- `unitsCompare`
- `type`, `layout`, `combo` (archetype fields; usage needs further verification)

These fields are useful evidence for capabilities that can be shared across rental themes:

- Kitchen details do not need a separate schema section initially; use `amenities` for specific items and `features` for tenant-friendly descriptions.
- `layout.levels`: number of internal levels within a rental.
- `layout.description`: optional human-readable description of the rental's internal arrangement.
- `floor`: physical floor/location of the rental within its building, distinct from its internal layout.
- `floorplans`: optional array of floorplan images. Each entry has `filename`, `caption`, and optional `alt`; optional `units` is an array of physical unit identifiers. Multiple entries may reference the same units to show separate floors/levels. When `units` is omitted, the entry applies to the rental page/offering as a whole. The floor/level can be stated in the caption; no separate structured floor/level field is needed initially.
- `faq`: observed in the Apartments theme, but no practical use case has been established. It is deferred and is not part of the initial shared schema.
- `unitsCompare`: comparison links to other rental pages. Each entry requires `url`; optional `title` overrides the referenced page title, which is used when no title is supplied. The theme should retrieve selected information from the target page instead of duplicating it. Comparisons can connect rentals within or across buildings and locations.

The existing field names and exact structures still need to be normalized. Student-oriented pricing remains optional and must not be forced into every rental model.

## 5. Tags, amenities, parking, and features

Current code gives these fields overlapping responsibilities:

- `amenities` and `parking` are structured lists displayed in separate sections by reference implementation.
- `features` is the Apartments theme's displayed list.
- `tags` participates in reference implementation search/related-content matching and is used as JSON-LD keywords. In the reference implementation source, it often repeats values already present in amenities or parking (e.g. “Washer/Dryer”, “Off Street Parking”).
- The reference implementation Student JSON-LD partial combines parent/child tags and amenities for `amenityFeature`, while its `keywords` output reads the current page's tags only.

Agreed direction: retain structured fields as the source of truth and treat explicit tags as additional descriptive/search terms. Themes/search tools can derive searchable terms from amenities, parking, and selected structured values without requiring authors to duplicate them in `tags`. Tags need not be displayed as badges. Search/SEO value should come from useful content and indexable pages, not from emitting a large keyword list.

## 6. Site configuration versus rental content

The reference implementation `config/_default/params.yaml` files contain site/business-level values, including:

- `contact.phone_number`, `contact.email`, `contact.address`
- `contact.form.action`, `contact.form.method`, `contact.form.enable`
- `contact.hours`, `contact.days`
- site `description`, `meta.title`
- site-level `deposit` default
- theme/search settings such as `lunrSearch`, `hideAuthor`, `featureImage`, `mainSections`

The standalone JSON-LD component expects site-level `contact.phone` and `contact.address.street/city/state/zip/country`, plus a site-level JSON-LD type override. This differs from the reference implementation config shape. These are business/site configuration concerns, not per-rental content fields. The schema should define rental content separately from site/business identity and JSON-LD configuration.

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

This reinforces the need to agree on the canonical content vocabulary and entity relationships before changing JSON-LD. The JSON-LD mapping should be a separate specification: canonical rental fields map to Schema.org types and fields, but the content schema should not simply copy Schema.org naming.

## 8. Agreed model direction and remaining design work

The following decisions have been established through review and should guide the first schema draft:

1. **Inheritance:** Resolve defaults in this order: site defaults → parent building → individual rental unit. A more specific value overrides inherited values. Scalar values such as deposit replace the inherited value. Shared and unit-specific amenities/parking are combined. Explicit `false` and `0` must override inherited values; they are not equivalent to missing values.
2. **Bedrooms and bathrooms:** Use `basics.bedrooms` instead of legacy `basics.beds`. Use `basics.baths.full` and `basics.baths.partial` as separate non-negative counts. Do not use a decimal bathroom total as canonical data; derive a total when needed.
3. **Features and search terms:** Keep amenities and parking as separate structured fields. Explicit `tags` are additional descriptive/search terms, not a place to duplicate amenities or parking. Themes/search tools can derive effective search terms from explicit tags plus amenities and parking (and selected structured facts). Tags do not need to be displayed as badges.
4. **Pricing:** Pricing is optional. If an amount is supplied, its period (for example, monthly or semester) and basis (for example, per person or per unit) must also be identified. Period and basis are separate concepts. The model must not require owners to publish rates or assume one pricing arrangement. Exact field names and allowed values remain to be designed against actual use cases.
5. **Grouped units:** A page may intentionally represent multiple equivalent physical units, including a group by unit-number range or by unit type (for example, all 1-bedroom apartments). Apartment Reference Site already uses `units` as an array of actual physical unit numbers for a grouped offering; the values may be non-consecutive. Separate physical-unit pages are appropriate when differences matter to prospective tenants, but are not mandatory for equivalent units.
6. **Parent and child pages:** A parent building page can group child rental units and hold shared information. The parent is not automatically a rentable offering; offering the whole building must be represented explicitly if that capability is later needed.
7. **Building and rental relationship:** A building and a rental are distinct concepts, but a physical space can be both. A standalone house can be a building and the rental offered to tenants. A building may also contain multiple independently offered rentals. A rental page can represent one rentable space or a grouped offering; a separate rental-offering entity is not needed for the current model. Whole-building offers alongside separately rentable units are not a current requirement and will not be designed into the initial model.
8. **Availability:** A rental is assumed available unless explicitly marked otherwise. Listings should remain published and discoverable when unavailable, since prospective tenants may be considering future terms. The exact field name and status values remain open.
9. **Hugo presentation:** Hugo list and single are layout/presentation concepts, not schema entity types. A parent/group page may use a list layout to present child units; an individual rental unit may use a single layout. A standalone rental can use a single layout without a parent. A grouped offering may have its own presentation, but the schema should not encode Hugo layout names as domain fields.
10. **Floorplans:** Use an optional `floorplans` array. Each entry represents one image and may include `units` (an optional array of physical unit identifiers), `filename`, `caption`, and `alt`. Multiple entries may reference the same units to show different floors/levels. If `units` is omitted, the floorplan applies to the rental page/offering as a whole. Identify the floor/level in the caption; no separate structured floor/level field is needed initially.

The following concepts remain candidates for further design, rather than settled schema fields:

- The exact availability field name and supported status values. The behavior agreed so far is documented above.
- The canonical pricing structure, including period (such as month or semester) and basis (such as per person or per unit), without requiring any one arrangement.
- Pet policy beyond the existing boolean representation, including case-by-case policies and pet deposits.
- Whether site-wide media inheritance has a practical use case. Building-level page-bundle images are agreed to appear automatically in child rental galleries, combined with rental-specific images.
- Gallery integration strategy: whether the standalone Gallery & Lightbox should be consumed as a Hugo Module or included as a vendored/copy-based component, and how themes can customize presentation while reusing its behavior.
- SEO field normalization is agreed: use `seo.title` and `seo.description` as independent optional overrides; the visible `title` remains the page heading.
- FAQ content is deferred because no practical use case has been established. Comparison behavior is agreed: retain `unitsCompare`, require `url`, use optional `title` with fallback to the referenced page title, and retrieve selected target-page information rather than duplicating it. Comparisons can span buildings and locations. Floorplans have an agreed array structure. Kitchen details do not need a separate section initially. The agreed layout/floor distinction is `layout.levels`, `layout.description`, and `floor`.
- Whether `combo` and `layout` represent reusable content concepts or theme presentation details.
- Legacy alias support and migration strategy.

## 8A. Candidate concepts from the initial inventory

The following concepts appear across the current implementations and should be evaluated for the shared model:

1. **Building** — the physical building that may contain one or more rentable spaces.
2. **Rental unit / space** — an independently identifiable portion that can be offered separately.
3. **Listing / rental offering** — the public-facing listing; may represent one unit or a group of equivalent units.
4. **Shared features** — amenities, parking, images, and descriptive information associated with the parent building.
5. **Unit-specific features** — values that differ for a particular unit.
6. **Rental terms** — rent amount, deposit, currency, rate period, pet policy, occupancy, and availability where known.
7. **Media** — page images, galleries, floorplans, video, and alt/caption metadata.
8. **Search metadata** — explicit tags and derived searchable values.

The agreed direction is that a building and a rental are distinct concepts, while a physical space can be both. A rental page may represent one space or a group of equivalent spaces. Whole-building offers alongside separately rentable units are not a current requirement.

## 9. Remaining schema decisions

Only unresolved decisions belong in this section. Resolved decisions are recorded in [Agreed model direction](#8-agreed-model-direction-and-remaining-design-work) and should not remain as open questions.

1. **Availability implementation details:** The canonical optional `availability` object has status `available` or `unavailable`; `available_from` is optional and applies only when status is unavailable. Omitted availability means available. Listings remain published and discoverable when unavailable.
2. **Feature migration:** Convert existing content to the distinct roles: tenant-facing descriptive `features`, structured `amenities`, separate `parking`, and supplemental/derived `tags`.
3. **Pricing implementation details:** Use optional `rates` array entries with `amount`, `period`, and `basis`. Use a separate optional `deposit` object with `type`, `amount`, `period`, and `basis`; initial types are `fixed` and `rent_multiple`. Exact allowed period/basis values can be refined against real examples.
4. **Pet policy:** Keep optional `pets` as a boolean initially. More detailed restrictions can be described in `features` or page content; revisit richer structure only when needed.
5. **Empty-list inheritance:** Resolved: lists are additive; an empty list contributes no values and does not clear inherited values. Omit empty lists.
6. **Media inheritance:** Resolved for building images: all building-level page-bundle images are automatically included in child rental galleries, with rental-specific images added. Site-wide media inheritance remains unconfirmed.
7. **SEO metadata:** Resolved: optional `seo.title` and `seo.description` independently override HTML metadata; `title` remains the visible page heading.
8. **Reusable rental-page capabilities:** Comparison behavior is resolved using `unitsCompare` entries with required `url` and optional `title`; the referenced page title is the fallback. FAQ content is deferred, not an initial schema requirement. Floorplans and layout/floor semantics are defined above.
9. **Legacy migration:** The preferred approach is to migrate the Apartments theme in a new version and then update Apartment Reference Site to that version, rather than maintain permanent support for competing legacy field names. Exact field-by-field conversion work follows the finalized schema.

## 10. Follow-up work

Tasks that can be completed independently should be tracked as GitHub issues rather than kept as discussion bullets in this PR. The likely follow-ups are a complete frontmatter frequency scan, a deeper Apartments/Apartment Reference Site implementation audit, a JSON-LD mapping and call-site review, and integration of the shared Gallery & Lightbox component into General Rental Reference and reference implementation Student. Create those issues when we are ready to take them on, and link them back to this PR.

No production content or theme repositories have been changed as part of this inventory.

