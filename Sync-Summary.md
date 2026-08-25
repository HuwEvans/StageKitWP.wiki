<img src="https://mptg.info/wp-content/uploads/2026/08/stagekitwp-icon-150-150.svg" alt="Left aligned Logo" align="left" width="150" height="150" hspace="10">
<br>

### StageKitWP Sync Plugin

<br clear="left" />
<br>



How Folder Discovery Works
StageKitWP Sync automatically discovers SharePoint folders on first sync:

Extract folder name from SharePoint image URL (e.g., "People", "Sponsors")
Search SharePoint for matching folder
Cache the folder ID for future syncs (80% faster)
Manual Overrides
If auto-discovery doesn't work for your setup:

Go to the "Manual Overrides" tab
Add folder name and manually specify its ID
These overrides take precedence over auto-discovery
Cache Management
Refresh Cache: Re-discover all folders from SharePoint
Clear Cache: Remove all cached folders (auto-discover on next sync)
Finding Folder IDs
To get a folder ID from SharePoint:

Open SharePoint in your browser
Navigate to the folder
Check the URL for the folder ID (usually in the path)
Or use the copy button next to cached folders
Performance Tips
First sync: Auto-discovers folders (normal speed)
Subsequent syncs: Use cached IDs (~80% faster)
Multiple syncs of same data: Reuse existing attachments (no re-downloads)