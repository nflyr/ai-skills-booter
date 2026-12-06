# Write handover from Feature implementation

This document requires pior knowledge about the section `## Feature naming` from `reference.md`.

## Rules

1. The handover document must have a top header `# Implementation handover: {feature-index}`.

2. The handover document must be located next to the Feature and be named `feat-{feature-index}-handover.md`

3. Insert a reference to the handover document at the end of the Feature document, using the following template, written in portuguese. Translate ofthe Feature language is distinct:

   ```markdown
   # Entrega

   Funcionalidade executada. Para utilizar os resultados, consultar o [handover de {feature-index}](./feat-{feature-index}-handover.md).

   **END** _(End-of-document personal mark)_
   ```
