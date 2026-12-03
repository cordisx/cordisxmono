# Browser annotation delivery compatible set

**2026-12-04.** CordisX published `cordisx` and `create-cordisx-plugin` version `0.1.0-beta.99` on the npm `beta` channel. The release workflow verified clean installation and generated plugin projects. Registry readback confirmed both package versions, integrity values and source revisions. [Host PR](https://github.com/cordisx/cordisx/pull/737) · [Main checks](https://github.com/cordisx/cordisx/actions/runs/47189550384) · [Release workflow](https://github.com/cordisx/cordisx/actions/runs/47194342411)

## Source revisions

| Owner                    | Formal revision                            |
| ------------------------ | ------------------------------------------ |
| Host, CLI and scaffolder | `c50782e34fdd2161d05c4b7bd0c8fd3b65490307` |
| Protocol                 | `7e43d1fecf6d71fd5e7fa68507b0eecce52c7dd0` |
| Bundled Channel          | `5cf52ce9b59fdc1e6ad03067cf736c83c638f6d7` |
| Bundled CLI Proxy        | `25ff53db12e51e66b304f9f2139c706af0b0c761` |

The read-only assembly check used all four source revisions, three entries from the published Host tarball and a synthetic configuration. Distribution for this release used npm.

## Verification

The Host candidate passed 351 focused tests across 18 suites. In a signed-in, isolated Desktop client, two model services received browser region coordinates, selected text, and labeled screenshots. A queued annotation stayed pending until the previous turn completed, while a live steer delivered two browser comments within one active turn. A single multi-target comment retained both selected elements. Both an ordinary send and a live steer preserved a quoted response, a browser region, an image, a text file, and the prompt in one model input, with native input records confirming the source text and attachment pairing.

The renderer and wire tests cover registered graphics snapshots, Google Docs context, and annotated file ranges, while live tests used a local HTML page. Additional images uploaded inside an individual browser comment, as well as browser design changes, remain outside the reviewed shapes.
