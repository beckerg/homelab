# Independent rows of pinned tabs in Sidebery

Firefox keeps all pinned tabs in one row at the left of the tab bar, so pinning or unpinning a tab moves every pinned tab after it. Sidebery (https://github.com/mbnuqw/sidebery), an extension that shows the tabs in a sidebar, puts the pinned tabs in a box at the top that wraps into as many rows as the sidebar's width needs; but it's still one list, so a tab added to the first row pushes the rest along and reshuffles every row below.

With a pinned placeholder tab as a row break and a short CSS rule, each row stands on its own: adding or removing a tab moves only the tabs in its row. Tested with Sidebery 5.7.0 and Firefox 162, with the pinned tabs at the top of the sidebar ("top" position, global pinned tabs), including after closing and reopening the sidebar and after restarting Firefox. The "panel" position (pinned tabs per panel) uses the same wrapping box, so it should work there too, but that is untested.

## How it works

Sidebery lays the pinned-tabs box (`.PinnedTabsBar`) out as a wrapping flexbox, and every tab in it is a `.Tab` element with the tab's tooltip as its `title` attribute, which starts with the page title. By default Sidebery fills in a tab's tooltip only when the mouse first passes over the tab, so after the sidebar reopens every tooltip is empty until hovered; the hidden setting `forceUpdTooltip` makes it fill them in right away, which the rule needs. In a wrapping flexbox, an item with `flex-basis: 100%` takes a line of its own, so the items after it start a new one. The CSS below gives that to any pinned tab whose page title starts with "row break", and shrinks it to a thin line.

## Setup

1. Make a row-break tab: open a new tab and go to this address, exactly as written:

        data:text/html,<title>row break</title>

   It's a page made entirely of its address: a title, "row break", and nothing else, so it needs no network and reloads instantly after a restart. Pin it.

2. Add the CSS: in Sidebery's settings, open "Styles editor", select "Sidebar" at the top, and paste this into the large box on the right ("Write custom CSS here..."):

        .PinnedTabsBar .tab-wrapper:has(> .Tab[title^="row break"]) {
          flex-basis: 100%;
          height: 4px;
          overflow: hidden;
          opacity: 0.4;
        }

   Sidebery applies and saves it about a second after you stop typing; there's no save button.

3. Turn on `forceUpdTooltip`. It has no checkbox in Sidebery's settings, so set it through export and import:
   - In Sidebery's settings, scroll to the end, to "Help", and click "Export addon data". Tick only "Settings", and save the file.
   - Open the file in an editor and change `"forceUpdTooltip": false` to `"forceUpdTooltip": true` (if the key isn't there, add `"forceUpdTooltip": true,` at the start of the `"settings"` object).
   - Back in "Help", click "Import addon data", pick the edited file, and import only "Settings".

   Without it the rows still form while you set them up (setting up means hovering), but fall back into one long row the next time the sidebar opens.

   Careful with "All" in the import dialog: if the file also holds styles, Sidebery puts the imported CSS first and wraps the CSS already there in an `/* OLD STYLES ... */` comment, so the rule ends up twice. Remove the comment block if that happens.

4. Drag the row-break tab to where a row should end. For more rows, pin more row-break tabs (open the same address again).

Each row break shows as a thin, faint line across the box. It stays 4 pixels tall so it can still be grabbed and dragged to move a row boundary; `height` and `opacity` set how visible it is (opacity 0 hides it).

## Hiding Firefox's own tab bar

With Sidebery as the tab list, Firefox's own tabs only repeat it. Set Firefox to horizontal tabs (Settings → General → Browser Layout), not vertical: vertical tabs are Firefox's own sidebar, which then sits next to Sidebery's. Then hide the horizontal tab bar, and the small "Sidebery" title above the sidebar, with a `userChrome.css`:

1. In `about:config`, set `toolkit.legacyUserProfileCustomizations.stylesheets` to `true`. (Type the name into about:config's search box; a name it doesn't know, like `about:support`, is offered as a new setting instead.)
2. Find the profile folder: open `about:support` in the address bar, and use "Open Directory" next to "Profile Folder".
3. In that folder, in a folder named `chrome` (create it if it isn't there), create `userChrome.css` with:

        #TabsToolbar { visibility: collapse !important; }
        #sidebar-header { display: none !important; }

   It has to be inside `chrome`, named exactly `userChrome.css`: a copy in the profile folder itself, or one an editor saved as `userChrome.css.txt`, is ignored.
4. Quit Firefox completely and start it again; it reads the file only at startup.

If the window's minimize and close buttons go with the tab bar, turn on the title bar: right-click the toolbar, Customize Toolbar, and tick "Title Bar". To get the tab bar back, delete the file and restart.

## Limits

A row that gets more tabs than fit across the sidebar wraps onto a second line, which moves the rows below it down a line, but not their tabs: each row keeps its own order.

The CSS matches the start of the tooltip, so it keeps working whether or not Sidebery adds the URL to the tooltip ("URL in tooltip" setting). It depends on `forceUpdTooltip` staying on; as a hidden setting, a Sidebery update could drop or reset it, and then the rows fall back to one long row until each row-break tab is hovered once. A way that doesn't depend on the tooltip at all: open the row-break tabs in a container used for nothing else, say a turquoise one, and match `.Tab[data-container-color="turquoise"]` instead of the title; Sidebery sets that attribute on every tab from the start (untested). If a future Sidebery renames `.PinnedTabsBar`, `.tab-wrapper` or `.Tab`, or stops using a flexbox there, the rule needs updating; the names are in Sidebery's `src/sidebar/components/bar.pinned-tabs.vue` and `tab.vue`, and the tooltip handling in `src/services/tabs.fg.ts`.
