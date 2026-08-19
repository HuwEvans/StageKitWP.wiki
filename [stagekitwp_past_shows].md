<img src="https://mptg.info/wp-content/uploads/2026/08/stagekitwp-icon-150-150.svg" alt="Left aligned Logo" align="left" width="150" height="150" hspace="10">
<br>

#### [stagekitwp_past_shows]

<br clear="left" />
<br>
Purpose: Displays past seasons and their shows. Automatically excludes current and upcoming seasons. Two layouts available.

Layouts:

    list (default) — Flat CSS-grid column list: Season | Slot | Show Name | Author | Programme | Awards. Season name on first row only per group; alternating row tint between seasons. Mobile (≤640px): rows stack vertically so Season, Slot, Title, Author, Programme, and Awards all remain visible.
    cards — One card per season. Season name in a coloured card header; each show as a row inside the card with Slot | Title + Author | PDF icon + badges. Cards in a responsive auto-fill grid (min 280px).

Sort order: Seasons newest-first; shows within each season Spring → Winter → Fall (descending).

Programme PDF link: Displays an inline red PDF icon (SVG) + “Programme” text link when a programme file is uploaded to the show. Clicking opens the PDF in a new tab.

Award badges: ⭐ Winner and 🎭 Nom. badges appear when the show has Award CPT records. Only the badges that apply are shown.

Parameters:

    layout (list|cards, default: list)
    limit (int, default: -1) — Max past seasons. Use 3 to show only the three most recent.
    show_author (true|false, default: true)
    show_program (true|false, default: true) — Show PDF icon + link.
    show_awards (true|false, default: true) — Show winner/nomination badges.

Examples:

    [stagekitwp_past_shows] — All past seasons, list layout.
    [stagekitwp_past_shows layout="cards"] — Season cards layout.
    [stagekitwp_past_shows layout="cards" limit="3"] — Three most recent seasons as cards.
    [stagekitwp_past_shows show_awards="false" show_program="false"] — Titles and authors only.

Colours: Shares the Show Display Options tab (stagekitwp_show_* keys). Dark/light mode fully supported when TM Theme is active.