# Usual Labs site: design system

## Implemented today

Site visual rules are owned by usual.design.json, CSS under src and shared components. Use existing Button, SectionHeading, CodeBlock and Layout. The site is a dogfood target for source analysis; audit files do not establish browser acceptance.

Buttons and primary links have an `active:` style beside their `hover:` style. Use
utilities already allowed by usual.design.json; `test/site-dogfood.test.ts` requires
an audit with no findings against the unchanged policy. Links and buttons grow to 44px tall on touch screens with
`pointer-coarse:` padding. Text uses `text-xs`, `text-sm`, base, `text-xl` and
`text-2xl`, plus the fluid `text-title` and `text-display` headlines; do not add
`text-lg` between base and `text-xl`.

Source anchors: `src/App.tsx`, `src/pages/Design.tsx`, `src/pages/Docs.tsx`, `src/components/Layout.tsx`, `blog/content.ts`, `blog/plugin.ts`, `blog/render.ts`, `vite.config.ts`.
