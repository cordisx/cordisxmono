# Multi-runtime compatible set — 2026-11-29

This record identifies the merged source revisions selected for the multi-runtime release. Product behavior and the protocol remain documented in their owning repositories.

## Selected revisions

| Owner     | Selected revision                          | Source                                                                                                                       |
| --------- | ------------------------------------------ | ---------------------------------------------------------------------------------------------------------------------------- |
| Host      | `2a6b122cbee2cb3790143f02551049cf5373be25` | [Feature PR 710](https://github.com/cordisx/cordisx/pull/710), [version PR 711](https://github.com/cordisx/cordisx/pull/711) |
| Protocol  | `3fe620885f5f0568d05a1c125a58023e806f7a68` | [PR 202](https://github.com/cordisx/cordisx-protocol/pull/202)                                                               |
| Channel   | `9ba6e842a5c82314335ad12b005b61c10fd434f7` | Host's bundled dependency pin                                                                                                |
| CLI Proxy | `25ff53db12e51e66b304f9f2139c706af0b0c761` | Host's bundled dependency pin                                                                                                |

The Host package pins the three dependency revisions listed above, and each selected revision is on its owner's `main` branch. The Host version PR head and the merged revision share the same Git tree (`6bacbf32481d01253b208b43bbfee9c7e6e14ec0`).

## Verification and scope

- **Source and CI checks:** The [Host main push workflow](https://github.com/cordisx/cordisx/actions/runs/46270140197) passed for the exact Host revision, including packaging and installation checks, and [Protocol PR 202](https://github.com/cordisx/cordisx-protocol/pull/202) is merged. The source revisions and their dependency pins were checked independently of package publication and deployment.
- **Assembly checkpoint:** A read-only, non-running assembly checkpoint passed for the four selected repositories using a temporary synthetic configuration. The three checked entry files matched the corresponding bytes in the official `cordisx@0.1.0-beta.84` package. This checkpoint did not start an App or use a user's live configuration.
- **Interactive acceptance limits:** The AGY App model-list check used a local synthetic provider. Because the user chose not to continue interactive desktop and AGY App acceptance, a real-provider App reply and the remaining desktop interactions are not claimed here; existing automated and synthetic evidence does not establish their behavior.

## Release

The [release workflow](https://github.com/cordisx/cordisx/actions/runs/46270203122) completed successfully for the Host revision and verified clean installation from the official npm registry. The npm release and the source integration are separate from any individual deployment.
