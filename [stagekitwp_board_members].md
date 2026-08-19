<img src="https://mptg.info/wp-content/uploads/2026/08/stagekitwp-icon-150-150.svg" alt="Left aligned Logo" align="left" width="150" height="150" hspace="10">
<br>

#### [stagekitwp_board_members]

<br clear="left" />
<br>
Purpose: Display board members sorted by role priority (President, Vice-President, Treasurer, Secretary, then alphabetically by position). Fully integrated with Display Options colour pickers and the StageKitWP Theme dark/light mode toggle.

Parameters:

    layout (string, default: grid) — Display style. Options:
        grid — Circular headshot cards in responsive columns. Best for portrait photos.
        list — Horizontal rows: thumbnail on the left, name and position on the right. Best for longer lists.
        table — Compact two-column table (optional thumbnail, Name, Position). Best for formal or dense rosters.
        spotlight — Tall portrait cards (3:4 aspect ratio). Best for a featured leadership team with strong photography.
    columns (int 1–6, default: Display Options or 3) — Number of columns. Applies to grid and spotlight layouts. On mobile (<600px) always collapses to 1 column; on tablet 2 columns.
    photo_size (int 60–220, default: Display Options or 120) — Circular photo size in pixels for grid layout.
    show_photos (true|false, default: true) — Show member photos. If false, only name and position are shown.
    show_bio (true|false, default: false) — Show the member’s Bio field (entered in the Board Member CPT). Appears below the position in all layouts.

Examples:

    [stagekitwp_board_members] — Default grid, 3 columns, photos on.
    [stagekitwp_board_members layout="spotlight" columns="4"] — Tall portrait cards, 4 columns.
    [stagekitwp_board_members layout="list" show_bio="true"] — Horizontal list with bio text.
    [stagekitwp_board_members layout="table" show_photos="false"] — Compact table, no photos.

Notes: Colours (background, text, border) are set in StageKitWP → Display Options → Board Members. Grid image size is controlled by Grid Photo Size (px) in the same tab (or per-shortcode via photo_size). When the StageKitWP Theme is active, dark-mode variants of those colours are applied automatically when the visitor switches to dark mode. The Bio field is entered on each Board Member post in the admin.