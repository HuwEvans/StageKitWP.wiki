<img src="https://mptg.info/wp-content/uploads/2026/08/stagekitwp-icon-150-150.svg" alt="Left aligned Logo" align="left" width="150" height="150" hspace="10">
<br>

#### [stagekitwp_sponsors]

<br clear="left" />
<br>
Purpose: Display sponsors grouped by level (grid) or as an auto-scrolling logo carousel (slider). The former [stagekitwp_sponsor_slider] shortcode is now layout="slider" on this shortcode; the old tag still works as an alias. Grid mode now supports Diamond as the top tier, optional tier-label overrides, optional header hiding, and optional logo sizing.

Parameters:

    layout (grid|slider, default: grid)
    Grid options: show_headers, show_name, show_company, show_logo, show_website (all boolean, default: true)
    logo_size (text, optional) — set a percentage such as 60%, a pixel value such as 180px, or a plain number such as 180 (treated as pixels)
    diamond_label, platinum_label, gold_label, silver_label, bronze_label (text, optional) — override the level headers shown above each sponsor group
    Slider options: slides_visible (int, default: 4) • autoplay (true|false, default: true) • speed (ms, default: 3000)

Examples: [stagekitwp_sponsors] • [stagekitwp_sponsors show_headers="false"] • [stagekitwp_sponsors logo_size="180px"] • [stagekitwp_sponsors layout="slider"] • [stagekitwp_sponsors layout="slider" slides_visible="5" autoplay="false"]