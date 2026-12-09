---
title: "Unit A"
# Illustrates a child unit overriding inherited parent/site values.
basics:
  bedrooms: 2
  baths:
    full: 1
    partial: 0
info:
  pets: false
  deposit: 0
unitLayout:
  levels: 2
  description: Two-level apartment with bedrooms upstairs
amenities:
  - Private balcony
---

Unit A inherits shared building details, while its explicit values override inherited values. The false pet value and zero deposit are intentional overrides.
