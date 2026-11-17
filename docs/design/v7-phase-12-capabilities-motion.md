# APTUS V7 Phase 12 Capabilities Motion

Date: 2026-11-17

## Interaction

- Capability connection paths draw when the section enters the viewport.
- The selected capability node uses a restrained pulse to show the active relationship.
- Selecting a capability button transitions the detail panel from a short offset.
- The button group remains the accessible control surface. The SVG is decorative.
- Reduced motion bypasses the pulse and detail transition while preserving the final selected state.

## Validation

- npm run lint passed.
- npm run build passed.
- No new dependency was added.
- The animation remains scoped to the Capabilities section and does not pin or block scrolling.
