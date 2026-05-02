# Family Tree Builder

A single-file web app for building and visualising family trees. Add people,
record marriages and parent-child links, and the layout updates automatically.
No build step, no server, no dependencies — just open `index.html` in a
browser.

## Features

- **Add, edit, delete people** — name, gender, birth/death dates and
  places, free-form notes, optional photo. Editing opens a modal so the
  rich fields don't crowd the inline add form.
- **Multiple saved trees** — keep separate trees in one workspace
  (e.g. one per branch of the family). Switch between them from the
  picker at the top of the sidebar.
- **Record marriages** — including multiple marriages for one person;
  all married-in spouses are placed in a single row centred on their
  shared partner, so each marriage gets its own short line.
- **Record parent → child links** — up to two parents per child, with a
  cycle check so a descendant can't be assigned as their own ancestor.
- **Automatic layout**:
  - Generations are computed from parent links and aligned so siblings sit
    on the same row and parent lines never span more than one generation
    gap.
  - Bridge marriages (where each spouse has their own ancestral subtree)
    pull the bridge people to adjacent inner edges of their families.
  - Long-distance marriage lines route as arcs above (or below) the row,
    so they don't visually cut through unrelated boxes.
  - Each parent → child connection is drawn as its own smooth S-curve, so a
    couple-shared child and a single-parent child of the same person read
    as visually distinct lineages instead of merging into one structure.
  - Siblings are sorted by birth year when dates are recorded; oldest
    sits on the left.
- **Search the people list** by name, with `/` as a keyboard shortcut.
- **Pan the canvas** by click-and-drag (or single-finger drag on touch
  devices). Scroll bars and the zoom toolbar still work too.
- **Mobile-friendly** — sidebar collapses to a slide-in drawer on narrow
  screens, with touch-sized inputs and a single-column modal.
- **Keyboard shortcuts**: `/` to search, `+` `-` `0` to zoom, `Esc` to
  close the modal or sidebar drawer, `Ctrl/Cmd+S` to confirm save.
- **Persistence** — state auto-saves to `localStorage` and survives reloads.
- **Import / Export JSON** — share or back up your tree.
- **Save as PNG / SVG** — exports the whole canvas (not just the visible
  viewport) with a white background and inlined styles so it looks the same
  wherever you open it.
- **Zoom controls** in the canvas toolbar.
- **Sample family** button to populate a 3-generation example so you can
  see the layout before entering your own data.

## Usage

1. Open `index.html` in any modern browser (Chrome, Firefox, Safari, Edge).
2. Add people one at a time in the left panel.
3. Use **Marry two people** to link spouses.
4. Use **Set a parent** to link a child to one of their parents (call it
   twice if you want to record both parents — recording both produces a
   line from the midpoint between them; recording one produces a line from
   that parent only).
5. Click **Edit** on any person to fix a typo, gender, or year without
   losing their relationships.
6. Use **Save as PNG** or **Save as SVG** to export the rendered tree.

## Data model

The tree is stored as a single JSON object:

A single tree is shaped like:

```json
{
  "name": "My family",
  "people": {
    "p1": {
      "id": "p1",
      "name": "Jane Doe",
      "gender": "female",
      "birth": "1950",
      "death": "",
      "birthPlace": "Boston, MA",
      "deathPlace": "",
      "notes": "",
      "photo": "",
      "parents": ["p2", "p3"],
      "children": ["p4"],
      "spouses": ["p5"]
    }
  },
  "nextId": 6
}
```

Internally the workspace wraps any number of trees:

```json
{
  "currentTreeId": "tree-1",
  "trees": {
    "tree-1": { "name": "Maternal side", "people": {…}, "nextId": 6 },
    "tree-2": { "name": "Paternal side", "people": {…}, "nextId": 12 }
  }
}
```

`parents`, `children`, and `spouses` are arrays of person IDs. Relationships
are kept symmetric — adding a parent → child link updates both sides, and
deleting a person removes them from every other person's lists.

## Layout rules (in plain English)

- Anyone with no recorded parents who isn't married into another tree is a
  **root**. Roots are placed left to right, sorted alphabetically.
- A person who marries into the tree (no recorded parents of their own)
  sits next to their partner.
- A child is *anchored* to one parent for placement: the parent with their
  own ancestors recorded wins; if both have ancestors or both don't, the
  parent with the lower id wins. This makes sibling placement deterministic
  no matter what order parents happen to be listed in.
- Within a sibling group, children whose spouse comes from a tree to the
  left are placed on the left edge, and vice versa, to keep cross-family
  marriage lines short.

## Browser support

Requires a browser with SVG, ES2020, and `localStorage` — all modern
browsers from the last several years. The PNG export uses
`canvas.toBlob`, which is also supported everywhere.

## Project layout

```
.
├── index.html       # The entire app — HTML, CSS, and JS in one file.
├── README.md
└── CHANGELOG.md
```

## License

MIT.
