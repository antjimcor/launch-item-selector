# Launches: two ways to add items

HTML prototypes for Liferay Launches that compare two ways to add items to a launch.

- **A: Item Selector.** Add opens one Item Selector with every type and a side navigation to switch between them.
- **B: Dropdown First.** Add opens a menu of types. Each one opens an Item Selector for that type only, with no side navigation.

## Preview

**[Open the prototype](https://antjimcor.github.io/launch-item-selector/)**

| A: Item Selector | B: Dropdown First |
| --- | --- |
| [![Item Selector with a side navigation of types and two items selected](preview/option-a.jpg)](https://antjimcor.github.io/launch-item-selector/prototypes/launch-add-options.html#a) | [![Launch page with the Add menu open, showing the types in three groups](preview/option-b.jpg)](https://antjimcor.github.io/launch-item-selector/prototypes/launch-add-options.html#b) |
| [Empty launch](https://antjimcor.github.io/launch-item-selector/prototypes/launch-add-options.html#a) · [With items](https://antjimcor.github.io/launch-item-selector/prototypes/launch-add-options.html#a-filled) | [Empty launch](https://antjimcor.github.io/launch-item-selector/prototypes/launch-add-options.html#b) · [With items](https://antjimcor.github.io/launch-item-selector/prototypes/launch-add-options.html#b-filled) |

## Run it locally

No build and no server. Clone or download the repository and open `index.html`.

- `prototypes/launch-add-options.html`: both options, with a bar on top to switch. Add `#a` or `#b` to open one of them, or `#a-filled` or `#b-filled` to start with items in the launch.
- `prototypes/launch-add-items.html`: option A on its own. Add `#open` to start with the Item Selector open, or `#filled` to start with items in the launch.

## What it shows

- **One selector, all types (A).** The side navigation switches between Content, Files, Objects, Pages, Navigation Menus and Fragments. The selection is kept across types, searches and filters, and can be reviewed under Selected.
- **One type at a time (B).** The title names the type, and the bar above the list holds only its location filter.
- **Location filter.** Content and Files filter by space; Pages, Navigation Menus and Fragments by site; Objects by scope. All (option A) groups spaces and sites separately, because they are sibling groups in DXP.
- **Search and selection.** In the selector the toolbar stays available while items are selected. In the launch table a selection switches the toolbar to its active state.
- **Launch table.** Type, author, source, modified date and status, with row and bulk removal.

All data is sample data. Filter, Order and the view switch on the launch page, and the Publish, Preview, Schedule, Edit, Duplicate and Delete actions, are not wired.

## Built with

[Lexicon Vanilla](https://github.com/liferay-design/lexicon-vanilla) 1.4.1. `tokens*.css`, `components.css` and `icons.js` are copied from the kit; the only change is one added rule in `components.css`, `.btn--borderless.is-active`. Styles specific to each prototype are in its page.

## Image credits

- **User avatar and Careers site:** [photo by Vishnu K R](https://unsplash.com/photos/35jrD_7GyzA), [Unsplash License](https://unsplash.com/license).
- **Main Site:** [photo by Tyler Zhang](https://unsplash.com/photos/a5g-xGSBEM4), Unsplash License.
- **Retail Store site:** [photo by David Knieradl](https://unsplash.com/photos/AOILM0Wy1dU), Unsplash License.
- **Authors:** fictional people, generated with Google AI.
