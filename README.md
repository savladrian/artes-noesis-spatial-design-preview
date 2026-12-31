# Spinekraft · Spatial Design

**Public taxonomy preview · In development**

Geometric studies, architecture and product design with explicit spatial structure. This page presents the planned creative workflow and taxonomy. Taxonomy and workflow design are being validated; the generative application is not publicly released. No model checkpoints, weights or inference access are distributed here.

## Taxonomy map

```mermaid
%%{init: {"themeCSS":""}}%%
flowchart TD
  subgraph BlackCanvas[" "]
  P["Spinekraft · Spatial Design"]
  P --> F0["Geometric Studies"]
  P --> F1["Architecture"]
  P --> F2["Product & Furniture Design"]
  P --> F3["Pattern & Surface Systems"]
  P --> F4["Scale Models & Mockups"]
  F0 --> V1["Primitive Composition"]
  F0 --> V2["Polyhedral Study"]
  classDef default fill:transparent,stroke:#00FECC,color:#00FECC,stroke-width:2px;
  classDef hub fill:transparent,stroke:#FFFFFF,color:#FFFFFF,stroke-width:2px;
  classDef agent fill:transparent,stroke:#00FECC,color:#00FECC,stroke-width:2px;
  classDef project fill:transparent,stroke:#00FECC,color:#00FECC,stroke-width:2px;
  classDef capability fill:transparent,stroke:#00FECC,color:#00FECC,stroke-width:2px;
  classDef department fill:transparent,stroke:#00FECC,color:#00FECC,stroke-width:2px;
  classDef tool fill:transparent,stroke:#00FECC,color:#00FECC,stroke-width:2px;
  classDef process fill:transparent,stroke:#00FECC,color:#00FECC,stroke-width:2px;
  classDef result fill:transparent,stroke:#00FECC,color:#00FECC,stroke-width:2px;
  classDef system fill:transparent,stroke:#00FECC,color:#00FECC,stroke-width:2px;
  linkStyle default stroke:#00FECC,stroke-width:2px;
  end
  style BlackCanvas fill:#000000,stroke:#000000,filter:none;
```

The branches show creative families. The two leaves illustrate variants of the first family, not the complete catalog.

## How the planned workflow is organized

```mermaid
%%{init: {"themeCSS":""}}%%
flowchart LR
  subgraph BlackCanvas[" "]
  A[Project] --> B[Family & variant]
  B --> C[View & style]
  R[Optional reference image] --> D[Reference roles]
  C --> E[Prompt composition]
  D --> E
  E --> F[Text-to-image or image-to-image plan]
  classDef default fill:transparent,stroke:#00FECC,color:#00FECC,stroke-width:2px;
  classDef hub fill:transparent,stroke:#FFFFFF,color:#FFFFFF,stroke-width:2px;
  classDef agent fill:transparent,stroke:#00FECC,color:#00FECC,stroke-width:2px;
  classDef project fill:transparent,stroke:#00FECC,color:#00FECC,stroke-width:2px;
  classDef capability fill:transparent,stroke:#00FECC,color:#00FECC,stroke-width:2px;
  classDef department fill:transparent,stroke:#00FECC,color:#00FECC,stroke-width:2px;
  classDef tool fill:transparent,stroke:#00FECC,color:#00FECC,stroke-width:2px;
  classDef process fill:transparent,stroke:#00FECC,color:#00FECC,stroke-width:2px;
  classDef result fill:transparent,stroke:#00FECC,color:#00FECC,stroke-width:2px;
  classDef system fill:transparent,stroke:#00FECC,color:#00FECC,stroke-width:2px;
  linkStyle default stroke:#00FECC,stroke-width:2px;
  end
  style BlackCanvas fill:#000000,stroke:#000000,filter:none;
```

- **Text-to-image:** describe the creative intent and choose a family, variant, view and style.
- **Image-to-image:** add an explicitly scoped reference and specify what to preserve or adapt.
- **Project priorities:** Structural relationships, proportion, material boundaries and camera perspective.
- **Prompt plan:** combine the selected intent with preservation and exclusion constraints; compatibility depends on the eventual executor.

## Status

This is a documentation-only preview. The taxonomy is subject to revision during validation. No downloadable checkpoints, model weights, generation service or released application are included. A public release may follow after qualification.

## Graph color convention

Project accent: `#00FECC`. Graph nodes use a neutral dark surface, with the project accent on outlines, labels and arrows. Arrow labels and direction carry the relationship meaning. White is reserved for exceptional critical highlights; it is not a project color.
