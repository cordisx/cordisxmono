# CordisX Mesh Phased Delivery Roadmap & Phase 1 Acceptance Plan

> **Status**: Proposed Implementation Spec (Design Agreed — Pre-Implementation)
> **Date**: 2026-12-13
> **Parent RFC**: [CordisX Decentralized Peer-to-Peer Unified Desired-State Mesh RFC](mesh-desired-state-rfc.md) · [Trust Zones & Directed Isolation Model](mesh-isolation-zones.md)
>
> _Maturity note (per [documentation rules](../../rules/documentation.md)):_ This document defines the phased delivery plan, package ownership, concrete file layout, and Phase 1 acceptance criteria so implementation can begin immediately after RFC sign-off.

---

## 1. Phased Delivery Roadmap (Phase 1 -> Phase 2 -> Phase 3)

### Phase 1: Peer Fabric, RBAC & Cross-Node Session Control Plane

**Goal**: Pair any set of CordisX hosts into a symmetric P2P Mesh and seamlessly discover, read, dispatch, steer, interrupt, and trace conversations across all online peers from Web UI and CLI.

- **Peer Identity & Membership**:
  - Ed25519 keypair generation (`<CORDISX_HOME>/mesh/identity.key`, `0600`) and deterministic `nodeId`.
  - CLI commands: `cordisx mesh init`, `cordisx mesh invite`, `cordisx mesh join <token>`, `cordisx mesh peers`, `cordisx mesh status`, `cordisx mesh revoke <nodeId>`.
  - Signed `PeerMembershipPatch` & `PeerRevocationRecord` gossip over HTTP/WebSocket.
  - Direct HTTPS/LAN and Tailscale transports + optional mDNS LAN endpoint discovery.
- **Heartbeat & Capability Gossip**:
  - Periodic 15s peer heartbeats carrying `MeshNodeDescriptor` (OS/Arch, installed runtimes, groups, `activeSessionCount`, health).
  - Automatic offline detection (3 missed heartbeats -> `offline`) and reconnect backoff.
- **Host Auth & RBAC Integration**:
  - `MeshPrincipalAssertion` signing/verification integrated with `ManagerPrincipal` (`manager-auth-principal.ts`) and `ManagerAccountStore` (`manager-account-store.ts`).
  - Fail-closed guest blocking for `/api/mesh/*` and scoped single-session guest proxying.
- **Cross-Node Session Control Plane**:
  - `MeshPeerProviderConnection` implementing `ProviderConnection` in `ProviderFleet` (`packages/cli/src/providers/fleet.ts`) using `mesh:<nodeId>:<remoteProviderId>` and `hostId: nodeId`.
  - Cross-node `listModels`, `listSessions`, `readSession`, `createSession`, `sendTurn`, `steerTurn`, `interruptTurn`, and live SSE/Agent Trace proxying.
  - `plugin-conversations` node badges, node/group filter, cross-node composer target picker, and dimmed offline degradation.
  - Coexistence with `ssh-workspaces.v1.json` (zero breaking changes).

### Phase 1.5: Multi-Zone Isolation, Directed Link Policies & Delegated Subtree Routing

**Goal**: Allow a single CordisX host to belong to multiple isolated trust zones simultaneously with asymmetric control edges, fail-closed scoped context export, topology visibility walls, and single-zone delegated subtree forwarding.

- **Per-Zone Storage & Gossip Isolation**:
  - Partition `<CORDISX_HOME>/mesh/zones/<zoneId>/` (`peers.json`, `desired-state.db.json`, `reconciler-state.json`) per `MeshZoneId` while sharing machine-local `identity.key`.
  - Enforce `canMeshEdgeRelayMembership` on every heartbeat/membership gossip fan-out so cross-zone forwarding and `relayMembership: false` edges never leak peer descriptors or revocations.
- **Directed Edge Control & Scoped Export**:
  - Bind `MeshPeerLinkPolicy` (`zoneId`, `controlDirection`, `exportScopes`, `relayMembership`, optional `exportCategories` and `maxDelegatedHops`) at invite/join time and in `peers.json`.
  - Enforce `canMeshEdgeControl` and `canMeshEdgeExportScope` on all `/mesh/v1/tasks/*`, `/mesh/v1/sync/*`, and `/mesh/v1/model-proxy/*` routes (fail-closed `403` / zero-visibility for unexported or foreign-zone resources).
- **Single-Zone Delegated Subtree Forwarding**:
  - Support `delegatedRoute: MeshDelegatedRouteHop[]` on task/control RPCs within a single `zoneId`, verifying the origin `MeshPrincipalAssertion` plus every hop signature via `validateMeshDelegatedRoute`.

### Phase 2: Signed Layered Desired-State Sync & Zero-Secret Model Proxy

**Goal**: Make configuration (plugins, 4-layer plugin config, core config templates, model services & preferences) writable from any authorized peer with deterministic convergence and Zero-Secret Model Proxying.

- **CRDT Replication Engine**:
  - Signed `MeshDesiredStatePatch` (HLC + version vector + Ed25519 signature).
  - Scoped LWW-Element-Map (`mesh-default`, `group:<name>`, `node:<nodeId>`) + local-only fence (`<CORDISX_HOME>/mesh/local-overrides.json`).
  - Anti-entropy digest gossip + `/mesh/v1/sync/deltas` offline catch-up + 30-day tombstone compaction & signed snapshots.
- **Declarative Sync for Config Domains**:
  - **Plugins**: Marketplace/npm/git catalog sync, target versions, enabled state, and 4-layer config projection into `HomeConfigPlugin` (`profiles[profileId].config` and `services[serviceId]`).
  - **Core Config**: `webAccessTemplate`, `HomeConfigAuth` provider definitions, `executionDefaults`, `marketplaceSources`, `skills`.
  - **Model Services & Preferences**: `HomeConfigModelServiceProvider` and `ModelPreferencesMap` (preserving `normalizeProviderModelPreferences` mutual exclusion).
- **Tier A Zero-Secret Model Proxy**:
  - Origin peer exposes authenticated `/mesh/v1/model-proxy/:serviceId/*` for `anthropic-messages`, `openai-responses`, `openai-completions`, and `google-generative-ai`.
  - Authorized remote peers run a local loopback proxy (`127.0.0.1:<port>/mesh-proxy/<serviceId>`) projected into local runtime configs; secrets never leave the origin node.
- **SSH-Tunnel Transport & Migration Helper**:
  - SSH-tunnel transport adapter for NAT/bastion hosts + `cordisx mesh migrate-ssh <workspaceId>`.

### Phase 3: Self-Orchestrated Upgrades & E2E Encrypted Credential Vault

**Goal**: Enable safe, unattended Core & runtime version upgrades across the fleet and optional direct-upstream E2E encrypted credential sharing.

- **Node-Local `DesiredStateReconciler` for Binaries/Versions**:
  - CordisX Core (`stable`/`dev`/`pinned`) and runtime (`codex`, `claude-code`, `agy`, `dsh`, `aiden`) version reconciliation with `MeshNodeSelector` capability filtering.
  - Staged canary rollouts (`MeshRolloutPolicy`) gated on prior-group `in-sync` bake duration and auto-halted on any `ReconcileFailureEvent`.
  - Active-session drain/defer guard (`defer-until-idle`, `drain-with-timeout`, `immediate`).
  - Atomic `active + 1` slot management, post-switch health probes (30s timeout), quarantine ledger, and health-gated automatic rollback with Mesh failure broadcast.
- **Tier B E2E Encrypted Credential Sync**:
  - Per-recipient X25519 + XChaCha20-Poly1305 secret wrapping into `wrappedSecrets[targetNodeId]`.
  - Automatic secret epoch rotation and operator alert on peer revocation.
- **Web Manager Mesh Console**:
  - Unified fleet dashboard showing node health, drift diff viewer, canary stage progress, rollback history, and 4-layer config inspector.

---

## 2. Concrete Package & Repository Ownership

Per [organization context](../organization-context.md#repository-ownership), every contract and implementation change lives in its owning repository:

| Repository                     | Owned Package / Path                                                            | Responsibility                                                                                                                                                                                                                                                           |
| ------------------------------ | ------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `cordisx/cordisx-protocol`     | `types/mesh.v1.d.ts`, `schemas/mesh-*.v1.json`, `.agents/docs/mesh/v1.md`       | Normative `@cordisx/protocol/mesh/v1` types, JSON schemas, and conformance test vectors (peer descriptor, principal assertion, desired-state patch, rollout policy, reconcile failure event).                                                                            |
| `cordisx/cordisx`              | `packages/cli/src/mesh/`                                                        | `MeshIdentityStore`, `MeshPeerRegistry`, `MeshTransportManager` (HTTPS/LAN/Tailscale/SSH), `MeshGossipEngine`, `MeshDesiredStateStore` (LWW-Map + HLC), `MeshReconciler`, `MeshModelProxyServer` / `MeshModelProxyClient`, HTTP/WS routes (`/mesh/v1/*`, `/api/mesh/*`). |
| `cordisx/cordisx`              | `packages/cli/src/providers/mesh-peer-provider.ts`                              | `MeshPeerProviderConnection` implementing `ProviderConnection`, integrated into `ProviderFleet` (`packages/cli/src/providers/fleet.ts`).                                                                                                                                 |
| `cordisx/cordisx`              | `packages/cli/src/cli/mesh-command.ts` & `manager-auth-principal.ts`            | `cordisx mesh *` CLI subcommands, `cordisx task --node` routing, `MeshPrincipalAssertion`, and guest fail-closed blocking for `/api/mesh/*`.                                                                                                                             |
| `cordisx/plugin-conversations` | `src/runtime-targets.ts`, `src/chat-header.tsx`, `src/overview-create-pane.tsx` | Node badge display, node/group filtering, cross-node new-session target picker, and dimmed offline-peer state rendering.                                                                                                                                                 |
| `cordisx/cordisxmono`          | `.agents/docs/architecture/mesh-*.md`                                           | Cross-repository RFC, trust-zones isolation spec, roadmap, and compatible-set revision pins once owner PRs land.                                                                                                                                                         |

### Local Storage Layout (`<CORDISX_HOME>/mesh/`)

All Mesh state is isolated under `<CORDISX_HOME>/mesh/` with strict permissions (`0700` directory, `0600` secret/state files):

```text
<CORDISX_HOME>/
├── config.json                     # Existing HomeConfig (projected effective config)
├── accounts.json                   # Existing ManagerAccountStore
└── mesh/
    ├── identity.key                # 0600 Ed25519 private key (local-only, NEVER synced)
    ├── node.json                   # Local nodeId, displayName, groups, meshId, joined zoneIds[]
    ├── local-overrides.json        # Layer 4 local-only config (ports, paths, sockets)
    ├── peers.json                  # Legacy single-zone peer table (Phase 1 compatibility)
    ├── desired-state.db.json       # Legacy single-zone LWW-Map (Phase 2 compatibility)
    ├── reconciler-state.json       # Legacy single-zone reconciler state (Phase 3 compatibility)
    └── zones/
        └── <zoneId>/               # Phase 1.5+: Isolated per-zone state (e.g. zone:work, zone:personal)
            ├── peers.json          # Zone-scoped trusted peers + MeshPeerLinkPolicy + revocations
            ├── desired-state.db.json # Zone-scoped LWW-Map + patch log + versionVector
            └── reconciler-state.json # Zone-scoped active/rollback slots + quarantine ledger
```

---

## 3. Phase 1 Concrete HTTP/WS Endpoints

| Surface           | Endpoint                         | Auth                                      | Purpose                                                                                |
| ----------------- | -------------------------------- | ----------------------------------------- | -------------------------------------------------------------------------------------- |
| Peer-to-Peer      | `POST /mesh/v1/pair/join`        | Invite token + Ed25519 PoP                | Complete pairing handshake and exchange `MeshNodeDescriptor`                           |
| Peer-to-Peer      | `POST /mesh/v1/gossip/heartbeat` | Mutual Ed25519                            | Exchange node descriptors, health, active session counts, membership/revocation deltas |
| Peer-to-Peer      | `GET /mesh/v1/tasks/models`      | Mutual Ed25519 + `MeshPrincipalAssertion` | List remote peer's available runtime models                                            |
| Peer-to-Peer      | `POST /mesh/v1/tasks/list`       | Mutual Ed25519 + `MeshPrincipalAssertion` | List remote peer's sessions                                                            |
| Peer-to-Peer      | `POST /mesh/v1/tasks/read`       | Mutual Ed25519 + `MeshPrincipalAssertion` | Read remote session projection                                                         |
| Peer-to-Peer      | `POST /mesh/v1/tasks/create`     | Mutual Ed25519 + `MeshPrincipalAssertion` | Create new session on remote peer                                                      |
| Peer-to-Peer      | `POST /mesh/v1/tasks/turn`       | Mutual Ed25519 + `MeshPrincipalAssertion` | Send, steer, or interrupt a turn on remote peer                                        |
| Peer-to-Peer      | `GET /mesh/v1/tasks/events`      | Mutual Ed25519 + `MeshPrincipalAssertion` | Live SSE event & Agent Trace stream for a remote session                               |
| Local Manager API | `GET /api/mesh/status`           | Local `ManagerPrincipal` (non-guest)      | Local node + peer table + health summary for Web UI & CLI                              |
| Local Manager API | `POST /api/mesh/invite`          | Local `admin` only                        | Mint short-lived pairing token + QR payload                                            |
| Local Manager API | `POST /api/mesh/join`            | Local `admin` only                        | Join an existing Mesh using an invite token                                            |
| Local Manager API | `POST /api/mesh/revoke`          | Local `admin` only                        | Revoke a peer and gossip `PeerRevocationRecord`                                        |

---

## 4. Phase 1 Acceptance Criteria & Verification Plan

Phase 1 is complete when **all** criteria below pass in automated CI tests and a 3-node loopback integration harness:

### Functional Acceptance Criteria

1. **Symmetric Pairing & Revocation**:
   - Three local CordisX instances (`node-a`, `node-b`, `node-c`) pair via `cordisx mesh init` -> `invite` -> `join` with no central server.
   - Stopping `node-a` does not impair `node-b` <-> `node-c` communication or session dispatch.
   - Revoking `node-c` from `node-b` causes both `node-a` and `node-b` to drop `node-c` within one heartbeat cycle and reject subsequent signed requests from `node-c`.
2. **Cross-Node Session Control Plane**:
   - From `node-a` (CLI and `plugin-conversations` Web UI), an `admin` or `member` can list, read, create, send, steer, interrupt, and live-stream SSE/trace events for a session running on `node-b`.
   - Provider IDs follow `mesh:<nodeId>:<remoteProviderId>` with `hostId: nodeId`, and existing local + `ssh-workspaces.v1.json` providers continue working without regression.
3. **RBAC & Security Enforcement (Fail-Closed)**:
   - `viewer` principal on `node-a` can list/read remote sessions on `node-b` but receives `403 FORBIDDEN` on `create`, `send`, `steer`, `interrupt`, `invite`, and `revoke`.
   - `guest` principal with a scoped share for one session on `node-b` can read only that session (and stream if `allowLiveStream: true`), receives `403` on all `/api/mesh/*` endpoints, and cannot enumerate other sessions on `node-b`.
   - Tampered, expired (>60s), replayed-nonce, or unknown-node signatures on `/mesh/v1/*` are rejected with `401 UNAUTHORIZED`.
4. **Graceful Offline Degradation**:
   - Killing `node-b` transitions `mesh:<nodeB>:*` to `unavailable` in `ProviderFleet` within 3 heartbeat intervals; `node-a`'s local sessions and `node-c`'s sessions remain fully operational, and `plugin-conversations` renders `node-b` sessions as dimmed/offline without UI errors.

### Phase 1.5 / Phase 2 Multi-Zone 5-Node Topology Acceptance Criteria (`A / B / C / D / E`)

Phase 1.5 / Phase 2 zone isolation is complete when a 5-node loopback integration harness (`A` Work Mac, `B` Work Team Lead, `C` Home Mac, `D` Work Worker 1, `E` Work Worker 2) passes **all** assertions below:

1. **Topology & Zone Membership**:
   - `A` joins `zone:work` (`mutual`, `relayMembership: true` with `B`; direct or delegated access to `D`, `E`) and simultaneously joins `zone:personal` (`manage-outbound`, `exportScopes: ['zone:personal']`, `relayMembership: false` to `C`).
   - `B` joins `zone:work` only and manages `D` and `E` (`manage-outbound` -> `managed-inbound` with delegated subtree forwarding enabled).
   - `C` joins `zone:personal` only (`managed-inbound`, `relayMembership: false` with `A`).
2. **Authorized Control Paths**:
   - `A` successfully lists, reads, creates, steers, interrupts, and reconciles desired state on `B`, `C`, `D`, and `E` (including delegated `A -> B -> D` and `A -> B -> E` with verified `MeshPrincipalAssertion` + `B`'s `MeshDelegatedRouteHop`).
   - `B` successfully controls `D` and `E`, and has zero visibility into `C` or `zone:personal`.
3. **Strict Zero-Visibility & Fail-Closed Isolation for `C`**:
   - `C`'s `/api/mesh/status` and peer table contain **only `A`** (`B`, `D`, and `E` never appear in heartbeats, peer lists, or revocations received by `C`).
   - `C` can observe **only** sessions, workspaces, configs, and plugins on `A` tagged exclusively for `zone:personal` and matched by `A -> C`'s `exportScopes`.
   - `C` receives `403 FORBIDDEN` (or zero-visibility omission on list endpoints) when attempting to:
     - enumerate, read, or dispatch tasks to `B`, `D`, or `E` (directly or via spoofed `delegatedRoute`);
     - read or enumerate `A`'s `zone:work` sessions, workspaces, plugins, desired-state patches, or model proxies;
     - mutate `A`'s sessions or desired state (`controlDirection: 'manage-outbound'` on `A` blocks `inbound.manage` from `C`).
4. **Cross-Zone Tampering Resistance**:
   - Any heartbeat, membership patch, desired-state patch, or delegated route containing a cross-zone hop (`zone:personal` -> `zone:work` or vice versa) or a `route-loop` is rejected fail-closed at the receiving peer.

### Test Matrix

| Test Layer                          | Scope                                                                                                                                  | Target Location                              |
| ----------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------- |
| Protocol schema & vector tests      | Validate `mesh.v1` JSON schemas, canonical Ed25519 signature vectors, and zone/edge/delegation helpers                                 | `cordisx-protocol/conformance/mesh.mjs`      |
| Unit tests                          | `MeshIdentityStore`, invite TTL/PoP, replay cache, `MeshPrincipalAssertion` RBAC matrix, `MeshPeerProviderConnection` offline fallback | `cordisx/packages/cli/src/mesh/*.test.ts`    |
| 3-node loopback integration harness | Full pairing, no-SPOF failover, revocation propagation, cross-node create/read/steer/interrupt/SSE, guest-share isolation              | `cordisx/tests/mesh-phase1-cluster.test.ts`  |
| 5-node multi-zone isolation harness | `A / B / C / D / E` multi-zone topology, directed edges, `C` zero-visibility into `B, D, E` & `zone:work`, delegated `A -> B -> D, E`  | `cordisx/tests/mesh-zones-isolation.test.ts` |
| Conversations UI tests              | Node badge rendering, node filter, cross-node composer selection, offline peer state                                                   | `plugin-conversations/src/*.test.tsx`        |
