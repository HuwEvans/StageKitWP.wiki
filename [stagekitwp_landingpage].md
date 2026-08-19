<img src="https://mptg.info/wp-content/uploads/2026/08/stagekitwp-icon-150-150.svg" alt="Left aligned Logo" align="left" width="150" height="150" hspace="10">
<br>

#### [stagekitwp_landingpage]

<br clear="left" />
<br>
Purpose: Renders a rich per-show landing page directly at each Show’s URL (e.g. /show/the-cottage/). Four layouts cover every use-case from a clean poster card to a full cinematic hero. Every aspect — typography, colours, alignment, font, and field list — is configurable via shortcode attributes, per-show meta, or Display Options globals.

Front-end Display routing: When the Show Front-end Display meta box is set to Landing Page for a show, visiting that show’s CPT permalink automatically renders [stagekitwp_landingpage] with the correct show ID. No shortcode on the page is required.
Layouts

    card (default) — Two-column card: poster image on the left, all fields on the right. On mobile the image stacks above the info. A second Get Tickets button appears directly below the poster when a ticket URL is set.
    hero — Full-width cinematic banner: poster fills the header with a dark gradient; show title overlays the bottom. Info and buttons sit below. No per-image ticket button (CTA is in the banner itself).
    programme — Classic theatre programme: compact poster on the top-left; crew credits in a two-column grid beside it; synopsis, dates, venue, cast, and tickets below. A second Get Tickets button appears below the poster.
    minimal — Single-column, no card chrome. Title, poster image (with ticket button below), then fields. Best for embedding inside an existing page.

Field list (field_list=)

Comma-separated list of fields to display. Default: show_name,show_image,author,director,producer,stage_manager,synopsis,show_dates,ticket_url,program_pdf,cast,venue

    show_name — Show title as H1 heading.
    show_image — Poster / main image. Also controls the hero banner background and the second ticket button below the image.
    program_pdf — Programme PDF icon + link (shown when a program file is saved on the show).
    author, sub_authors, director, associate_director, producer, stage_manager — Crew credits (label + value rows).
    synopsis — Show synopsis (italic body copy).
    show_dates — Performance dates.
    venue — Venue name, address, phone, website.
    ticket_url — Get Tickets button (or label + link if urlbutton=false). Also controls the second ticket button under the image.
    cast — Plain cast list (Character — Actor). Columns set via castcols=.
    castwithbio — Cast list with headshots and bios. Mutually exclusive with cast.

Ticket button options

    urlbutton (true|false, default: Display Options or false) — true renders a styled Get Tickets button; false renders a plain label+link. Controls both the in-field button and the second button under the image.
    program_button (true|false, default: false) — Shows a dedicated Programme button (if the show has a program PDF). Rendered in card and hero layouts.
    buttonformat (string, default: default) — CSS modifier class for button style. Values: default, outline, ghost, pill.

Typography & layout attributes

    font= (slug) — Body font. Use a slug from the 27-font list (e.g. playfair, montserrat, georgia). Leave blank to inherit the theme font.
    heading_font= (slug) — Separate font for show title and section headings. Defaults to same as font= when blank.
    heading_size= (xs|sm|md|lg|xl|xxl, default: md) — Scales all heading text by a multiplier (0.75× – 1.7×).
    text_size= (xs|sm|md|lg|xl|xxl, default: md) — Scales all body text.
    align= (left|center|right|justify, default: left) — Text alignment for all content inside the landing page.
    castcols= (integer, default: 2) — Number of columns in the cast list.
    hard_breaks= (true|false, default: false) — Convert newlines to <br> in synopsis.

Available font slugs (27 fonts)

System: inherit (theme default), georgia, times, palatino, arial, verdana, trebuchet, courier, comic-sans, impact

Google Serif: playfair, eb-garamond, cormorant, libre-baskerville, lora, merriweather

Google Sans: montserrat, raleway, josefin-sans, libre-franklin, nunito, poppins

Google Display: oswald, cinzel, alfa-slab-one, dm-serif, spectral

Google fonts are loaded automatically from Google Fonts with display=swap only when the slug is used on that page.
Season banner

show_season_banner= (true|false, default: false) — Appends the season’s Social Banner image as a full-width strip at the bottom of the card and hero layouts. Requires the show to be assigned to a season with a Social Banner uploaded in Season Builder.
Per-show overrides (Show meta box)

Every typography and layout option can be overridden per-show from the Front-end Display meta box on each Show post. The resolution order is: shortcode attribute → per-show meta → Display Options global → hard-coded default.

Per-show heading labels (e.g. “Written by”, “Directed by”) can also be overridden per-show, letting you use “Choreography” instead of “Producer” for a specific production.
Dark / Light mode

When the StageKitWP Theme is active, the landing page participates in the site-wide dark/light toggle. Colours are set in Display Options → Landing Page. The JS patcher applies !important CSS custom properties to beat inline style= attributes already on the wrapper.
Examples

    [stagekitwp_landingpage show_id="253"] — Card layout with all defaults for show ID 253.
    [stagekitwp_landingpage show_id="253" layout="hero"] — Cinematic hero banner.
    [stagekitwp_landingpage show_id="253" layout="programme" font="playfair" heading_size="lg"] — Programme style with Playfair Display, large headings.
    [stagekitwp_landingpage show_id="253" urlbutton="true" buttonformat="pill" align="center"] — Centred text, pill-style ticket button.
    [stagekitwp_landingpage show_id="253" layout="hero" urlbutton="true" program_button="true" buttonformat="outline"] — Hero with both ticket and programme buttons.
    [stagekitwp_landingpage show_id="253" field_list="show_name,show_image,synopsis,ticket_url"] — Minimal fields only.

Note: Also available as a Gutenberg block (StageKitWP Landing Page) with a full visual editor UI including live field-list management and shortcode preview. Not available as a Beaver Builder module.