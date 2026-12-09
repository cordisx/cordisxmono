# Shikitor-First Editor Rule

All rich text, code, and Markdown editor enhancements across CordisX Host
(`cordisx/ui` `MarkdownEditor`) and plugins MUST be built on **Shikitor**
(`@shikitor/core`).

## Mandatory Workflow

1. **Inspect Shikitor First**: Before designing any composer or editor feature
   (inline atomic pills/mentions, widgets, decorations, completions, folding,
   keymap/IME behavior), inspect the installed `@shikitor/core` types and
   built-in plugins (e.g. `@shikitor/core/plugins/inline-replacements`,
   `line-widgets`, `provide-completions`, `provide-popup`) to verify what
   Shikitor already provides.
2. **Extend `cordisx/ui` `MarkdownEditor`, Not Ad-Hoc Editors**: Expose missing
   shared editor capabilities cleanly on Host's public `MarkdownEditor`
   contract backed by Shikitor. Do **not** abandon Shikitor to introduce a
   parallel `contentEditable` editor, raw `<textarea>` fork, or third-party
   editor engine in plugins.
3. **Fix Upstream When Shikitor Has Bugs or Gaps**: If `@shikitor/core` itself
   exhibits a defect or lacks a required primitive, isolate a minimal
   reproduction, fix and upgrade Shikitor upstream, and consume the updated
   version—never silently work around or replace Shikitor.
