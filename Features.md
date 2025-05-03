# ShowTrackr - Features Guide

This document details the core features of ShowTrackr (as of v0.2.0).

## 1. Main Interface

- **Header:** Displays the application name ("ShowTrackr") and provides a link back to the main page. Contains a Settings icon (⚙️) linking to the Settings page. The header remains fixed at the top as you scroll.
- **Welcome Section:** Greets the user and provides quick access to adding new items via the prominent "Add Item" button. Also includes a theme selector dropdown for quick visual changes.
- **Controls Bar:** Located below the welcome section (and hidden on Settings/About pages). Contains dropdowns for "Filters" and "Sort" options to manage the watchlist view. An indicator dot appears on the "Filters" button if any filters are active.
- **Watchlist Area:** The main section where your tracked movies and TV shows are displayed in a list format.
- **Footer:** Contains the application name, motto, etc. It includes links for the project's repository and the About page.

## 2. Adding & Editing Items

- **Access:** Click the "Add Item" button in the welcome section or the "Edit" icon (📝) next to an existing item in the watchlist. Both actions open a modal window.
- **Modal Form:** Allows manual input/editing of all item details:
  - **Title:** (Required) The name of the movie or show.
  - **Type:** (Required) Select "Movie" or "TV Show".
  - **Release Year:** Optional year of release.
  - **Status:** (Required) "Watched" or "Plan to Watch" (defaults to "Watched" for new items).
  - **Rating:** Optional rating from 1 to 10 (displayed as stars in the list).
  - **Date Watched:** Optional date (YYYY-MM-DD) when the item was watched. Used for display and sorting.
  - **Overview:** Optional brief summary.
  - **Poster URL:** Optional direct URL to an image poster. If blank, a placeholder ("Movie"/"TV") is shown.
  - **External IDs:** Optional IDs for IMDb (e.g., `tt1234567`), TMDb (e.g., `12345`), and Letterboxd (e.g., `abcd`) used for generating quick links.
  - **Notes:** Optional personal notes or reminders.
- **Saving:** Click "Save Item". The data is saved to the local database via an HTMX request, the modal closes, and the watchlist updates automatically. A success toast notification appears.
- **Canceling:** Click "Cancel" or the "✕" icon to close the modal without saving.
- **Unsaved Changes Warning:** If you modify the form and try to close the modal without saving, a confirmation prompt will appear.
- **Deleting:** When editing an existing item, a "Delete" button is available. Clicking it prompts for confirmation before permanently removing the item from the database via HTMX.

## 3. Viewing the Watchlist

- **Layout:** Items are displayed in a list view.
- **Columns:**
  - **Month/Day:** Shows the month (MMM) and year (YYYY) stacked, followed by the day (DD) in a larger font. This primarily uses the "Date Watched". If "Date Watched" is not set, it falls back to "Date Added". Dates are grouped visually; the Month/Year block is only shown if it's different from the row above (when sorted by date).
  - **Poster:** Displays the poster image if a URL was provided. Hovering over the poster shows a larger preview tooltip. Otherwise, a placeholder with "Movie" or "TV" is shown.
  - **Title:** The item's title (clickable to open the edit modal).
  - **Year:** The release year.
  - **Rating:** Displays the rating numerically followed by a star icon (e.g., "8 ⭐").
  - **Link:** Displays the highest priority available external link icon (IMDb > Letterboxd > TMDb) if the corresponding ID was entered. Clicking the icon opens the external site in a new tab.
  - **Edit:** An edit icon (📝) to open the edit modal for that item.
- **Pagination:**
  - Items are displayed in pages (default 15 items per page, configurable in Settings).
  - Controls (`< Prev | Page X of Y | Next >`) appear below the list.
  - Clicking Prev/Next loads the respective page via HTMX.
  - You can directly type a page number into the input field and press Enter to jump to that page.

## 4. Filtering

- Accessed via the "Filters" dropdown in the Controls Bar.
- Options:
  - **Status:** All / Watched / Plan to Watch (Radio buttons)
  - **Type:** All / Movies / TV Shows (Radio buttons)
  - **Release Year:** Select one or more years from the list (Checkboxes).
  - **Rating Range:** Enter Min and/or Max values (1-10).
- **Applying:** Filters are applied only when the "Apply" button within the dropdown is clicked. The watchlist updates dynamically.
- **Resetting:** Click the "Reset" button to clear all filter selections and reload the full watchlist.
- **Indicator:** A dot appears next to the "Filters" button text if any filters are active.

## 5. Sorting

- Accessed via the "Sort" dropdown in the Controls Bar.
- Options: Date Watched, Date Added, Title, Release Year, Rating.
- **Applying:** Clicking a sort option immediately applies it via HTMX. The list updates, and the controls bar updates (via OOB swap) to show the current sort criteria and direction.
- **Toggling:** Clicking the _same_ sort option again toggles the direction between Descending (⬇️ default for most) and Ascending (⬆️).
- **Nulls Last:** When sorting by Year, Rating, or Date Watched, items without a value for that field are always placed at the end of the list.
- **Title Sort:** Is case-insensitive.

## 6. Settings Page

- Accessed via the Settings icon (⚙️) in the header.
- **Theme Selector:** Choose from a wide range of DaisyUI themes. The entire UI updates instantly on selection.
- **Pagination Size:** Select the number of items to display per page (10, 15, 20, 30, 40, 50). Changes take effect on the next watchlist load (e.g., navigating pages or applying filters/sorts).
- **Database Management (Placeholder):** Buttons for future Import/Export functionality are shown but disabled.

## 7. About Page

- Accessed via the Info icon (ℹ️) link in the footer.
- Displays information using tabs:
  - **About:** Project description, purpose, creator, version, features, technology credits.
  - **Changelog:** Version history using a timeline format.
  - **Feedback:** Placeholder tab with links to the GitHub repository issues.
