# Conversations repository admission and release

Conversations maintainers own the public multi-runtime chat plugin. The Conversations task handles its initial Mono admission. The canonical mount is `vendors/cordisx/plugin-conversations`. The organization inventory check found 17 canonical identities, including Mono and 16 mounts. All matched the ownership table. The private planning mount retains its existing clone policy.

[Plugin PR 1](https://github.com/cordisx/plugin-conversations/pull/1) introduced the conversation page. [Plugin PR 2](https://github.com/cordisx/plugin-conversations/pull/2) added the canonical HTTPS source to the v13 package descriptor. The selected revision is `cb0031023a7022782ba8d00d98935457f85240bc` (tree `6795b560758589ddbe3f03c5f560c96a9ba7cac1`). The source build, type checks, CSS and source lint, 16 tests, and both owner CI workflows passed.

The verified runtime combination uses Host `a7ccc6e105fc07ad2aa1fc48855f573a918b9010` (tree `5e056f648b38540dba0aa8f8ffc2286f459f7ce1`) and Protocol `49a60642d627b710c00f902760f81b35bb0cab59` (tree `9cbccb256730b674167d757186a3cf4dff8b134f`). [Mono PR 137](https://github.com/cordisx/cordisxmono/pull/137) integrated these provider revisions. They correspond to Host 0.1.0-beta.100 and Protocol 0.1.0-beta.24. The plugin uses the beta.99 build SDK. Its source manifest and package descriptor declare runtime schema v13.

The [0.1.0 release archive](https://github.com/cordisx/plugin-conversations/releases/tag/v0.1.0) has SHA-256 `18abe8c92b87d6fbd9177ec50c9baa84c6113ba50233e5b2fd1691886fb6503d`. [Marketplace PR 31](https://github.com/cordisx/marketplace/pull/31) records that archive, its canonical public source, and the verified Host version. The permission broker manages grants. The Marketplace entry contributes discovery metadata only.

Mono selects Marketplace `ef0ee34ed672ae7e8c60315035cec2b08dcb63f4` (tree `7a9d2c9a998829672e10cdb2933177aa847176c1`) so its feed contains the installable plugin at the verified digest. No npm publisher identity is asserted for this GitHub Release archive. The package and catalog declare `UNLICENSED`.
