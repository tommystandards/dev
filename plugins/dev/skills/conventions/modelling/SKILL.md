---
name: modelling
description: Use when designing a change, or writing or reviewing a type, class, struct or record for something the product is about, including one another system stores.
metadata:
  always-on: true
---

# Domain modelling

Owns how the things a product is about become types.

- Model each thing the product is about as one type, holding the stages of its life as its state, never as separate types.
- Give it that type even when another system stores it, so the domain can read it back and not only create it.

## Check

Check that each thing the product is about has one type, holding its life stages as state, including a thing another system stores.
