# Usual UI: design system

## Implemented today

The wizard’s React components and CSS live under wizard/src. GuidedOnboarding, ThemeInspector, AuditBoard and PreviewExport are feature owners; src/server.ts owns the local wizard API. The public site has its own child KB and design manifest; it does not define every target project’s visual policy.

## Wizard interface rules

These cover the wizard's own interface. Styles inside `.design-sample` follow the
reviewed project's values and must not inherit new wizard rules.

- **Pressed:** every button has an `:active` look that is stronger than its hover
  (`--pressed` for quiet buttons, a darker filter for filled ones). Sample buttons
  dim instead, because that shows on any project color. Disabled buttons do not react.

Source anchors: `package.json`, `src/cli.ts`, `src/project.ts`, `src/config.ts`, `src/records.ts`, `src/playwright.ts`.
