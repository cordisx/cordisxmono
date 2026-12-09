# Repository Guide

Read `.agents/rules/README.md` before changing this workspace.
Read `.agents/docs/organization-context.md` before organization-level or
cross-repository work.
Read `.agents/rules/cordisx-user-updates.md` before installing or updating
CordisX or its plugins for a user.
Read `.agents/rules/cordisx-user-validation.md` before launching CordisX
test instances or validating model services in the user's environment.
Read `.agents/rules/css.md` before changing CSS, SCSS, Sass, Less,
stylesheet-generating code, or a style-bearing DOM contract.
Read `.agents/rules/shikitor-editor.md` before changing `MarkdownEditor` or
building editor/composer input capabilities.
Read `.agents/rules/cordisx-ui-principles.md` before changing CordisX Web
Manager UI, plugin UI, or Channel agent-tool read policies.
When the user explicitly delegates ongoing coordination across multiple Codex
tasks to a responsible manager, read `.agents/docs/work-manager.md` completely
and activate that mode. Inspection or one-time summarization alone does not
activate it.

- Make product-code and product-documentation changes in the owning submodule.
- Keep organization context, cross-repository rules, and integration records in
  CordisXMono. Follow `.agents/rules/documentation.md` for documentation changes.
- Push submodule commits before updating pointers here.
- Keep submodules pinned to exact commits.
- New, transferred, or adopted organization repositories must complete
  [.agents/rules/repository-onboarding.md](.agents/rules/repository-onboarding.md)
  in the same delivery; a standalone checkout is not completed Mono admission.
- Do not duplicate content from mounted repositories.
