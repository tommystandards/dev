---
name: modelling
description: Use when designing a change, or writing or reviewing a type, class, struct or record for something the product is about, such as an item, order or session, including one another system stores, such as a GitHub issue.
metadata:
  always-on: true
---

# Domain modelling

Owns how the things a product is about become types.

- Model each thing the product is about as one type. The stages of its life, such as draft, open and closed, are its state, never separate types.
- Give it that type even when another system stores it, such as an issue on GitHub, so the domain can read it back and not only create it.

## Check

Check that each thing the product is about has one type, holding its life stages as state, including a thing another system stores.
