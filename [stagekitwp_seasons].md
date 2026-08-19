<img src="https://mptg.info/wp-content/uploads/2026/08/stagekitwp-icon-150-150.svg" alt="Left aligned Logo" align="left" width="150" height="150" hspace="10">
<br>

#### [stagekitwp_seasons]

<br clear="left" />
<br>
Purpose: Season cards or single-field output. Cards layout shows status badge, name, dates, images, description, and a Get Tickets button — all individually togglable.

Parameters:

    layout (cards|field, default: cards)
    which (all|current|upcoming|next|past, default: all)
    season_id (integer) — Specific season.
    order (ASC|DESC, default: DESC) • orderby (start_date|end_date|title) • limit (int)
    Card toggles (all default true): show_image, show_name, show_status, show_dates, show_tickets
    Card toggles (default false): show_description, show_image_back, show_social_banner, show_sm_square, show_sm_portrait
    Field layout: field (name|start_date|end_date|dates_range|status|description|tickets_url|tickets_link|image_front|image_back|social_banner|sm_square|sm_portrait)

Examples: [stagekitwp_seasons which="current"] • [stagekitwp_seasons which="upcoming" limit="1"] • [stagekitwp_seasons season_id="77" layout="field" field="image_front"]