# Spinekraft · Spatial Design

**Public taxonomy preview · In development**

Geometric studies, architecture and product design with explicit spatial structure. This page presents the planned creative workflow and taxonomy. Taxonomy and workflow design are being validated; the generative application is not publicly released. No model checkpoints, weights or inference access are distributed here.

## Taxonomy map

```mermaid
flowchart TD
  P["Spinekraft · Spatial Design"]
  P --> F0["Geometric Studies"]
  P --> F1["Architecture"]
  P --> F2["Product & Furniture Design"]
  P --> F3["Pattern & Surface Systems"]
  P --> F4["Scale Models & Mockups"]
  F0 --> V1["Primitive Composition"]
  F0 --> V2["Polyhedral Study"]
```

The branches show creative families. The two leaves illustrate variants of the first family, not the complete catalog.

## How the planned workflow is organized

```mermaid
flowchart LR
  A[Project] --> B[Family & variant]
  B --> C[View & style]
  R[Optional reference image] --> D[Reference roles]
  C --> E[Prompt composition]
  D --> E
  E --> F[Text-to-image or image-to-image plan]
```

- **Text-to-image:** describe the creative intent and choose a family, variant, view and style.
- **Image-to-image:** add an explicitly scoped reference and specify what to preserve or adapt.
- **Project priorities:** Structural relationships, proportion, material boundaries and camera perspective.
- **Prompt plan:** combine the selected intent with preservation and exclusion constraints; compatibility depends on the eventual executor.

## Status

This is a documentation-only preview. The taxonomy is subject to revision during validation. No downloadable checkpoints, model weights, generation service or released application are included. A public release may follow after qualification.
