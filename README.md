# Launches: add items from one Item Selector

HTML prototype for Liferay Launches. **Add** opens a single Item Selector that covers every item type, so people can fill a launch without reopening a menu for each type.

## Open it

No build and no server. Clone or download the repository and open `index.html`.

- `prototypes/launch-add-items.html`: empty launch
- `prototypes/launch-add-items.html#open`: Item Selector already open
- `prototypes/launch-add-items.html#filled`: launch that already has items

## What it shows

- **One selector, all types.** The side navigation switches between Content, Files, Objects, Pages, Navigation Menus and Fragments. The selection is kept across types, searches and filters, and can be reviewed under Selected.
- **Location filter.** Content and Files filter by space; Pages, Navigation Menus and Fragments by site; Objects by scope. All groups spaces and sites separately, because they are sibling groups in DXP.
- **Search and selection.** In the selector the toolbar stays available while items are selected. In the launch table a selection switches the toolbar to its active state.
- **Launch table.** Type, author, source, modified date and status, with row and bulk removal.

All data is sample data. Filter, Order and the view switch on the launch page, and the Publish, Preview, Schedule, Edit, Duplicate and Delete actions, are not wired.

## Built with

[Lexicon Vanilla](https://github.com/liferay-design/lexicon-vanilla) 1.4.1. `tokens*.css`, `components.css` and `icons.js` are copied from the kit; the only change is one added rule in `components.css`, `.btn--borderless.is-active`. Styles specific to this prototype are in the page itself.
