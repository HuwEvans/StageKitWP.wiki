<img src="https://mptg.info/wp-content/uploads/2026/08/stagekitwp-icon-150-150.svg" alt="Left aligned Logo" align="left" width="150" height="150" hspace="10">
<br>

#### [stagekitwp_awards]

<br clear="left" />
<br>
Purpose: Display awards and nominations grouped by season and category. Fully integrated with Display Options and dark/light mode toggle.

Layouts:

    table (default) — Responsive scrollable table per category: Status badge, Award, optional Recipient, Show. Winners get a subtle gold row highlight.
    cards — Award cards in an auto-fill grid with trophy/mask icon, award name, optional recipient, show, and status badge.
    list — Compact single-line rows: badge, award name, optional recipient, show. Show column hidden on mobile.
    showcase — Winners as prominent gold-bordered hero cards; nominations as a compact list beneath.

Parameters:

    layout (table|cards|list|showcase, default: table)
    season_id (int) — Filter to a specific season.
    category (string) — Filter to Musical, Drama, or Comedy.
    show_season (true|false, default: true) — Show season heading.
    show_category (true|false, default: true) — Show category sub-heading.
    show_recipient (true|false, default: true) — Show recipient names in every layout. When false, the table removes the Recipient column entirely.
    winners_only (true|false, default: false) — Hide nominations.

Examples: [stagekitwp_awards] • [stagekitwp_awards layout="showcase" winners_only="true"] • [stagekitwp_awards layout="cards" category="Musical" show_recipient="false"]

Notes: Awards created in Season Builder or Awards CPT. Colours in Display Options → Awards. Dark/light mode automatic when StageKitWP Theme is active.