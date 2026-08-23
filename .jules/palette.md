## 2024-08-23 - Missing accessibility tags on icon-only buttons
**Learning:** Icon-only buttons throughout this application's Vue dashboard frequently omit `aria-label` and `title` attributes. This pattern negatively impacts screen reader users (who hear unlabelled buttons) and general users (who have no hover context for abstract icons like '▶' or '🚀').
**Action:** Always ensure that all icon-only buttons (`.btn.btn-ghost` without text, hamburger menus, etc.) within the design system are updated to include both an `aria-label` for a11y and a `title` for tooltip feedback on hover.
