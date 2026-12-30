# CordisX UI & Product Design Guardrails

Read this rule before changing CordisX Web Manager, plugin UI, or Channel
agent-tool policies.

## UI Restraint & Component Reuse

- **Reuse Host UI Primitives**: Always use CordisX Host UI components, popovers,
  dialogs, and icons (`cordisx/ui`). If a shared primitive is missing, add it to
  the Host component library rather than hand-rolling one-off copies in plugins.
- **Structured Error Placement (History Messages vs Floating Toasts, Never Chrome Banners)**:
  Never insert error boxes, draft-conflict alerts, creation-check panels, or
  routine status banners into the sidebar top, chat header, or above the
  composer (they cause jarring layout jitter and visual clutter). Instead:
  - **Conversation / turn-level errors** (message send failure, creation
    disconnect/unknown outcome, permission denial during execution, unconfirmed
    turn receipt, model/runtime errors): render as a clean **error message entry
    inside the conversation's message history list** right below the affected
    turn so the user keeps full conversational context and recovery actions.
  - **Global / utility errors** (sidebar action failures, clipboard/export
    errors, pre-send file picker rejections): surface via a non-layout-shifting
    floating Toast notification only when the user genuinely needs to know.
  - Never show redundant coaching or status strips (e.g. "restored draft",
    "copied", or unsolicited "next send applies settings" bars).
- **Avoid Redundant Counts Beside Labels**: Do not render numeric item counts to
  the right of navigation, sidebar group, or picker tab labels unless the user
  explicitly requests a counter.
- **Preserve Real Visual Parity**: Exported previews and share cards should
  match the real Web Chat rendering (brand logo, timestamps, bubble geometry)
  without injecting synthetic role/model badges.

## Configuration & Settings Pages

- **Unified `SchemaForm`, Resizable Settings Sidebar & Consistent Outer Margins**:
  Host and plugin settings forms MUST render through the shared Host
  `SchemaForm` / `HostForm` system (`cordisx/ui`). The Settings left navigation
  column supports drag-resizing with persisted width. Every Settings sub-page
  MUST share ONE unified centered content column (`--cx-settings-max-width: 1000px`)
  and identical outer horizontal padding owned by the Settings shell so
  left/right whitespace NEVER jumps across sibling tabs; internal grids and
  controls adapt to available container width via `@container` queries rather
  than changing outer page margins.
- **Strict Shared Component Library & Semantic Icons**: Never hand-roll custom
  `<input>`, `<select>`, `<button>`, toggle switches, segmented controls, search
  bars, or modal dialogs inside individual pages or plugins — always use Host's
  shared TDesign / `cordisx/ui` primitives (`SchemaForm`, `HostDialog`,
  `SearchToolbar`, `IconButton`, `SelectField`, `EmptyState`, `LoadingState`,
  TDesign `Button`/`Switch`/`Input`/`Select`/`RadioGroup`). Every navigation
  item, page header, card, and toolbar action must have a distinct, semantically
  accurate `HostIcon` (zero missing icons, zero duplicate sidebar icons), while
  standard form field rows stay cleanly iconless.
- **Progressive Interaction Hierarchy (Sub-Pages, Drawers, Popovers, Dialogs — Never Cram One Page)**:
  Keep every primary page focused on ONE cohesive core surface (a clean entity
  list, a focused form, or an overview graph). Move secondary, deep, or
  infrequent interactions into the appropriate secondary layer rather than
  stacking multiple editors and tables onto a single scrolling page:
  - **Sub-page** (`← Parent / Child`): dedicated multi-field configuration or
    detail views (e.g. `模型服务 → 默认模型偏好`, `插件 → 详情`).
  - **Dialog / Drawer (`HostDialog`)**: contextual multi-control editors and
    confirmations (e.g. permission tree editor, add-node/invite flow,
    node/link policy inspector).
  - **Popover / Dropdown**: compact, single-step filters, quick actions, and
    overflow menus.
- **Unified Item-List / Collection Standard (`模型服务` / `已安装插件` Reference)**:
  Most item-list and entity-collection views (including `账号管理`, `角色组`,
  `登录方式`, `API 密钥`, `节点集群`, `链接管理`, `通知规则`, `扩展点`, `路由`,
  and plugin item collections) MUST follow the unified layout, toolbar, card
  geometry, spacing, and visual style established by **`模型服务`
  (`ModelServicesPage`)** and **`已安装插件` (`PluginsPage`)** (shared `browse`
  column + concise top search/filter/action bar + consistent Host collection
  cards/rows). Toolbar actions on `SearchToolbar` (create/add `+`, global
  defaults/policy `⚙️`, filter) MUST use compact Host `IconButton`s with
  uniform **`8px` rounded-square `border-radius`** (`--cx-action-radius: 8px`,
  never mixing `12.5px`/circle pills with `6px`/`8px` squares) and descriptive
  tooltips — NEVER chunky blue text rectangles crammed into the search bar.
  Row-level action icon groups (`复制`, `编辑`, `删除`, `收藏`, `置顶` 等) MUST
  use the shared Host **`RowActions`** component (matching `模型服务` model
  row hover-reveal action bar geometry, subtle surface, and uniform `28×28` /
  `8px`-radius icon buttons) instead of per-page bespoke action button styles.
- **SWR Automatic Revalidation (No Manual Refresh Buttons)**: Settings lists
  and overview pages MUST use Stale-While-Revalidate (display cached/previous
  data immediately without flicker, revalidate automatically on mount, window
  `focus`, `visibilitychange`, and post-mutation) instead of placing permanent
  manual `🔄` refresh buttons in healthy toolbars (reserve explicit `重试`
  actions strictly for error states). Do not invent ad-hoc list styling per
  page, and **never inject inline configuration forms above or below an
  item-list page's collection** — secondary configuration belonging to a list
  page MUST open as a dedicated **sub-page** (with standard back navigation to
  the parent list page, using the `form` layout) or a concise toolbar overlay.
- **Root-Level `HostThemeProjection` (Zero Default Blue Leakage)**: Attach
  `HostThemeProjection` automatically at the Manager shell root (`ManagerApp`)
  so every Settings page, secondary page, dialog, and TDesign control (`Button`,
  `Switch`, `Select`, `Input`, `Tabs`) inherits CordisX's monochrome Host theme
  tokens without per-page boilerplate and never leaks TDesign's raw `#0052d9`
  default blue.
- **Extend `SchemaForm` / `HostForm` Instead of Bypassing It**: Every settings
  or configuration form section (including layered platform/user preferences,
  custom upload/preview fields, and per-field lock/override controls) MUST
  render through the unified `SchemaForm` / `HostForm` renderer — NEVER borrow
  `.cxf-form-grid` CSS shells to hand-roll bespoke form rows. Whenever a real
  product requirement exceeds `SchemaForm`'s current API (e.g. group header
  actions, group leading preview banners, field badges/trailers, custom control
  renderers, or shared scope switches), expand `SchemaForm` / `HostForm` cleanly
  as a first-class reusable capability instead of working around it. Do not mark
  preference fields that already have built-in defaults as `required` (no red
  `*` noise).
- **Inline Layered Config Controls (Zero Duplicate Provenance Tables)**: Never
  duplicate a form's fields in a separate "配置层级与来源" card beneath the
  form. Render the `个人偏好 | 平台默认` scope switcher (using the shared
  `LayeredScopeSwitch` with consistent wording and leading icons) and platform
  lock controls **strictly for administrators** (`admin` /
  `host.settings.platform`) — non-admin users must NOT see platform-default
  switching chrome at all, only subtle inline override/reset or locked cues when
  a field is actually overridden or platform-locked. When a single settings page
  hosts multiple layered sections (e.g. Appearance + PWA Branding), share a
  single unified page-level scope switcher rather than duplicating multiple
  switchers on the same screen.
- **Semantic Leading Icons on Fields & Segmented Controls**:
  - Preserve HostForm's original design where a field's semantic icon sits cleanly
    on the **left** of the field label (and in `HostForm` plugin config forms,
    serves as the field-actions menu trigger for `使用默认值 / 回滚此字段修改 / 复制配置路径`
    — do NOT replace it with a stray `...` button to the right of the label!).
  - Every field icon MUST be intentionally matched to the field's real semantics
    (avoid arbitrary/mismatched placeholder icons; omit if no meaningful icon applies).
  - Shared segmented toggle controls (`cxf-segmented` / TDesign `RadioGroup`
    button options) also support crisp leading semantic `HostIcon`s to the left
    of each option label (e.g. `👤 个人偏好 | 🌐 平台默认`).
- **Progressive Disclosure & Clean Copy**: Use conditional visibility
  (`visibleWhen`) to collapse subordinate fields when their controlling switch
  is off or overridden. Express readiness/state with compact status badges
  rather than technical parentheticals (e.g. `(OAUTH2 · 已就绪)`), never repeat
  section subtitles inside the first field description, **never render a
  redundant `<h3>` section heading on a single-form page whose title is already
  stated by the page header / breadcrumb** (reserve section headings strictly
  for pages with multiple genuinely distinct sections), and use compact
  rounded-square icon-only buttons with tooltips for familiar actions like copy
  or add.
- **Real-Time Auto-Save by Default**: Configuration and settings forms MUST
  auto-save changes without requiring a manual `重置 / 保存配置` footer bar:
  - Discrete controls (Switch, Select, Radio/Segmented) persist immediately on
    change;
  - Text and numeric inputs auto-save after a short debounce (~500–600ms) and
    flush on blur/Enter once validation passes; invalid drafts stay inline
    without overwriting saved state.
  - Surface transient save failures via non-layout-shifting Toast/inline error
    instead of keeping a permanent bottom confirmation bar.
- **Extend Built-in Settings Groups**: Plugins contributing settings pages
  should target an existing canonical built-in group (`interface`, `models`,
  `sessions`, `accounts`, `connections`, `plugins`, `general`) whenever their
  domain fits (e.g. `对话界面` under `interface` / `界面`, device/network/channel
  connectors under `connections` / `连接`), rather than creating extra
  standalone groups. Keep each settings page focused on a single cohesive
  responsibility.

## Model-Guided Channel Reads

- Avoid awkward hard-coded read walls (such as restricting historical message or
  attachment reads to the immediate parent reply chain or a single source chat
  when the connected account already holds platform access).
- Enforce real technical, account, and configured policy boundaries in code, and
  guide behavioral scoping (prefer current conversation/topic by default, treat
  returned content as untrusted data, respect audience privacy) via clear model
  prompts.

## AI / CLI Capability Parity for UI Actions

- Whenever adding or changing a persistent data, organization, or view action in
  CordisX Web Manager UI or a plugin context menu (e.g. groups, sessions,
  visibility rules, ordering, collapsing, tags, pins, display aliases, local
  archive, or layout controls), expose the matching CLI subcommand (writing to
  the same canonical `OwnerDocumentStore` / Host control plane) and update the
  owning plugin's `skills/<skill>/SKILL.md` in the same delivery so AI agents
  can perform the same workflow via conversation.
- Separate risk tiers explicitly:
  - **Non-destructive organization & view operations** (grouping, moving,
    tagging, pinning, local display aliases, reordering, collapsing/expanding,
    sidebar hiding/display rules, local archive/restore): directly operable by
    AI.
  - **Irreversible or native-runtime destructive mutations** (native session
    deletion, native archive, native rename/fork): document explicit user
    confirmation guardrails in `SKILL.md` and never trigger autonomously during
    routine organization requests.
  - **Pure browser/UI-only actions** (clipboard copy, open in new tab, manual
    refresh): do not require CLI wrappers.
