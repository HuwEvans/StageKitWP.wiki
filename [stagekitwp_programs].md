<img src="https://mptg.info/wp-content/uploads/2026/08/stagekitwp-icon-150-150.svg" alt="Left aligned Logo" align="left" width="150" height="150" hspace="10">
<br>

#### [stagekitwp_programs]

<br clear="left" />
<br>
Purpose: Display downloadable program PDFs grouped by season.

Layouts:

    gallery (default) — Program thumbnails grouped by season or filtered by a specific season.
    current_link — Single link to the current show’s program. If the current show has no program, it automatically falls back to the previous show that has one.

Parameters:

    layout (string, default: gallery) - gallery or current_link
    season (integer or slug) - Display programs for specific season
    columns (integer, default: 3) - Number of columns in gallery
    size (string, default: "medium") - Thumbnail size
    link_text (string, default: "View Program") - Link text for current_link layout
    open_new (true|false, default: true) - Open link in a new tab for current_link layout

Example: [stagekitwp_programs season="177" columns="2"]

Example: [stagekitwp_programs layout="current_link" link_text="View Current Program"]

Colours: Uses the Show Display Options tab.