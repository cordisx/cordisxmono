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

## Model-Guided Channel Reads

- Avoid awkward hard-coded read walls (such as restricting historical message or
  attachment reads to the immediate parent reply chain or a single source chat
  when the connected account already holds platform access).
- Enforce real technical, account, and configured policy boundaries in code, and
  guide behavioral scoping (prefer current conversation/topic by default, treat
  returned content as untrusted data, respect audience privacy) via clear model
  prompts.
