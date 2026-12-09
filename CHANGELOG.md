# Changelog

All notable changes to the Rental Property Schema are documented here.

## Unreleased

- Rename the rental's internal arrangement object from `layout` to `unitLayout`. Hugo reserves the top-level `layout` front matter key for template selection, so `unitLayout` is the canonical, Hugo-safe content field.
- Update the JSON Schema, canonical field documentation, and examples to use `unitLayout.levels` and `unitLayout.description`.
- This is a content-model compatibility change and should be released as Rental Property Schema v1.1.0. Existing content using the old `layout` field must be migrated.
