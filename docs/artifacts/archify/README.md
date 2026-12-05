# TicketBox Archify artifacts

Editable Archify JSON and exported, theme-aware SVGs. For context and explanations, start with the [architecture guide](../../architecture/README.md).

| View | SVG | Editable source |
| --- | --- | --- |
| Runtime architecture | [runtime.svg](runtime.svg) | [runtime.json](runtime.json) |
| Successful checkout | [checkout.svg](checkout.svg) | [checkout.json](checkout.json) |
| Order lifecycle | [order-status.svg](order-status.svg) | [order-status.json](order-status.json) |
| Core booking tables | [booking-erd.svg](booking-erd.svg) | [booking-erd.json](booking-erd.json) |

These exports were produced with [Archify 3.3.4](https://github.com/tt-a1i/archify/tree/a6bc02e150bc12c9394433d16fb063d03a046769). The JSON files cite a pinned TicketBox revision. To regenerate, run Archify `finalize` with the diagram type, source JSON, output HTML, and `--repo-root` pointing at a checkout containing that revision. Use `export-svg.mjs` on the resulting HTML to produce an SVG. The runtime, checkout, and state views use showcase quality; the core ERD uses standard quality to fit all columns of its selected tables.
