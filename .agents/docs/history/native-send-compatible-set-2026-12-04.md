# Native send and client restart compatible set

**2026-12-04.** CordisX published `cordisx` and `create-cordisx-plugin` version `0.1.0-beta.98` on the npm `beta` channel. Both packages carry the same Host merge SHA. The release workflow verified clean registry installation and the generated plugin projects. Both registry tarballs matched the SHA-512 integrity values of the corresponding main CI artifacts. [Main checks](https://github.com/cordisx/cordisx/actions/runs/47177370203) · [Release workflow](https://github.com/cordisx/cordisx/actions/runs/47181291744)

## Source revisions

| Owner                                     | Formal revision                            |
| ----------------------------------------- | ------------------------------------------ |
| Host, CLI, creator and Host documentation | `5b09f28980858c1b903e8a19ad3fd1f8873a5425` |
| Protocol                                  | `7e43d1fecf6d71fd5e7fa68507b0eecce52c7dd0` |
| Bundled Channel                           | `5cf52ce9b59fdc1e6ad03067cf736c83c638f6d7` |
| Bundled CLI Proxy                         | `25ff53db12e51e66b304f9f2139c706af0b0c761` |

The Protocol and bundled plugin revisions match the published Host manifest and sit on their respective main branches. A read-only assembly check passed for all four revisions using the Host CLI, two plugin entries from the published Host tarball, and a synthetic configuration. It ran without a listening service. The standalone documentation site and homepage were not deployed in this release.

## Verification scope

The release candidate passed 354 tests across 28 focused suites covering send admission, question replies, queue handling, diagnostics, and client lifecycle. Five invocations of the built CLI rejected `--dry-run` for stop or restart before writing any state. [Host PR 735](https://github.com/cordisx/cordisx/pull/735) · [Host PR 736](https://github.com/cordisx/cordisx/pull/736)

In an isolated Desktop client on the source candidate, a running turn received single and multiple element annotations, element annotations mixed with a response reference, and an image. The first mixed submission was blocked, and its retry succeeded. A regression test covers the concurrent-read change, though its effect on a first attempt with the original timing has not been verified in Desktop. Area and text-selection annotations were outside the native check. This release records no production client restart or user acceptance.
