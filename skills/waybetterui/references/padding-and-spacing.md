# Padding and Spacing Discipline

Treat padding and spacing as structural hierarchy and visual breathing room, never as arbitrary decoration or a workaround for broken layout structure.

## Core Principles

- Establish a clear, consistent visual hierarchy through intentional separation between page sections, outer containers, inner groups, and interactive controls.
- Keep padding proportional to component density, typography scale, and viewport width.
- Preserve consistent horizontal alignment along shared grid edges across consecutive sections and sibling components.
- Never compensate for missing layout structure by stacking ad-hoc margins or redundant wrapper padding.

## When Creating New Layouts and Components

- Define a coherent spacing rhythm across sections, cards, forms, modals, and navigation containers before authoring component styles.
- Ensure every container provides balanced internal breathing room on all four sides, accounting optically for text line-height and border thickness.
- Give interactive controls (buttons, inputs, links, toggles, and consent actions) comfortable internal padding so labels never feel cramped and touch targets remain accessible.
- Leave sufficient clearance around interactive elements so focus outlines, active states, and validation messages render cleanly without clipping or overlap.
- Scale section and container padding gracefully across responsive breakpoints so mobile viewports avoid horizontal overflow, edge collisions, and excessive vertical gaps.

## When Modifying Existing UI

- Inspect the existing spacing system, layout tokens, and surrounding container rhythm before editing or inserting any element.
- Match the spacing conventions already established in neighboring components rather than introducing isolated, mismatched values.
- When adding, removing, wrapping, or reordering elements inside an existing container, rebalance the surrounding padding and gaps so alignment and optical symmetry remain intact.
- Audit nested containers when refactoring to eliminate unintended double padding or collapsed spacing.
- Verify that edited components preserve consistent alignment, readable line lengths, and clean visual separation across desktop and narrow viewports.

## Verification

- Confirm sibling components and repeated cards share identical internal padding and rhythm.
- Confirm text, icons, and form controls never touch container borders or collide with adjacent elements.
- Confirm responsive layouts preserve balanced whitespace without horizontal scrollbars or clipped focus states.
