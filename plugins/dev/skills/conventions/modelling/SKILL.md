---
name: modelling
description: Use when designing a change, or writing or reviewing a type, class, struct or record for something the product is about, including one another system stores.
metadata:
  covers-files: ["**/*.rs", "**/*.py", "**/*.ts", "**/*.tsx", "**/*.js", "**/*.cs", "**/*.cpp", "**/*.h", "**/*.sh", "**/*.sql", "**/*.jsx", "**/*.mjs", "**/*.c", "**/*.cc", "**/*.hpp", "**/*.ps1"]
  loads-on: {write: src/order.rs}
  not-on: {write: README.md}
---

# Domain modelling

Owns how the things a product is about become types.

- Model each thing the product is about, such as an order, as one type, with the stages of its life as its state, even when another system stores it, so the domain can read it back and not only create it.

## Check

Check that each thing the product is about has one type, holding its life stages as state, including a thing another system stores.
