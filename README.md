# Large project preview comparison

[Baseline](https://github.com/tscircuit/tscircuit-desktop/commit/c08f0a9ceb8b40fe8efb36e81eb0be32a0785cfb) and [patched reader](https://github.com/ZiJW/tscircuit-desktop/commit/13392881a4f3c5b3d63e3a96269fc35e54210e06) were given the same in-memory directory of 203 files through the production readProject function.

Reproduce by copying the [review fixture](https://github.com/tscircuit/tscircuit-desktop/blob/c08f0a9ceb8b40fe8efb36e81eb0be32a0785cfb/scripts/fixtures/review-preview/index.tsx) to z-divider.tsx in a fresh project. Add a-old.tsx with a single 47 kΩ resistor R99 and lib000.ts through lib199.ts each containing just `export {}`. Add tscircuit.config.json with `{"mainEntrypoint":"./z-divider.tsx"}`. Open the Circuit panel, then select the divider file directly.

The two JSON summaries record the selected entry and the data available for preview and build comparison. For each version, viewerFileProps sends the selected schematic to the project's own RunFrame in an offline browser. The screenshots show the embedded viewer at 840 × 580. They do not include the Electron shell. The detail view uses the viewer's own wheel zoom.

| Before (R99) | After (J1, R1, R2) |
| --- | --- |
| ![Before](before.png) | ![After zooming](after-detail.png) |

[Full sheet without zoom](after.png) · [Before counts](before.json) · [After counts](after.json)

OpenAI Codex assisted with reproduction and verification.
