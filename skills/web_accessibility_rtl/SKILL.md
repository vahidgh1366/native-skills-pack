# Web Accessibility for RTL

- Semantic HTML first; ARIA supplements, never replaces, native elements.
- Declare lang and dir correctly; test tab/focus order in RTL, focus visibility, and dialog/menu keyboard behavior.
- Contrast 4.5:1 for body text, checked at the worst case: text on image, text on glass/translucent surfaces in both themes.
- Respect prefers-reduced-motion with a real fallback for animated/glass interfaces; no vestibular traps.
- Targets at least 24x24px, forms with labels and described errors, status changes announced with role=status where appropriate.
- Automated checks catch roughly a third; the matrix also includes keyboard-only, 200% zoom with the Persian font, and screen-reader pass on key flows.
- Report findings by severity: blocker, major, minor.
