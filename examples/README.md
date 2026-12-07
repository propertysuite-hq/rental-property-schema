# Hugo content examples

These examples use Hugo's content organization so the relationships are visible in the filesystem.

```text
examples/
├── standalone-property/
│   └── index.md
├── multi-unit-building/
│   ├── _index.md
│   ├── unit-a.md
│   └── unit-b.md
└── grouped-unit-type/
    └── index.md
```

- `standalone-property/index.md` is a standalone leaf bundle.
- `multi-unit-building/_index.md` is a branch bundle. Its child Markdown pages represent rental units within the building.
- `grouped-unit-type/index.md` is one page representing multiple equivalent physical units grouped by type.

The YAML front matter demonstrates the proposed shared fields. The prose after the front matter explains the content role; these are illustrative examples, not a required customer folder structure.
