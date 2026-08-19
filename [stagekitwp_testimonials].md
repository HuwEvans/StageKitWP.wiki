<img src="https://mptg.info/wp-content/uploads/2026/08/stagekitwp-icon-150-150.svg" alt="Left aligned Logo" align="left" width="150" height="150" hspace="10">
<br>

#### [stagekitwp_testimonials]

<br clear="left" />
<br>
Purpose: Display testimonials with optional show linkage, optional testimonial media from the related show, and multiple layouts.

Parameters:

    mode (slider|grid|full|per_show|per_show_slider, default from Display Options)
    layout (classic|quote|minimal|spotlight|overlay, default from Display Options)
    limit (int, default: -1)
    columns (1-4, grid mode only, default: 3)
    image_width (px), image_height (px), image_fit (cover|contain) — strict media sizing controls
    image_position (center|left|right|top) and image_focus (center_center|center_top|center_bottom|left_center|right_center)
    text_overlay (true|false) and image_opacity (0.1-1) — render testimonial content over the image
    show_id (int) — only testimonials linked to this show
    show_name_placement (meta|header|slug|image_indent) — controls where the linked show name appears
    tag_icon_source (none|site_icon|miltonman|custom), tag_icon_url, tag_icon_size (px) — iconized category tag badge style
    Field toggles: show_name, show_comment, show_rating, show_show, show_date, show_media
    reviews_per_show (int, default: 4) — mode="per_show"/per_show_slider only, max reviews shown per show
    review_align (left|center|right|alternating|alternating_lr, default: left) — mode="per_show"/per_show_slider only, per-review card text alignment; alternating cycles right → left → center → repeat, alternating_lr cycles left → right → repeat

per_show mode: Groups testimonials by their linked show (only shows with at least one linked, published testimonial are shown, ordered alphabetically). Each show renders as a single card — reusing the layout styling (classic|quote|minimal|spotlight|overlay) and image_position/image_fit/image_focus — showing the show's Testimonial Media image (falling back to the show's Image field), the show title, and up to reviews_per_show most recent reviews stacked inside that same card. With layout="overlay", the review stack flows below the image instead of pinning over it.

per_show_slider mode: Identical to per_show mode, but shows one show's card at a time in the same Slick carousel used by mode="slider" (arrows, dots, adaptive height, autoplay).

Examples: [stagekitwp_testimonials] • [stagekitwp_testimonials mode="grid" columns="2" layout="quote" show_name_placement="slug" image_position="left" image_focus="center_top" image_height="340"] • [stagekitwp_testimonials mode="full" layout="overlay" text_overlay="true" image_opacity="0.35" show_name_placement="image_indent" tag_icon_source="site_icon" tag_icon_size="20"] • [stagekitwp_testimonials mode="per_show" reviews_per_show="4" review_align="alternating"] • [stagekitwp_testimonials mode="per_show_slider" layout="spotlight" reviews_per_show="3"]