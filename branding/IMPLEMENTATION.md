# Atlas 2.0 — repository usage and acceptance

Status: implementation draft. Visual direction approved by the owner; merge/release approval pending.

- Canonical master assets: this repository, branding/. Use the matching slug in repositories/registry.json and the repository header, icon and social-preview source.
- Keep human-readable titles, descriptions, scope and status outside the image. Add descriptive alt text. Prefer relative links within this repository and immutable commit references to verified SVGs in other repositories.
- Preserve master paths, dot, original outlined wordmark and proportions. Do not modify category glyphs into unrelated logos.
- Use the official tagline and colors from design-tokens/design-tokens.json and .css. Use #80539F for small violet text on ivory. Respect clear space, type and grid guidelines from the original kit.
- Do not treat publication of SVGs as a grant of trademark or logo rights. The rights policy remains pending owner confirmation. Code and content licensing remains separate.
- Source ZIP remains authoritative for all exports, including original raster PNG/WebP, PDF and motion files. This GitHub subset intentionally uses SVG source files; no font binaries included.
- Native settings: organization avatar, repository social-preview uploads, descriptions and topics require separate supported settings actions. Adding a README banner does not configure these.
- Verify dark/light GitHub render and native settings before declaring branding complete. No scientific status is changed.
- Core branding is stacked on Mission 04; reconcile after that PR is merged. Do not merge scientific work as part of this branding-only change.
