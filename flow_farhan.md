# Production flow — Farhan

```mermaid
flowchart TD
    A[Standard_Product<br/>catalog type] -->|Instance| B[Actual_Product<br/>production run]
    B -->|concerns| C[Order<br/>Customer creates]
    B -->|requires| D[Machine]
    D -->|computes| E[Quality_Measurement<br/>limits]
    B -->|Part of| F[Batch]
    B -->|packagedIn| G[Pallet]
    F -->|1..2| G
    C -->|comprises| G
    G -->|checkedVia| H[Sample]
    E -->|check| I[Measurement_Executed]
    H -->|contains| I
    G -->|receives| J[QualityEvaluation<br/>OK / KO]
    J -->|uses| H
    J --> K{decision}
    K -->|OK| L[Count toward Order<br/>okProductsPallets]
    K -->|KO| M[Reject / hold pallet]
    L --> N[Manager Queries<br/>orders, pallets, QC]
    M --> N
```

**One-line:** `Standard_Product → Actual_Product → Order → Batch/Pallet → Sample → Measurement → QualityEvaluation → Manager`
