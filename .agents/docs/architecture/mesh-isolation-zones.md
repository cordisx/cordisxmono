# CordisX Mesh Trust Zones, Directed Isolation & Delegated Subtree Routing

> **Status**: Proposed Architecture Extension (Companion to [Mesh Desired-State RFC](mesh-desired-state-rfc.md))
> **Date**: 2026-12-14
> **Target Protocol Contract**: `@cordisx/protocol/mesh/v1` (backward-compatible additive extension)
> **Companion Documents**: [CordisX Mesh RFC](mesh-desired-state-rfc.md) · [Phased Delivery Roadmap & Acceptance Plan](mesh-desired-state-roadmap.md)
>
> _Maturity note (per [documentation rules](../../rules/documentation.md)):_ This document specifies the normative multi-zone isolation, directed peer link policy, scoped context export, and delegated subtree routing model. It does **not** imply that Host-side runtime enforcement is already implemented or released.

---

## 1. Motivation: Asymmetric & Multi-Context Fleets

A flat, single-mesh peer table assumes every paired peer may discover every other peer and share one unified desired-state plane. In practice, a single operator machine frequently bridges **strictly isolated trust contexts**:

- **Work Mac `A`** manages a **Work** fleet (`B`, `D`, `E`, where `B` also manages `D` and `E` as a delegated subtree) **and** simultaneously manages a **Personal** node (`C`, Home Mac).
- **`C` (Home Mac)** must see **only `A`** — and **only** the `personal`-scoped sessions, workspaces, configs, and plugins that `A` explicitly exports to `C`.
- **`C` must have ZERO visibility** into `B`, `D`, `E`, or any `work`-scoped conversations, configs, plugins, or credentials on `A`.

```mermaid
flowchart LR
  subgraph ZoneWork["zone:work (Isolated Peers, Gossip & Desired State)"]
    A_w["Node A (Work Mac)<br/>zone:work membership"]
    B["Node B (Work Team Lead)<br/>zone:work"]
    D["Node D (Work Worker 1)<br/>zone:work"]
    E["Node E (Work Worker 2)<br/>zone:work"]

    A_w <-->|"mutual<br/>relayMembership: true"| B
    B <-->|"manage-outbound / managed-inbound<br/>delegatedSubtree"| D
    B <-->|"manage-outbound / managed-inbound<br/>delegatedSubtree"| E
    A_w -.->|"direct OR delegated via B<br/>(single-zone signed hop)"| D
    A_w -.->|"direct OR delegated via B<br/>(single-zone signed hop)"| E
  end

  subgraph ZonePersonal["zone:personal (Isolated Peers, Gossip & Desired State)"]
    A_p["Node A (Work Mac)<br/>zone:personal membership"]
    C["Node C (Home Mac)<br/>zone:personal"]

    A_p -->|"manage-outbound<br/>exportScopes: ['zone:personal']<br/>relayMembership: false"| C
    C -.->|"managed-inbound (observe exported personal only)<br/>ZERO visibility into B, D, E or zone:work"| A_p
  end

  A_w x--x|"HARD PROTOCOL FENCE<br/>No cross-zone gossip, export, or routing"| A_p
```

---

## 2. Multi-Zone Node Membership

A single CordisX node retains **one** machine-local Ed25519 identity (`<CORDISX_HOME>/mesh/identity.key`, `nodeId`), while participating in **zero or more independent isolation zones** identified by `MeshZoneId` (`^zone:[a-z0-9][a-z0-9._-]{0,63}$`, e.g., `zone:work`, `zone:personal`).

### 2.1 Hard Zone Isolation Invariants

1. **Isolated Storage per Zone**: Each zone owns its own peer table, revocation tombstones, desired-state CRDT store, and reconciler state under `<CORDISX_HOME>/mesh/zones/<zoneId>/`.
2. **Isolated Gossip Boundary**: Anti-entropy digests (`versionVector`, `stateMerkleRoot`), `PeerMembershipPatch`, `PeerRevocationRecord`, `MeshDesiredStatePatch`, and `ReconcileFailureEvent` payloads are strictly scoped to one `zoneId`.
3. **Hard Prohibition on Cross-Zone Forwarding**: A node belonging to both `zone:work` and `zone:personal` **MUST NEVER** forward membership descriptors, revocations, desired-state patches, model proxies, or delegated task RPCs from one `zoneId` to another — even if an operator misconfigures an allowlist.
4. **Backward Compatibility**: Single-zone Phase 1 clusters that omit `zoneId` continue to validate cleanly under `@cordisx/protocol/mesh/v1` (implicitly operating in a single default zone).

### 2.2 Per-Zone Local Storage Layout

```text
<CORDISX_HOME>/mesh/
├── identity.key                        # 0600 machine-local Ed25519 private key (shared identity, never synced)
├── node.json                           # Local nodeId, displayName, joined zoneIds[]
├── local-overrides.json                # Layer 4 local-only fence (ports, paths, sockets)
└── zones/
    ├── zone:work/
    │   ├── peers.json                  # Trusted peers + MeshPeerLinkPolicy map + revocations (work only)
    │   ├── desired-state.db.json       # Isolated LWW-Map + versionVector (work only)
    │   └── reconciler-state.json       # Isolated reconciler state (work only)
    └── zone:personal/
        ├── peers.json                  # Trusted peers + MeshPeerLinkPolicy map + revocations (personal only)
        ├── desired-state.db.json       # Isolated LWW-Map + versionVector (personal only)
        └── reconciler-state.json       # Isolated reconciler state (personal only)
```

---

## 3. Directed Peer Link Policy (`MeshPeerLinkPolicy`)

Trust between two peers within a zone is modeled as a **directed edge** governed by `MeshPeerLinkPolicy` (stored per peer in `zones/<zoneId>/peers.json` and negotiated/bound at pairing time):

```ts
export type MeshZoneId = `zone:${string}`

export type MeshControlDirection =
  | 'mutual'
  | 'manage-outbound'
  | 'managed-inbound'
  | 'observe-only'

export type MeshExportScopeCategory =
  | 'sessions'
  | 'workspaces'
  | 'config'
  | 'plugins'
  | 'models'

export interface MeshPeerLinkPolicy {
  readonly zoneId: MeshZoneId
  readonly controlDirection: MeshControlDirection
  /** Explicit allowlist of scope/zone tags exported over this edge (fail-closed when empty). */
  readonly exportScopes: readonly string[]
  /** Whether membership/topology gossip is allowed across this edge (`false` = topology wall). */
  readonly relayMembership: boolean
  /** Optional resource category allowlist exported over this edge. */
  readonly exportCategories?: readonly MeshExportScopeCategory[]
  /** Optional maximum delegated forwarding hops permitted over this edge (0 disables delegation). */
  readonly maxDelegatedHops?: number
}
```

### 3.1 Directed Control Matrix (`canMeshEdgeControl`)

Each side of a peer link enforces its own local `MeshPeerLinkPolicy` fail-closed. From the perspective of the local node owning the edge:

| `controlDirection` | `outbound.observe` (Local reads Remote) | `outbound.manage` (Local controls Remote) | `inbound.observe` (Remote reads Local exported scopes) | `inbound.manage` (Remote controls Local) |
| ------------------ | :-------------------------------------: | :---------------------------------------: | :----------------------------------------------------: | :--------------------------------------: |
| `mutual`           |                   Yes                   |                    Yes                    |                          Yes                           |                   Yes                    |
| `manage-outbound`  |                   Yes                   |                    Yes                    |                          Yes                           |                  **No**                  |
| `managed-inbound`  |                   Yes                   |                  **No**                   |                          Yes                           |                   Yes                    |
| `observe-only`     |                   Yes                   |                  **No**                   |                          Yes                           |                  **No**                  |

- On Work Mac `A`, the edge to Home Mac `C` is `zoneId: 'zone:personal'`, `controlDirection: 'manage-outbound'`, `exportScopes: ['zone:personal']`, `relayMembership: false`.
  - `A` can list, read, create, steer, interrupt, and reconcile desired state on `C`.
  - `C` can observe only `A`'s explicitly exported `zone:personal` items; any mutating RPC (`create`, `turn`, `desired-state.mutate`, `peer.manage`) from `C` to `A` is rejected with `403 FORBIDDEN`.
- On Home Mac `C`, the complementary edge to `A` is `zoneId: 'zone:personal'`, `controlDirection: 'managed-inbound'`, `exportScopes: ['zone:personal']`, `relayMembership: false`.

### 3.2 Scoped Context Export (`canMeshEdgeExportScope`)

Every exportable local resource (conversation session, workspace, config slice, plugin entry, or model service) carries its owning `itemZones` / scope tags. Before returning any resource over `/mesh/v1/*` to a peer, the serving node evaluates `canMeshEdgeExportScope(itemZones, edgeLinkPolicy)`:

1. **Fail-Closed Default**: Untagged items (`itemZones.length === 0`) and edges with empty `exportScopes` are **never** exported.
2. **Cross-Zone Hard Fence**: If `itemZones` contains **any** `zone:*` tag other than `edgeLinkPolicy.zoneId` (e.g., `['zone:work']` or `['zone:work', 'zone:personal']` on a `zone:personal` edge), export is **unconditionally denied** — even if a foreign zone were listed in `exportScopes`.
3. **Explicit Allowlist Intersection**: At least one tag in `itemZones` must match an entry in `edgeLinkPolicy.exportScopes` (ignoring any foreign `zone:*` entries in `exportScopes`).
4. **Zero-Visibility Semantics**: Filtered resources are omitted from list/status responses and return `403 FORBIDDEN` (or opaque `404` when hiding existence) on direct read attempts.

### 3.3 Topology Visibility Wall (`canMeshEdgeRelayMembership`)

Gossiping a peer descriptor or membership patch across an edge requires `canMeshEdgeRelayMembership(sourceZoneId, targetLinkPolicy, targetPeerZoneId) === true`:

- Returns `false` whenever `targetLinkPolicy.relayMembership !== true`.
- Returns `false` whenever `sourceZoneId !== targetLinkPolicy.zoneId` or `targetLinkPolicy.zoneId !== targetPeerZoneId`.
- Consequently, setting `relayMembership: false` on `A -> C` guarantees `C` learns **only** about `A` — never about `B`, `D`, `E`, nor even other future `zone:personal` peers unless explicitly permitted.

---

## 4. Delegated Subtree Routing (`A -> B -> D, E`)

Within a **single** zone (`zone:work`), an organization may delegate management of worker nodes (`D`, `E`) behind an intermediate manager (`B`) that has direct network reachability to `D` and `E`.

```ts
export interface MeshDelegatedRouteHop {
  readonly nodeId: string
  readonly zoneId: MeshZoneId
  readonly forwardedAtMs: number
  readonly signature: string // Ed25519 forwarding attestation by this hop's nodeId
}
```

### 4.1 End-to-End Verification Rules (`validateMeshDelegatedRoute`)

When `A` dispatches a task or control RPC to `D` via delegated manager `B`:

1. **Original Principal Preserved**: The request retains `A`'s original signed `MeshPrincipalAssertion` (never replaced by `B`'s identity).
2. **Signed Hop Attestation**: `B` appends a `MeshDelegatedRouteHop` (`{ nodeId: B, zoneId: 'zone:work', forwardedAtMs, signature }`) signed with `B`'s Ed25519 key over the forwarded request digest and `A`'s assertion.
3. **Target Verification on `D` / `E`**:
   - Verifies `A`'s `MeshPrincipalAssertion` (active non-revoked peer in `zone:work`, valid signature, unexpired TTL, RBAC permitted).
   - Verifies `B`'s direct edge allows `inbound.manage` (or `inbound.observe` for read-only calls) and `maxDelegatedHops >= delegatedRoute.length`.
   - Runs `validateMeshDelegatedRoute(hops, expectedZoneId, maxHops)` enforcing:
     - **Single-zone invariant**: Every hop carries `hop.zoneId === expectedZoneId` (cross-zone forwarding is rejected fail-closed with `cross-zone-hop`).
     - **Loop freedom**: No `nodeId` may appear more than once in `hops` (`route-loop`).
     - **Hop bound**: `1 <= hops.length <= maxHops` (default `MESH_DEFAULT_MAX_DELEGATED_HOPS = 4`, `max-hops-exceeded`).
4. **Zero Cross-Zone Leakage**: Because `C` is in `zone:personal` and `B`/`D`/`E` are in `zone:work`, no delegated route can ever bridge `C` to `B`, `D`, or `E`.
