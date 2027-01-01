# CordisX Decentralized Peer-to-Peer Unified Desired-State Mesh RFC

> **Status**: Proposed RFC (Design Agreed — Pre-Implementation)
> **Date**: 2026-12-13
> **Target Protocol Contract**: `@cordisx/protocol/mesh/v1` (provisional; to be promoted to `cordisx/cordisx-protocol` when Phase 1 freezes)
> **Scope**: Cross-repository architecture spanning `cordisx/cordisx`, `cordisx/cordisx-protocol`, and `cordisx/plugin-conversations`
> **Companion Documents**: [Trust Zones & Directed Isolation Model](mesh-isolation-zones.md) · [Phased Delivery Roadmap, Package Ownership, and Phase 1 Acceptance Plan](mesh-desired-state-roadmap.md)
>
> _Maturity note (per [documentation rules](../../rules/documentation.md)):_ This RFC records the agreed cross-repository architecture and protocol design. It does **not** imply that Mesh capabilities are implemented, validated, merged, or released.

---

## 1. Motivation & Design Goals

CordisX currently manages each host independently via its local `<CORDISX_HOME>/config.json` (`HomeConfig`), local `accounts.json` (`ManagerAccountStore`), and optional agentless SSH-paired Codex workspaces (`ssh-workspaces.v1.json`). Operating CordisX across multiple machines — e.g., a macOS desktop (`mac-local`), Linux devboxes (`dev`), and headless production bot servers (`prod-bot`) — currently requires manual per-host configuration, manual plugin/runtime upgrades, and fragmented conversation visibility.

This RFC defines the **CordisX Unified Desired-State Mesh**: a symmetric, decentralized peer-to-peer control and configuration fabric where every CordisX instance is an equal peer.

### Core Invariants

1. **No Single Point of Failure (No SPOF)**: No central coordinator, leader election, or mandatory cloud relay. Any online peer can serve the Web Manager UI, discover/dispatch sessions across peers, and submit signed desired-state mutations.
2. **Symmetric Protocol (`@cordisx/protocol/mesh/v1`)**: Every peer exposes and consumes the same HTTP/WebSocket Mesh contract over its existing Host server boundary.
3. **Capability-Aware Convergence**: Desired state is declarative and cluster-wide, but each node projects and reconciles only what matches its `os`/`arch`/capabilities and group membership.
4. **Strict Secret Fencing**: Local-only operational state never leaves a host; model credentials default to Zero-Secret Proxying (Tier A) and never cross untrusted boundaries.
5. **Fail-Closed RBAC & Zone Isolation**: Mesh operations reuse and extend the provider-agnostic Host Account System (`ManagerPrincipal` and `AuthProviderRegistry`), enforcing role, guest-scope, trust-zone, and directed-edge checks on both origin and target peers. Cross-zone gossip, context export, and delegated forwarding are prohibited by protocol.
6. **Zero-Disruption Upgrades**: Version reconciliation respects active agent sessions, rolls out by canary groups, and maintains strict `active + 1` rollback hygiene with health-gated automatic rollback.

---

## 2. Symmetric Peer-to-Peer Mesh Topology

```mermaid
flowchart LR
  subgraph Mesh["CordisX Mesh (meshId: mesh_7f3a...)"]
    A["Peer A: mac-local<br/>darwin/arm64<br/>codex, claude-code, agy"]
    B["Peer B: dev-linux-01<br/>linux/x64<br/>codex, claude-code, dsh"]
    C["Peer C: prod-bot-01<br/>linux/arm64<br/>codex, aiden, channel"]
  end

  A <-->|"mTLS / Ed25519-signed<br/>LAN or Tailscale"| B
  B <-->|"Ed25519-signed<br/>WireGuard / HTTPS"| C
  A <-->|"SSH-tunnel or HTTPS<br/>@cordisx/protocol/mesh/v1"| C
```

Every peer runs the same `MeshNodeService` inside `cordisx/packages/cli`, exposing `/mesh/v1/*` alongside the existing Host Web Manager HTTP server (`manager-web-auth-routes.ts`, `manager-web-share-routes.ts`) and local RPC boundary.

### 2.1 Node Identity & Capabilities

On first Mesh initialization (`cordisx mesh init` or `cordisx mesh join`), each node generates a machine-local Ed25519 keypair stored at `<CORDISX_HOME>/mesh/identity.key` (mode `0600`, strictly `local-only`, never synced).

- **`nodeId`**: Deterministic identifier `"node_" + sha256(rawEd25519PublicKey).slice(0, 24)`.
- **Key Reuse**: The Ed25519 keypair signs Mesh RPC requests, desired-state patches, and principal assertions, and derives an X25519 keypair (via RFC 7748 birational map) for Phase 3 E2E credential wrapping.

```ts
export interface MeshNodeCapabilities {
  readonly os: 'darwin' | 'linux' | 'win32'
  readonly arch: 'arm64' | 'x64'
  readonly hasDesktopUi: boolean
  readonly installedRuntimes: readonly {
    readonly runtime:
      | 'codex'
      | 'claude-code'
      | 'agy'
      | 'dsh'
      | 'aiden'
      | 'cli-proxy-api'
    readonly version: string
    readonly available: boolean
  }[]
  readonly supportedTransports:
    readonly ('https' | 'lan-http' | 'tailscale' | 'ssh-tunnel')[]
}

export interface MeshNodeDescriptor {
  readonly schemaVersion: 'mesh/v1'
  readonly meshId: string
  readonly nodeId: string
  readonly displayName: string
  readonly publicKey: string // "ed25519:<base64>"
  readonly cordisxVersion: string
  readonly groups: readonly string[] // e.g. ['mac-local', 'dev']
  readonly tags: Readonly<Record<string, string>>
  readonly capabilities: MeshNodeCapabilities
  readonly endpoints: readonly {
    readonly transport: 'https' | 'lan-http' | 'tailscale' | 'ssh-tunnel'
    readonly url: string // e.g. "https://devbox.ts.net:3742" or "ssh://user@host:22#cordisx-mesh"
    readonly priority: number
  }[]
  readonly activeSessionCount: number
  readonly health:
    | 'healthy'
    | 'degraded'
    | 'draining'
    | 'reconciling'
    | 'offline'
  readonly observedStateHash: string
  readonly lastSeenHlc: string
}
```

### 2.2 Peer Discovery, Pairing, Transports & Revocation

1. **Out-of-Band Pairing (`cordisx mesh invite` / `cordisx mesh join`)**:
   - Any `admin` on any existing peer generates a short-lived signed invite token (`cordisx mesh invite --ttl 10m --groups dev`), renderable as a CLI string or QR code in Web Manager UI.
   - Invite payload contains `{ meshId, inviterNodeId, inviterPublicKey, inviterEndpoints, nonce, exp, defaultGroups, signature }`.
   - The joining node runs `cordisx mesh join <token>`, establishes a transport connection to `inviterEndpoints`, verifies `inviterPublicKey`, proves possession of its own Ed25519 private key via challenge-response, and receives the signed `PeerMembershipPatch` plus initial peer table.
   - The inviter gossips the new signed `PeerMembershipPatch` to all other peers; no central CA is required.
2. **Optional LAN Discovery (mDNS)**:
   - When `mesh.discovery.mdns` is enabled, nodes advertise `_cordisx-mesh._tcp.local` with TXT records `meshHash=<sha256(meshId).slice(0,16)>` and `nodeId=<nodeId>`.
   - mDNS is **endpoint discovery only**: unpaired nodes are never auto-trusted, and already-paired peers use mDNS solely to refresh dynamic LAN IP/port reachability.
3. **Pluggable Transport Adapters**:
   - **Direct HTTPS / LAN**: Standard HTTP/2 + WebSocket over TLS (or authenticated Ed25519-framed HTTP on trusted LAN/Tailscale).
   - **Tailscale / WireGuard Overlay**: Automatic detection of overlay interface addresses when `endpoints` include overlay IPs/MagicDNS hostnames.
   - **SSH-Tunnel Transport**: Reuses the strict Ed25519 host-key and client-key validation from `packages/cli/src/providers/ssh-workspace-config.ts` to tunnel `/mesh/v1/*` over SSH port forwarding for NAT/bastion-restricted servers.
4. **Mutual Authentication**:
   - Every `/mesh/v1/*` HTTP request carries `X-CordisX-Mesh-Node`, `X-CordisX-Mesh-Hlc`, `X-CordisX-Mesh-Nonce`, and `X-CordisX-Mesh-Sig` (Ed25519 signature over `method + "\n" + pathAndQuery + "\n" + sha256(body) + "\n" + hlc + "\n" + nonce`), with a 60-second replay window and nonce cache.
   - Long-lived WebSocket streams (`/mesh/v1/stream`) perform mutual Ed25519 challenge-response during upgrade handshake.
5. **Peer Revocation**:
   - Any `admin` on any peer runs `cordisx mesh revoke <nodeId> --reason "..."`, emitting a signed `PeerRevocationRecord` into the `membership` domain.
   - On receiving a valid `PeerRevocationRecord`, every peer immediately closes active transports to `<nodeId>`, removes it from the active peer table, rejects future handshakes, and triggers key rotation for any Tier B credentials previously wrapped for `<nodeId>`.

### 2.3 Integration with Host Account System (`ManagerPrincipal` & `AuthProviderRegistry`)

Mesh authorization builds directly on the provider-agnostic Host Auth Core in `cordisx/packages/cli`:

- **Principals**: `ManagerPrincipal` (`packages/cli/src/cli/manager-auth-principal.ts`) with `owner` (`role: 'admin'`), `member` (`role: 'member' | 'viewer'`), and `guest` (`kind: 'guest'`, `role: 'viewer'`, scoped by `ManagerGuestSessionScope`).
- **Identity Providers**: `AuthProviderRegistry` / `ManagerAuthProviderV1` (`packages/cli/src/cli/manager-auth-providers.ts`) — e.g., Feishu OAuth (`auth-providers/feishu-auth-provider.ts`) or any future OIDC/local plugin.
- **Account Store**: `ManagerAccountStore` (`packages/cli/src/cli/manager-account-store.ts`, `<CORDISX_HOME>/accounts.json`) storing `ManagerAccountRecord` (`accountId`, `role`, `status`, `identities[]`).

#### Cross-Peer Principal Assertion

When a human or CLI user authenticated on Peer A performs an action targeting Peer B (or submits a cluster desired-state patch), Peer A constructs a short-lived (60s TTL) signed assertion:

```ts
export interface MeshPrincipalAssertion {
  readonly version: 1
  readonly meshId: string
  readonly originNodeId: string
  readonly principalKind: 'owner' | 'member' | 'guest'
  readonly accountId?: string
  readonly role: 'admin' | 'member' | 'viewer'
  readonly guestScope?: {
    readonly shareId: string
    readonly providerId: string // e.g. "mesh:<targetNodeId>:<remoteProviderId>"
    readonly remoteSessionId: string
    readonly allowLiveStream: boolean
  }
  readonly issuedAtMs: number
  readonly expiresAtMs: number
  readonly originSignature: string // Ed25519 signature by originNodeId
}
```

Peer B verifies: (1) `originNodeId` is an active non-revoked peer, (2) `originSignature` is valid and unexpired, (3) for `admin`/`member` mutations, `accountId` is active with sufficient role in the replicated Mesh account directory (with local-owner bootstrap allowed on the initiating node), and (4) for `guest`, the target operation strictly matches `guestScope`.

#### Mesh RBAC Matrix

| Capability                                             | `owner` / `admin` | `member` | `viewer` |     `guest` (scoped share)     |
| ------------------------------------------------------ | :---------------: | :------: | :------: | :----------------------------: |
| View Mesh peer topology, health, drift                 |        Yes        |   Yes    |   Yes    |        **No** (blocked)        |
| Discover & read sessions across peers                  |        Yes        |   Yes    |   Yes    | **Single scoped session only** |
| Stream live SSE / Agent Trace on remote peer           |        Yes        |   Yes    |   Yes    | **Only if `allowLiveStream`**  |
| Create / send / steer / interrupt remote session       |        Yes        |   Yes    |    No    |             **No**             |
| Mutate Desired State (Core, Runtimes, Plugins, Models) |        Yes        |    No    |    No    |             **No**             |
| Invite / revoke Mesh peers & manage Tier B keys        |        Yes        |    No    |    No    |             **No**             |

Guest requests to `/api/mesh/*` are added to `GUEST_BLOCKED_API_EXACT` / `GUEST_BLOCKED_API_PREFIXES` in `manager-auth-principal.ts` (fail-closed).

### 2.4 Trust Zones, Directed Isolation & Delegated Subtree Routing

To support operators who manage heterogeneous trust contexts from a single machine — for example, a Work Mac (`A`) managing both Work nodes (`B`, `D`, `E`, where `B` also manages `D` and `E`) and a Personal Home Mac (`C`) without exposing `B`, `D`, `E`, or any Work sessions/configs/plugins/credentials to `C` — Mesh v1 adds a first-class **Trust Zones & Directed Isolation Model** (full specification in [mesh-isolation-zones.md](mesh-isolation-zones.md)):

1. **Multi-Zone Node Membership (`MeshZoneId`)**: A single node retains one local Ed25519 identity (`identity.key`, `nodeId`) while joining multiple independent zones (`zone:work`, `zone:personal`, etc.). Each zone maintains isolated `peers.json`, isolated `desired-state.db.json`, and an isolated Gossip boundary under `<CORDISX_HOME>/mesh/zones/<zoneId>/`. Cross-zone Gossip forwarding is strictly prohibited by protocol.
2. **Directed Peer Link Policy (`MeshPeerLinkPolicy`)**: Every peer edge is bound to a single `zoneId` and carries:
   - `controlDirection`: `'mutual' | 'manage-outbound' | 'managed-inbound' | 'observe-only'` (e.g., `A -> C` is `manage-outbound`; `C -> A` is `managed-inbound`);
   - `exportScopes`: explicit fail-closed allowlist of session/workspace/config/plugin scopes exported over that edge (only items tagged for `zoneId`, never items belonging to another zone);
   - `relayMembership`: `boolean` (`false` enforces a strict topology visibility wall so `C` sees only `A` and never learns about other peers).
3. **Delegated Subtree Routing (`MeshDelegatedRouteHop`)**: Within a single `zoneId`, an origin node (`A`) can manage leaf nodes (`D`, `E`) either directly or through a delegated manager (`B`) using hop-bounded, loop-free signed forwarding (`A -> B -> D, E`). Target nodes verify `A`'s original `MeshPrincipalAssertion` plus `B`'s signed hop attestation end-to-end; delegated routes can never cross zone boundaries.
4. **Backward Compatibility**: All zone, link-policy, and delegated-route fields in `@cordisx/protocol/mesh/v1` are optional and additive so single-zone Phase 1 peers remain fully wire-compatible.

---

## 3. Unified 4-Object Declarative Desired-State Model

Any authorized `admin` on **any** peer can inspect or edit the cluster's desired state. The desired state governs four first-class objects mapped cleanly onto existing `HomeConfig` primitives (`packages/cli/src/config/home-config.ts`).

### 3.1 Object 1: CordisX Core (`core`)

Governs the CordisX Host binary/package version and cluster-wide Host policy templates:

```ts
export interface MeshDesiredCore {
  readonly release: {
    readonly channel: 'stable' | 'dev' | 'pinned'
    readonly pinnedVersion?: string // required when channel === 'pinned'
    readonly rolloutPolicy?: MeshRolloutPolicy
  }
  readonly webAccessTemplate?: {
    readonly enabled?: boolean
    readonly publicOriginPattern?: string // e.g. "https://{nodeName}.mesh.example.com"
  }
  readonly auth?: {
    /** Provider-agnostic definitions matching HomeConfigAuth (non-secret fields only). */
    readonly providers?: Readonly<
      Record<string, Readonly<Record<string, unknown>>>
    >
  }
  readonly executionDefaults?: {
    readonly chatExecution?: Record<string, unknown> // ChatExecutionDefaults
    readonly chatCreation?: Record<string, unknown> // CodexCreationDefaults
    readonly approvalReview?: Record<string, unknown> // ApprovalReviewConfiguration
  }
  readonly marketplaceSources?: readonly Record<string, unknown>[] // HomeConfigMarketplaceSource[]
  readonly skills?: readonly string[]
}
```

_Local-only boundary_: `webAccess.bindHost`, `webAccess.port`, TLS cert file paths, and local `dataMode` filesystem roots are never part of `core` desired state.

### 3.2 Object 2: Runtimes (`runtimes`)

Governs agent runtimes (`codex`, `claude-code`, `agy`, `dsh`, `aiden`, `cli-proxy-api`) with explicit **capability filtering** so heterogeneous clusters never error on platform-specific runtimes:

```ts
export interface MeshNodeSelector {
  readonly os?: readonly ('darwin' | 'linux' | 'win32')[]
  readonly arch?: readonly ('arm64' | 'x64')[]
  readonly groups?: readonly string[]
  readonly requiresDesktopUi?: boolean
}

export interface MeshDesiredRuntimeEntry {
  readonly id:
    | 'codex'
    | 'claude-code'
    | 'agy'
    | 'dsh'
    | 'aiden'
    | 'cli-proxy-api'
  readonly enabled: boolean
  readonly targetVersion?: string // semver, dist-tag, or "managed-latest"
  readonly installStrategy?: 'managed' | 'detect-only'
  readonly selector?: MeshNodeSelector
  readonly runtimeConfig?: Readonly<Record<string, unknown>>
  readonly rolloutPolicy?: MeshRolloutPolicy
}
```

- Example: `agy` desktop-managed runtime (`channel-agy-native.ts`) declares `selector: { os: ['darwin'], requiresDesktopUi: true }`. A headless Linux server evaluates the selector, records `status: 'skipped-unsupported'` in its `ObservedNodeState`, and remains `in-sync`.

### 3.3 Object 3: Plugins & 4-Layer Config Inheritance (`plugins`)

Governs installed plugins (`HomeConfigPlugin`: Marketplace/npm/git source, target version, enabled flag) plus both renderer plugin configs (`profiles[profileId].config`) and Host-only Node service configs (`services[serviceId]`).

Every plugin config key resolves deterministically through **4 inheritance layers** (lowest to highest precedence):

| Layer                  | Scope Key       | Replicated? | Purpose                                                                                                                                                                                                                 |
| ---------------------- | --------------- | :---------: | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **1. `mesh-default`**  | `mesh-default`  |     Yes     | Cluster-wide baseline (e.g., default enabled plugins, shared UI/channel defaults)                                                                                                                                       |
| **2. `group`**         | `group:<name>`  |     Yes     | Role-based specialization (e.g., `prod-bot`, `dev`, `mac-desktop`). If a node belongs to multiple groups, groups apply in explicit deterministic `groupPriority` order (alphabetical fallback).                         |
| **3. `node-override`** | `node:<nodeId>` |     Yes     | Explicit per-node customization editable from any admin peer (e.g., enabling a debug plugin on one devbox)                                                                                                              |
| **4. `local-only`**    | `local`         |  **Never**  | Machine-local values stored in `<CORDISX_HOME>/mesh/local-overrides.json`: listen ports, `bindHost`, local filesystem paths (`codexHome`, `stateDirectory`, `dataDir`), `identity.key`, SSH agent sockets, IPC sockets. |

```ts
export interface MeshDesiredPluginEntry {
  readonly pluginId: string
  readonly source: {
    readonly kind: 'marketplace' | 'npm' | 'git'
    readonly ref: string // package name or git URL
    readonly sourceId?: string // Marketplace source id
  }
  readonly targetVersion: string // semver or range
  readonly enabled: boolean
  readonly selector?: MeshNodeSelector
  /** Layered renderer config (deep-merged per field path across Layers 1-4). */
  readonly rendererConfig?: Readonly<Record<string, unknown>>
  /** Layered Host Node service config (keyed by serviceId, matching HomeConfigPlugin.services). */
  readonly serviceConfigs?: Readonly<
    Record<string, Readonly<Record<string, unknown>>>
  >
}
```

### 3.4 Object 4: Model Services & Tiered Credential Sharing (`modelServices`)

Replicates provider declarations (`HomeConfigModelServiceProvider` from `packages/cli/src/config/home-config-model-service.ts`) and model preferences (`ModelPreferencesMap` from `packages/cli/src/config/home-config-model-preferences.ts`, preserving `defaultModelId` vs. `hiddenModelIds` mutual-exclusion normalization).

```ts
export type MeshCredentialTier =
  | 'tier-a-proxy'
  | 'tier-b-e2e-sync'
  | 'tier-c-local-only'

export interface MeshDesiredModelService {
  readonly id: string
  readonly kind: 'model-service'
  readonly displayName: string
  readonly baseUrl: string
  readonly protocols: readonly (
    | 'anthropic-messages'
    | 'openai-responses'
    | 'openai-completions'
    | 'google-generative-ai'
  )[]
  readonly runtimeProtocols?: Readonly<Partial<Record<'agy' | 'dsh', string>>>
  readonly models?: Readonly<Record<string, readonly string[]>>
  readonly responseModelAliases?: Readonly<Record<string, readonly string[]>>
  readonly appliesTo?: readonly string[]
  readonly runtimeOptions?: Readonly<Record<string, unknown>> | null
  readonly timeoutMs?: number
  readonly enabled: boolean
  readonly credentialPolicy: {
    readonly tier: MeshCredentialTier
    readonly originNodeId: string // node holding the source secret / OAuth login
    /** Tier A/B: groups or nodeIds authorized to proxy or decrypt this service. */
    readonly allowedGroups?: readonly string[]
    readonly allowedNodeIds?: readonly string[]
    /** Tier B only: per-recipient X25519+AEAD wrapped secret envelopes. */
    readonly wrappedSecrets?: Readonly<
      Record<string, {
        readonly epoch: number
        readonly alg: 'x25519-xchacha20poly1305'
        readonly ephemeralPubKey: string
        readonly nonce: string
        readonly ciphertext: string
      }>
    >
  }
}
```

#### Three-Tier Credential Model

- **Tier A — Zero-Secret Proxy (Default for OAuth / Personal / FakeModel Logins)**:
  - The origin peer holding the OAuth session, local FakeModel bridge, or API key exposes `/mesh/v1/model-proxy/:serviceId/*` (authenticated via Mesh Ed25519 + RBAC allowlist).
  - Authorized remote peers run a local loopback listener (`http://127.0.0.1:<localPort>/mesh-proxy/<serviceId>`) and project that loopback URL into their local runtime config (Codex `config.toml`, Claude Code / AGY / DSH model config).
  - Secrets **never** leave the origin node; revoking access or taking the origin offline immediately stops proxying.
- **Tier B — Trusted-Peer E2E Encrypted Sync**:
  - For production or high-throughput API keys where direct upstream calls are preferred without proxy latency.
  - An `admin` explicitly selects `tier-b-e2e-sync` and authorizes target `allowedNodeIds` / `allowedGroups`. The origin peer encrypts the secret value separately for each authorized recipient's X25519 public key (derived from its Ed25519 identity) and writes only ciphertext into `wrappedSecrets[targetNodeId]`.
  - Unauthorized peers see opaque ciphertext they cannot decrypt. On peer revocation, the origin increments `epoch` and re-wraps for remaining peers (and flags the rotated upstream key for operator rotation).
- **Tier C — Local-Only Secrets**:
  - Tagged `tier-c-local-only`. Neither proxied nor synced; remote peers see the service metadata only if explicitly exported without secrets (aligning with `model-export-command.ts`'s fail-safe `includeValues: false` default).

---

## 4. Decentralized Replication & Conflict Convergence

### 4.1 Signed Causal Patches

Every desired-state mutation on any peer produces an immutable, signed `MeshDesiredStatePatch`:

```ts
export interface MeshPatchOp {
  readonly op: 'set' | 'delete'
  readonly path: string // Canonical JSON Pointer, e.g. "/plugins/conversations/rendererConfig/theme"
  readonly value?: unknown // omitted for 'delete' (creates tombstone)
}

export interface MeshDesiredStatePatch {
  readonly schemaVersion: 'mesh/v1'
  readonly patchId: string // sha256(canonicalJson(payloadWithoutSignature))
  readonly meshId: string
  readonly scope: 'mesh-default' | `group:${string}` | `node:${string}`
  readonly domain:
    | 'core'
    | 'runtimes'
    | 'plugins'
    | 'modelServices'
    | 'accounts'
    | 'membership'
  readonly hlc: string // "<wallMs-13digits>:<logical-4digits>:<nodeId>"
  readonly versionVector: Readonly<Record<string, number>>
  readonly ops: readonly MeshPatchOp[]
  readonly signer: {
    readonly nodeId: string
    readonly principalId: string
    readonly role: 'admin'
  }
  readonly signature: string // Ed25519 signature by signer.nodeId
}
```

### 4.2 Field-Level Merge (Scoped LWW-Element-Map)

To guarantee strong eventual consistency without clobbering unrelated edits:

1. **Per-Scope Isolation**: State is stored as a map keyed by `(scope, domain, path) -> { op, value?, hlc, patchId, signer }`. Editing `scope: "node:node_abc"` **never** writes to or conflicts with `scope: "mesh-default"` or `scope: "group:prod-bot"`.
2. **Deterministic Tie-Breaking**: When two peers concurrently edit the exact same `(scope, domain, path)`, the entry with the lexicographically greater `hlc` wins (`wallMs`, then `logical`, then `nodeId`).
3. **Concurrent Field Merges**: Concurrent edits on different paths (e.g., Peer A changes `modelPreferences.codex.defaultModelId` while Peer B adds a plugin under `plugins.pet`) commute and merge cleanly with zero conflict.
4. **Tombstone Compaction**: `delete` operations store a tombstone carrying their `hlc` so stale peers cannot resurrect deleted entries. Tombstones are retained for 30 days (configurable); peers offline longer than the compaction window resync from a signed state snapshot.

### 4.3 Anti-Entropy Gossip & Offline Catch-Up

- **Push-on-Write**: When a peer accepts a local mutation, it immediately pushes the signed patch to all currently connected peers over `/mesh/v1/sync/patches`.
- **Periodic Anti-Entropy (15s Heartbeat Digest)**: Every peer exchanges a compact `{ versionVector, stateMerkleRoot }` digest with a random subset of peers (fanout `k = 3`, or all peers when cluster size `<= 8`).
- **Delta Pull**: Whenever Peer A observes that Peer B's `versionVector` dominates any entry in Peer A's vector, Peer A calls `POST /mesh/v1/sync/deltas` with its `versionVector`, receives the missing patches in causal order, verifies every Ed25519 signature and RBAC signer authority, and applies them atomically to `<CORDISX_HOME>/mesh/desired-state.db.json`.
- **Offline Catch-Up**: A laptop sleeping for days reconnects, exchanges its stale `versionVector`, pulls only missing deltas (or a signed snapshot if past the compaction window), and converges automatically.

---

## 5. Safe Node-Local `DesiredStateReconciler`

Each peer runs a local `DesiredStateReconciler` that projects the effective desired state for `(self.nodeId, self.groups, self.capabilities, localOverrides)` and converges the host safely.

```mermaid
stateDiagram-v2
  [*] --> InSync
  InSync --> Drifted: DesiredStatePatch applied
  Drifted --> WaitingCanary: Prior canary stage not healthy
  WaitingCanary --> Drifted: Prior stage healthy
  WaitingCanary --> Halted: Prior stage failed-rolled-back
  Drifted --> DeferredActiveSessions: Restart needed & sessions active
  DeferredActiveSessions --> Reconciling: Sessions idle or drain timeout
  Drifted --> Reconciling: Hot-reloadable or idle
  Reconciling --> HealthProbing: Candidate staged & activated
  HealthProbing --> InSync: Probes pass (promote active, prune >1 old)
  HealthProbing --> RollingBack: Probe timeout / crash
  RollingBack --> FailedRolledBack: Restored lastGood + broadcast event
```

### 5.1 Drift Detection & Observed State

On every patch apply and periodic 30s audit, the reconciler compares projected Desired State against live local state and computes `ObservedNodeState`:

- Per-object status (`core`, each `runtime`, each `plugin`, each `modelService`): `in-sync` | `drifted` | `waiting-canary` | `deferred-active-sessions` | `reconciling` | `failed-rolled-back` | `skipped-unsupported`.
- Observed versions, active session count, last reconciled `hlc`, and structured diagnostic if failed.
- Summarized in `MeshNodeDescriptor.observedStateHash` and streamed to peers for UI/CLI visibility (`cordisx mesh status --drift`).

### 5.2 Canary / Staged Rollouts

`MeshRolloutPolicy` enables zero-surprise upgrades across heterogeneous fleets:

```ts
export interface MeshRolloutPolicy {
  readonly stages: readonly {
    readonly group: string // e.g. 'dev', then 'mac-local', then 'prod-bot'
    readonly minBakeMs: number // minimum healthy dwell time before next stage proceeds
  }[]
  readonly haltOnFailure: boolean // default true
}
```

A node in stage `N` checks gossiped `ObservedNodeState` of peers in stage `N - 1`:

- Proceeds only when all online peers in stage `N - 1` report `in-sync` for the target version for at least `minBakeMs`.
- Immediately halts (`waiting-canary` -> `halted`) if **any** peer in an earlier stage broadcasts a `ReconcileFailureEvent` for that target version.

### 5.3 Active-Session Drain & Graceful Restart Policy

Changes split into two classes (reusing `HomeConfigServiceApplies` semantics from `packages/cli/src/config/home-config-plugin.ts`):

- **Hot-Apply (No Restart)**: Model preferences, Tier A proxy routes, renderer plugin config updates, Marketplace source additions. Applied immediately without interrupting running sessions.
- **Restart-Required**: CordisX Core upgrades, runtime binary upgrades, or plugin service changes marked `app-restart` / `service-restart`.
  - Reconciler queries `ProviderFleet` for live running turns (`activeSessionCount`).
  - Per-node/group restart policy:
    - `defer-until-idle` _(default for interactive `mac-local`)_: Marks node `deferred-active-sessions` and applies once all active turns complete.
    - `drain-with-timeout` _(default for `prod-bot`)_: Marks node `draining` (stops accepting new Mesh-dispatched sessions), waits up to `drainTimeoutMs` (default 15m), then restarts gracefully.
    - `immediate`: Reserved for explicit operator override or emergency patches.

### 5.4 Health-Gated Automatic Rollback (`active + 1` Hygiene)

Building on the atomic `lastGoodRevision` / `candidate` pattern in `HomeConfigPluginServiceProfile` and `packages/cli/src/app-launcher/runtime-install.ts`:

1. **Staging**: New Core or runtime artifacts are downloaded and unpacked into an isolated versioned slot (`<CORDISX_HOME>/versions/<component>/<version>`).
2. **Atomic Switch**: The `active` symlink flips atomically while retaining the previous known-good version in the `rollback` slot. Older versions beyond `active + 1` are pruned only **after** the new version passes health checks.
3. **Health Probe (`healthCheckTimeoutMs`, default 30s)**:
   - Verifies Host HTTP `/api/health` responds `200 OK`.
   - Verifies Mesh peer identity & listener bind succeed.
   - Verifies all enabled local runtime adapters report `ready` (or `idle`) in `ProviderFleet`.
4. **Automatic Rollback & Failure Broadcast**:
   - If the process crashes during boot or fails any health probe within `healthCheckTimeoutMs`, the supervisor/reconciler atomically flips back to `rollback`, restarts the healthy version, records the failed target version in a local quarantine ledger (preventing infinite retry loops), and broadcasts a signed `ReconcileFailureEvent` to the Mesh.

---

## 6. Cross-Node Conversation Discovery, Routing & Unified UI/CLI

### 6.1 `MeshPeerProviderConnection` in `ProviderFleet`

CordisX's Unified Agent Control Plane already aggregates heterogeneous runtimes through `ProviderFleet` (`packages/cli/src/providers/fleet.ts`) and the `ProviderConnection` interface (`packages/cli/src/providers/contracts.ts`):

- `LocalCodexProviderConfig` (`kind: 'local-codex'`, including SSH-paired workspaces)
- `LocalPlatformRuntimeConfig` (`kind: 'local-acp'`, `runtime: 'dsh' | 'claude-code' | 'agy'`)
- `NativeCliRuntimeConfig` (`kind: 'native-cli-acp'`, `runtime: 'claude-code' | 'aiden'`)
- `CliProxyProviderConfig` (`kind: 'cli-proxy-api'`)

Mesh extends `ProviderFleet` with a single new adapter class: **`MeshPeerProviderConnection`** (`kind: 'mesh-peer'`), registered dynamically for each online paired peer.

- **Canonical Provider Addressing**: Remote providers are projected as `mesh:<nodeId>:<remoteProviderId>` with `hostId: nodeId`.
- **Zero-Breakage `plugin-conversations` Compatibility**: `plugin-conversations/src/runtime-targets.ts` already keys models and sessions by `[hostId, providerId, modelId]` and `[providerId, remoteSessionId]`. By populating `hostId = nodeId` and `providerId = mesh:<nodeId>:<remoteProviderId>`, existing routing, selection, continuation, and guest-share filtering work without changing the core session-ref tuple.
- **Full Operation Coverage**:
  - `listModels()`: Aggregated from peer capability snapshots (cached + refreshed on change).
  - `listSessions()`: Fan-out query to online peers with bounded timeout (default 2.5s per peer) + cursor merge.
  - `readSession()`, `createSession()`, `sendTurn()`, `steerTurn()`, `interruptTurn()`: Proxied directly to the owning peer over `/mesh/v1/tasks/*` with `MeshPrincipalAssertion`.
  - **Live SSE & Agent Trace**: `GET /mesh/v1/tasks/:providerId/:sessionId/events` streams normalized agent events and Agent Trace frames back through the local Host SSE endpoint to `plugin-conversations` and `plugin-agent-trace`.

### 6.2 Unified Web UI & CLI Experience

- **Web Manager (`plugin-conversations`)**:
  - Session list displays a compact **Node Badge** (e.g., `mac-local`, `dev-linux-01`, `prod-bot-01`) and supports filtering by node or group.
  - New Conversation composer allows selecting any online peer + runtime + workspace `cwd` on that peer.
- **CLI (`cordisx task` & `cordisx mesh`)**:
  - `cordisx task list --node all | <nodeId|group>`
  - `cordisx task create --node dev-linux-01 --runtime claude-code --cwd /srv/repo "..."`
  - `cordisx task read|send|steer|interrupt|trace <sessionRef>` (automatically routes to owning peer from `mesh:<nodeId>:*` prefix).
- **Graceful Offline Degradation**:
  - If Peer B disconnects, Peer A immediately marks `mesh:<peerB>:*` connections as `state: 'unavailable'` in `ProviderFleet` (using existing `ProviderConnectionState`).
  - Cached session summaries from Peer B remain visible in a dimmed `offline` section (read-only if locally cached), dispatch/steer controls disable with an explicit `"Peer dev-linux-01 is offline (last seen 4m ago)"` diagnostic, and local + other online peers remain 100% responsive.

### 6.3 Coexistence & Gradual Unification with Paired SSH Remote Workspaces

Existing paired SSH remote workspaces (`packages/cli/src/providers/ssh-workspace-config.ts`, `ssh-workspaces.v1.json`, provider IDs `ssh-codex-<hash>`) remain **fully supported** for agentless remote hosts where only `codex` CLI is installed and no CordisX daemon is running.

| Dimension                   | Paired SSH Workspace (`ssh-workspaces.v1.json`) | CordisX Mesh Peer (`@cordisx/protocol/mesh/v1`)                                                                |
| --------------------------- | ----------------------------------------------- | -------------------------------------------------------------------------------------------------------------- |
| Remote prerequisite         | SSH + `codex` CLI only (agentless)              | CordisX daemon running on remote host                                                                          |
| Runtimes supported          | Codex CLI only                                  | All runtimes (`codex`, `claude-code`, `agy`, `dsh`, `aiden`)                                                   |
| Desired-state & plugin sync | None                                            | Full 4-object declarative sync + auto-rollback                                                                 |
| Model credential sharing    | Local to SSH host                               | Tier A Zero-Secret Proxy & Tier B E2E Sync                                                                     |
| Migration path              | Coexists indefinitely                           | `cordisx mesh migrate-ssh <workspaceId>` installs/pairs CordisX and optionally reuses the SSH tunnel transport |

---

## 7. Security Considerations & Threat Model

1. **Compromised Peer Node**: An admin revokes the node via `cordisx mesh revoke <nodeId>` from any other peer. Gossiped revocation terminates transports, strips the node's ability to sign patches or assertions, and triggers Tier B secret epoch rotation.
2. **Replay & Tampering**: All Mesh RPC requests and patches are Ed25519-signed with HLC timestamps and nonces; unsigned or stale (>60s) RPCs are rejected fail-closed.
3. **Privilege Escalation via Member/Guest**: `MeshDesiredStatePatch` signatures are verified against the `admin` role on every receiving peer, not just the originating peer. A compromised `member` browser session cannot forge an `admin` patch.
4. **Secret Exfiltration**: `local-only` paths and Tier C secrets are blocked by a schema-level allowlist before serialization; Tier A proxies validate `allowedNodeIds`/`allowedGroups` per request and never expose raw upstream tokens to callers.
5. **Cross-Zone Leakage & Topology Inference**: Multi-zone nodes enforce strict per-zone storage, forbid cross-zone Gossip and delegated forwarding (`canMeshEdgeRelayMembership`, `validateMeshDelegatedRoute`), and filter all exported resources fail-closed via `canMeshEdgeExportScope` so isolated peers (e.g., `C` in `zone:personal`) have zero visibility into other zones (`zone:work`) or non-exported resources.

---

## 8. Next Steps

Proceed to the companion [Phased Delivery Roadmap, Package Ownership, and Phase 1 Acceptance Plan](mesh-desired-state-roadmap.md) for the Phase 1 -> Phase 2 -> Phase 3 execution breakdown, concrete repository/file ownership, storage layout, and Phase 1 acceptance criteria.
