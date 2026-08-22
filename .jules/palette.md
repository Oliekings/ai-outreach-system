## 2024-08-22 - [ARIA Labels for Icon Buttons]
**Learning:** Icon-only buttons (like ✕ close buttons) are completely inaccessible to screen readers without aria-labels. In this Vue dashboard, these close buttons are used in multiple modals. Adding an aria-label and title improves accessibility and usability.
**Action:** Always add aria-label and title to icon-only buttons like the close modal '✕' buttons in Vue components.
