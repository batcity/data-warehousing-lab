# star schema

## Overview

A star schema is a - [dimensional modeling](../README.md) schema type where a central fact table containing numerical measurements is connected directly to denormalized dimension tables containing descriptive attributes, optimized for fast analytical read queries

## When to Use

- 

## Pros

- 

## Cons

- 

## Example

```mermaid
flowchart TD
    F[(Fact Table: Sales)]
    D1[(Dimension: Customer)]
    D2[(Dimension: Date)]
    D3[(Dimension: Product)]
    D4[(Dimension: Location)]

    F -->|customer_id| D1
    F -->|date_id| D2
    F -->|product_id| D3
    F -->|location_id| D4
```

