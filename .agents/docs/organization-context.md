# CordisX Organization Context

CordisXMono coordinates independently versioned CordisX repositories. Open
organization work at this checkout, make changes in the owning repository, and
record compatible revisions through exact submodule commits. Product code and
product documentation remain with their owners.

## Workspace model

- The saved project checkout and Codex worktrees are valid Mono roots; discover
  the current path from Git rather than assuming one user's home directory.
- Repository mounts are `vendors/cordisx/<repo>`.
- Public clones initialize public submodules; private `roadmap` uses
  `update = none` and requires an authorized opt-in.
- Read the root `AGENTS.md`, then the owning repository's instructions before
  editing. Its nested rules govern that repository.

See [getting started](getting-started.md) for synchronization and owner branches.

## Repository ownership

This is the single repository inventory and ownership table. Other entry points
link here. Repository identifiers are canonical GitHub `org/repo` names;
`.gitmodules` owns mount paths and credential-free canonical clone URLs; Git
gitlinks own exact revisions. Accountable owners below are maintenance roles,
not GitHub permission assignments. Each delivery names its individual/task owner.
The Mono repository is the root and is never mounted inside itself.
The quality profile selects shared tooling: `javascript`, `typescript`, `next`,
`format-only`, or `private`. Private rows must use `private`; public rows cannot.
The offline [registration validator](../../scripts/check-repositories.py) emits
this same table and its Git pins with `--json`; pass `--revision` for a committed
CI snapshot. Private rows appear only in `skipped`, without reading or initializing
their checkouts. An index snapshot reports no commit revision for Mono itself.

| Repository                       | Visibility | Accountable owner                 | Authority                                                                                                                     | Quality profile |
| -------------------------------- | ---------- | --------------------------------- | ----------------------------------------------------------------------------------------------------------------------------- | --------------- |
| `cordisx/cordisxmono`            | public     | Mono maintainers                  | Organization context, repository admission, cross-repository rules, and revision records                                      | javascript      |
| `cordisx/cordisx`                | public     | Host maintainers                  | Host implementation, launcher, Codex adapter, product guides, and implementation architecture                                 | typescript      |
| `cordisx/cordisx-protocol`       | public     | Protocol maintainers              | Normative, implementation-independent plugin contracts and conformance material                                               | typescript      |
| `cordisx/docs`                   | public     | Documentation portal maintainers  | Documentation navigation, presentation, and publication; its README distinguishes the current portal from planned aggregation | javascript      |
| `cordisx/cordisx.github.io`      | public     | Homepage maintainers              | Homepage, public-site design system, and showcase capture workflows                                                           | javascript      |
| `cordisx/.github`                | public     | Organization maintainers          | Organization profile and shared community configuration                                                                       | format-only     |
| `cordisx/plugin-codex-ascension` | public     | Ascension plugin maintainers      | Reasoning-intensity presentation plugin and OpenAI Imperium petition site                                                     | next            |
| `cordisx/plugin-chatroom`        | public     | Chatroom plugin maintainers       | Chatroom pages, room interactions, and plugin-owned avatar assets                                                             | typescript      |
| `cordisx/plugin-conversations`   | public     | Conversations plugin maintainers  | Multi-runtime chat pages, composer, origin labels and plugin-owned conversation state                                         | typescript      |
| `cordisx/plugin-channel`         | public     | Channel plugin maintainers        | Channel management pages, adapter service entry, plugin-owned assets, styles, and product behavior                            | typescript      |
| `cordisx/plugin-cli-proxy-api`   | public     | CLI Proxy plugin maintainers      | CLI Proxy provider pages, provider declaration, plugin-owned styles, and product behavior                                     | typescript      |
| `cordisx/plugin-agent-trace`     | public     | Agent Trace plugin maintainers    | Read-only Agent Trace plugin                                                                                                  | typescript      |
| `cordisx/plugin-pet`             | public     | Pet plugin maintainers            | Interactive pet companion plugin                                                                                              | typescript      |
| `cordisx/plugin-game-room`       | public     | Game Room plugin maintainers      | Game Room plugin, game service, and isolated game execution                                                                   | typescript      |
| `cordisx/plugin-economy`         | public     | Economy plugin maintainers        | Economy plugin, wallet service, and economy client contracts                                                                  | typescript      |
| `cordisx/marketplace`            | public     | Marketplace maintainers           | Community plugin catalog and validated discovery feed                                                                         | javascript      |
| `cordisx/roadmap`                | private    | Organization planning maintainers | Provisional strategy, decisions, research, and release planning                                                               | private         |

New, transferred, or adopted repositories follow
[repository onboarding](../rules/repository-onboarding.md) in the same delivery.
Initial registration establishes management coverage; its handoff separately
records dependency gaps and compatible-set validation. Registration alone does
not prove that all pinned products work together or have user acceptance.
See the [2026-09-05 inventory audit](history/repository-admission-2026-09-05.md)
for the dated reconciliation; it is not another maintained inventory.

Promote settled implementation decisions to Host, settled public contracts to
Protocol, and publishable guidance to the relevant product owner. Keep a link to
the promoted fact instead of maintaining parallel copies in roadmap or Mono.

## Product and architecture references

CordisX is an unofficial, opt-in local extension host for Codex Desktop. Its
organization boundary keeps public contracts separate from Host implementation
and plugin product behavior. The Host owns native integration and the UI
surfaces exposed by its public contracts; plugins consume those contracts.

Read the owning sources for current APIs, launch behavior, capabilities,
security limits, and implementation status:

- [Host documentation](../../vendors/cordisx/cordisx/.agents/docs/README.md)
  and [architecture](../../vendors/cordisx/cordisx/.agents/docs/architecture.md).
- [Protocol specifications](../../vendors/cordisx/cordisx-protocol/.agents/docs/README.md)
  and [Protocol maintenance rules](../../vendors/cordisx/cordisx-protocol/.agents/rules/README.md).
- [Documentation portal](../../vendors/cordisx/docs/README.md) and
  [public-site design system](../../vendors/cordisx/cordisx.github.io/.agents/docs/site-design-system.md).
- [Decentralized P2P Unified Desired-State Mesh RFC](architecture/mesh-desired-state-rfc.md),
  [Trust Zones & Directed Isolation Model](architecture/mesh-isolation-zones.md),
  and [Phased Delivery Roadmap & Phase 1 Acceptance Plan](architecture/mesh-desired-state-roadmap.md)
  (proposed cross-repository architecture, pre-implementation).

These local links follow the checked-out revisions. A checked-out feature branch
or dirty tree is not a formally integrated baseline. Do not infer current
capabilities from the [2026-08-23 historical baseline](history/organization-baseline-2026-08-23.md).
The [2026-09-05 formatting checkpoint](history/formatting-baseline-2026-09-05.md)
records its formal owner revisions, verification scope and pending rollout work.

## Cross-repository work

Follow [cross-repository changes](../rules/cross-repo-changes.md) for formal owner
handoffs, compatible-set verification, and final Mono gitlinks. Read
[protocol synchronization](../rules/protocol-sync.md) for public contract work
and [documentation ownership and layers](../rules/documentation.md) for prose.

At the start of organization work, inspect dirty state, fetch relevant remotes,
and distinguish Mono's pinned set from owner main tips. Report implementation,
validation scope, merge, publication, and user acceptance separately.

Responsible manager mode applies only to an explicit ongoing coordination
assignment; its trigger is in the [workspace rules](../rules/README.md).

See the [pet admission checkpoint](history/repository-admission-pet-2026-09-08.md) for its registration history and the [pet compatible set](history/pet-compatible-set-2026-09-08.md) for the subsequent source integration. The [Channel and CLI Proxy admission](history/repository-admission-2026-09-07.md) records their initial scaffolds; the [standalone plugin compatible set](history/standalone-plugin-compatible-set-2026-09-08.md) records the completed owner migration and source integration.

See the [plugin icon source integration and Game Room/Economy admission](history/plugin-icons-source-integration-2026-09-19.md) for the selected asset revisions, repository reconciliation, dependency gaps and publication evidence.

The [Conversations admission and release](history/conversations-release-2026-12-04.md) records the verified plugin and its provider revisions.
