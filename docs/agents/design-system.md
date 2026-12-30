# Usual UI: design system

## Implemented today

The wizard’s React components and CSS live under wizard/src. GuidedOnboarding, ThemeInspector, AuditBoard and PreviewExport are feature owners; src/server.ts owns the local wizard API. The public site has its own child KB and design manifest; it does not define every target project’s visual policy.

## Wizard interface rules

These cover the wizard's own interface. Styles inside `.design-sample` follow the
reviewed project's values and must not inherit new wizard rules.

- **Pressed:** every button has an `:active` look that is stronger than its hover
  (`--pressed` for quiet buttons, a darker filter for filled ones). Sample buttons
  dim instead, because that shows on any project color. Disabled buttons do not react.
- **Corners:** where a control sits in the corner of a rounded container, the outer
  radius is about the inner radius plus padding and border (repair bar 24 around 8,
  color field 10 around 4, segmented controls 8 around 4).
- **Touch:** `wizard/src/touch-targets.css` loads last and gives controls 44px targets
  under `pointer: coarse` without changing text size. New small controls belong there.
- **Type:** five sizes, `--text-xs` to `--text-xl` (12, 14, 16, 20, 28). Weight 600 is for
  titles, option names and counts; buttons, labels, disclosures and badges use 500.
  `showcase.css` restores the samples' own label and heading weights.

Source anchors: `package.json`, `src/cli.ts`, `src/project.ts`, `src/config.ts`, `src/records.ts`, `src/playwright.ts`.
