# Design System Tokens for RTL

- Semantic tokens (surface, text, accent, danger) are the single source of truth; components consume roles, not raw hex values scattered per page.
- RTL uses logical properties (inline-start/end, margin-inline) so one component serves both directions.
- Type roles name the Persian font, weights and sizes per role; embedded font rendering is verified on phone and desktop, not assumed.
- Glass/material parameters (blur, radius, intensity) are tokens with per-surface values, so site, app and panel stay related without being forced identical.
- Every component documents states: default, hover, focus, disabled, loading, error, empty.
- Adoption beats completeness: tokenize what repeats, deprecate with migration notes, version changes.
- Owner-editable surfaces expose tokens in settings where the owner is expected to change them; label where each is edited.
