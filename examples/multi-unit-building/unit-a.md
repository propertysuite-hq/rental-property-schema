---
title: "Unit A"
# Illustrates a child unit overriding inherited parent/site values.
basics:
  bedrooms: 2
  bathrooms:
    full: 1
    partial: 0
info:
  pets: false
  deposit: 0
amenities:
  - Private balcony
---

Unit A inherits shared building details, while its explicit values override inherited values. The false pet value and zero deposit are intentional overrides.
