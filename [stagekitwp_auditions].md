<img src="https://mptg.info/wp-content/uploads/2026/08/stagekitwp-icon-150-150.svg" alt="Left aligned Logo" align="left" width="150" height="150" hspace="10">
<br>

#### [stagekitwp_auditions]

<br clear="left" />
<br>

Purpose: Display upcoming auditions sorted by date (earliest first). Fully light/dark-mode aware — colours come from the Auditions tab in Display Options (light + dark) and swap automatically with the StageKitWP Theme dark toggle.

Parameters:

* days_past (integer, default: 7) — Number of days back to still include an audition.<br>
* layout (list|cards|compact, default: list) 
  - list: stacked cards with full details; 
  - cards: responsive grid with a date badge; 
  - compact: a tight two-column date/production table for many auditions.
* show_details (true|false, default: true) — Include the audition details body (ignored by the compact layout).
* heading (text, default: empty) — Optional H2 heading rendered above the list.
* title (text, default: empty) — Optional compact-layout heading rendered with the same heading style used by events.

Examples: [stagekitwp_auditions] • [stagekitwp_auditions layout="cards"] • [stagekitwp_auditions layout="compact" days_past="14" title="Auditions"] • [stagekitwp_auditions layout="cards" heading="Now Casting" show_details="false"]