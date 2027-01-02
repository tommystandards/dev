---
name: modelling
description: Use when designing a change, or writing or reviewing a type, class, struct or record for something the product is about, including one another system stores.
metadata:
  covers-files: ["**/*.rs", "**/*.py", "**/*.pyi", "**/*.ts", "**/*.tsx", "**/*.mts", "**/*.cts", "**/*.js", "**/*.jsx", "**/*.mjs", "**/*.cjs", "**/*.vue", "**/*.svelte", "**/*.cs", "**/*.fs", "**/*.razor", "**/*.c", "**/*.cc", "**/*.cpp", "**/*.cxx", "**/*.h", "**/*.hh", "**/*.hpp", "**/*.hxx", "**/*.ixx", "**/*.go", "**/*.java", "**/*.kt", "**/*.kts", "**/*.scala", "**/*.swift", "**/*.m", "**/*.mm", "**/*.rb", "**/*.php", "**/*.dart", "**/*.ex", "**/*.exs", "**/*.lua", "**/*.sh", "**/*.bash", "**/*.ps1", "**/*.sql", "**/*.proto", "**/designs/**/*.md"]
  loads-on: {write: src/order.rs}
  not-on: {write: README.md}
---

# Domain modelling

Owns how the things a product is about become types.

- Model each thing the product is about, such as an order, as one type, with the stages of its life as its state, even when another system stores it, so the domain can read it back and not only create it.

## Check

Check that each thing the product is about has one type, holding its life stages as state, including a thing another system stores.
