<img src="https://mptg.info/wp-content/uploads/2026/08/stagekitwp-icon-150-150.svg" alt="Left aligned Logo" align="left" width="150" height="150" hspace="10">
<br>

#### [stagekitwp_venues]

<br clear="left" />
<br>
Purpose: Display venue information with addresses, phone numbers, websites, Google Maps links, and interactive map thumbnails.

Display: Each venue shows name, address, contact details, optional photo, Google Maps map thumbnail, and clickable Google Maps link.

Google Maps Integration:

    If latitude and longitude are provided for a venue, a direct link to Google Maps is displayed
    If latitude/longitude provided AND a Google Maps API key is configured, a map thumbnail image is displayed showing the venue location with a red marker
    Otherwise, the address is used for the maps link
    To enable map thumbnails, add your Google Maps API key in StageKitWP → Settings → Google Maps API Key

Parameters:

    show_id (integer, optional) - Display the specific venue assigned to a show

Example: [stagekitwp_venues] or [stagekitwp_venues show_id="123"]

Note: Venues are managed through the Venues admin menu. Shows are linked to venues in the Season Builder (Details tab) or Show Details meta box.