# Atlas 2.0 — repository usage and acceptance

Status: Atlas 2.0 README integration merged across all 30 repositories. Release decisions remain separate.

- Canonical master assets: this repository, branding/. Use the matching slug in repositories/registry.json and the repository header, icon and social-preview source.
- Keep human-readable titles, descriptions, scope and status outside the image. Add descriptive alt text. Prefer relative links within this repository and immutable commit references to verified SVGs in other repositories.
- Preserve master paths, dot, original outlined wordmark and proportions. Do not modify category glyphs into unrelated logos.
- Use the official tagline and colors from design-tokens/design-tokens.json and .css. Use #80539F for small violet text on ivory. Respect clear space, type and grid guidelines from the original kit.
- Do not treat publication of SVGs as a grant of trademark or logo rights. Branding is reserved to applicable rights holders under the [approved multi-license policy](https://github.com/AZWORXSCIENCE/science/blob/main/LICENSING.md); code/content/data licenses do not include it. This is not a trademark registration or claim of exclusive ownership.
- Source ZIP remains authoritative for all exports, including original raster PNG/WebP, PDF and motion files. This GitHub subset intentionally uses SVG source files; no font binaries included.
- Native settings: organization avatar, repository social-preview uploads, descriptions and topics require separate supported settings actions. Adding a README banner does not configure these.
- Verify dark/light GitHub render and native settings before declaring branding complete. No scientific status is changed.
- [Core branding PR #3](https://github.com/AZWORXSCIENCE/core/pull/3) was reconciled after Mission 04. Only README.md changed.
