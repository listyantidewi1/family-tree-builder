# Changelog

All notable changes to this project are documented here. Format loosely
follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

## [0.7.0] - 2026-05-02

### Added
- **Multiple saved trees** in one workspace, with picker, rename, new,
  and delete controls. v1 single-tree storage is auto-migrated on first
  load.
- **Rich person fields**: photo (auto-resized to 320px JPEG to keep
  storage manageable), notes, birth/death places. Edit opens a dedicated
  modal; photos appear in the people list and on the SVG nodes.
- **Search** the people list by name. Keyboard shortcut `/`.
- **Pan-by-drag** on the canvas (mouse and single-finger touch).
- **Mobile responsive** — sidebar slides in from the left on narrow
  screens via a hamburger toggle; modal becomes single-column with
  16px-padded touch-sized inputs.
- **Keyboard shortcuts**: `/` (focus search), `+`/`-`/`0` (zoom),
  `Esc` (close modal or drawer), `Ctrl/Cmd+S` (confirms save with toast).

### Changed
- **Sibling sort** uses birth year as a tiebreaker after the
  bridge-marriage hint, so oldest-on-the-left comes for free when dates
  are recorded.
- **Long marriage lines** are now drawn as arcs that escape into the
  row above (or below at the top of the tree), instead of cutting
  through any boxes that happen to sit between the spouses.
- **Storage quota** errors are caught and surfaced as a one-time alert,
  so a too-large photo doesn't silently lose subsequent edits.

## [0.6.0] - 2026-05-02

### Added
- **Save as PNG** and **Save as SVG** buttons. Exports the full canvas
  (not just the visible viewport) at 2× resolution for PNG, with a white
  background and inlined styles so the file is self-contained.

## [0.5.0] - 2026-05-02

### Changed
- A person with multiple marriages is now placed in a single row flanked
  by all their spouses (e.g. `Marminah – Sadjoeli – Bibit`), with one
  short marriage line on each side. Previously a second spouse was
  stranded elsewhere in the canvas, producing a long marriage line that
  visually cut through unrelated people's name boxes.

### Fixed
- Children of a married-in second spouse are now correctly hung under
  the family unit (previously they could float off as their own subtree).

## [0.4.0] - 2026-05-02

### Added
- **Edit person** — each row in the people list now has an Edit button
  that pre-fills the form and lets you fix the name, gender, birth year,
  or death year without deleting and re-adding the person (relationships
  are preserved).

### Changed
- Parent → child connections are drawn as smooth S-curves instead of
  stepped paths with a shared horizontal sibling bar. This prevents
  visual merging when one sibling has both parents recorded and another
  has only one — each line clearly traces back to its own origin.
- Parent lines are now drawn only from the literally recorded parents.
  Previously a heuristic would infer a couple-midpoint origin even when
  only one parent was recorded; that made it impossible to express
  "this is X's child, not Y's" by recording one parent.

## [0.3.0] - 2026-05-02

### Changed
- **Generation alignment** — when one branch has more recorded ancestors
  than the other, the shallower-rooted couple is now pushed down so all
  siblings share a row and parent lines never span more than one
  generation gap. Previously a person could end up two rows below their
  parents because their spouse was deeper in another branch.
- **Anchor rule** — children with two recorded parents are attributed to
  a single, deterministic parent for placement (lowest id, with a
  preference for parents who have their own ancestors). Siblings now
  agree on a single anchor regardless of how each child's parent list
  happens to be ordered.

## [0.2.0] - 2026-05-02

### Changed
- Sibling order now considers cross-family marriages: a child whose
  spouse is in a different ancestral tree is placed on the inner edge of
  their sibling group, so the marriage line bridging the two families is
  short and runs through empty space rather than across a row of cousins.

## [0.1.0] - 2026-05-02

### Added
- Initial release. Single-file web app (`index.html`) with:
  - Add / delete people with name, gender, birth, death.
  - Record marriages and parent → child links.
  - Automatic SVG layout with generations computed from parent links.
  - Coloured nodes (blue / pink / grey) by gender.
  - Spouse-chain placement (married-in spouses sit beside their partner).
  - Cycle protection on parent links.
  - Auto-save to `localStorage`.
  - Import / Export JSON.
  - Sample family seed for demoing the layout.
  - Zoom in / out / reset.
