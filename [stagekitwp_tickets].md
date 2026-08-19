<img src="https://mptg.info/wp-content/uploads/2026/08/stagekitwp-icon-150-150.svg" alt="Left aligned Logo" align="left" width="150" height="150" hspace="10">
<br>

#### [stagekitwp_tickets]

<br clear="left" />
<br>
Purpose: Display ticket purchase links for the current season and its shows. Five fully responsive layouts. Every show with a ticket URL gets a Get Info link beside the ticket button, linking to that show’s CPT page (e.g. /show/the-cottage/). Dark/light mode fully supported via CSS custom properties.

Layouts:

    banner (default) — Full-width solid-colour stacked buttons, one per season/show. Label above, title below. Get Info appears as a small underline link below each button.
    cards — Card grid: 2:3 poster image, label, title, dates, genre pill. Footer holds Get Tickets and Get Info as sibling links. Card is a <div> (not <a>) to avoid invalid nested links. Auto-wraps responsively.
    table — Scrollable table: Production | Dates | Genre | Tickets. Season row highlighted. Get Info appears beside Get Tickets in the last cell.
    minimal — Borderless ruled list: label, title, dates, animated circle-arrow. Get Info appears as a small pill link below each row.
    spotlight — Full-width season hero banner (image + gradient + CTA), then a responsive equal-column grid of show tiles. Tile count drives column count automatically (3 shows = 3 equal thirds; PHP injects --stagekitwp-spotlight-count). Each tile: 4:3 image (object-fit:contain) on top, then label / title / dates / Get Tickets, Get Info below the tile. Responsive: ≤700px = 2 columns, ≤400px = 1 column.

Parameters:

    layout (banner|cards|table|minimal|spotlight, default: banner)
    show_limit (integer, default: 4) — Maximum shows to display (0 = no limit).
    show_image (true|false, default: true) — Show poster image. Cards and Spotlight only. Spotlight shows a placeholder emoji when false or no image is set.
    show_dates (true|false, default: true) — Show performance date string.
    show_genre (true|false, default: false) — Show genre badge (cards / spotlight) or genre column (table).
    label_season (string, default: "Season Tickets") — Override season-level type label.
    label_show (string, default: "Show Tickets") — Override show-level type label. In spotlight and minimal the time slot (Fall / Winter / Spring) is used automatically when set on the show.
    button_text (string, default: "Get Tickets") — CTA button text (cards, table, spotlight).

Get Info links: Every show gets a Get Info link to its CPT permalink. Hidden when the show has no published page. Always a separate element — never nested inside the ticket link (valid HTML).

Dark / Light mode: All colours are CSS custom properties (--stagekitwp-tk-bg, --stagekitwp-tk-text, --stagekitwp-tk-btn, --stagekitwp-tk-border) on the block wrapper. The JS switcher overrides these in dark mode and removes them on restore, so light-mode shortcode defaults apply cleanly. Configure colours under StageKitWP → Display Options → Tickets.

Examples:

    [stagekitwp_tickets] — Default banner style
    [stagekitwp_tickets layout="spotlight"] — Hero + equal-column tile grid
    [stagekitwp_tickets layout="spotlight" show_image="false"] — Spotlight with placeholder tiles
    [stagekitwp_tickets layout="cards" button_text="Book Now" show_genre="true"]
    [stagekitwp_tickets layout="table" show_dates="true" show_genre="true"]
    [stagekitwp_tickets layout="minimal" label_season="Full Season Pass"]

Notes: Only the season marked Current is shown. Only shows with a saved Tickets URL appear. Spotlight tile count drives grid columns automatically — no manual column setting needed.