# The Interface of WADDU #

### Interface Elements ###

WADDU basically contains five UI-Elements:

  1. Menu
  1. Addons
  1. Mappings (Addon Details)
  1. Threads
  1. Log

Here's a picture of them:<br>
<img src='http://waddu.flauschig.ch/images/waddu_interface.png' />

<h3>The Menu</h3>

Here's an overview of the Menues and a short description of what they do:<br>
<img src='http://waddu.flauschig.ch/images/menue.png' />

<ul><li>File<br>
<ul><li>Settings - Shows the Settings Dialog<br>
</li><li>Exit - Exits WADDU</li></ul></li></ul>

<ul><li>Addons<br>
<ul><li>Reload Local Addons - Rescan your Addon Folder<br>
</li><li>Check for Updates - Checks all your Addons for new Versions<br>
</li><li>Update all Addons - Updates checked Addons with the newest Version</li></ul></li></ul>

<ul><li>Help<br>
<ul><li>Collect unknown Addons - Shows a Screen with Addons that WADDU doesn't know<br>
</li><li>Check for Update - Checks if there is a newer Version of WADDU<br>
</li><li>About - Shows some Info about WADDU</li></ul></li></ul>

<h3>The Addon Screen</h3>

The Addon Screen has Filter possibilities on top. You can select which Addons should be displayed ("Installed", "Not Installed", "Sub Addon", "Blizzard") and a Text they contain (like "Broker" if you want only the broker Addons).<br>
<br>
The main part is the List with the Addons according to your Filter settings.<br>
The Grid contains for Columns:<br>
<ul><li>Name - The Name (Folder Name) of the Addon<br>
</li><li>Last Updated - The Time when you last updated this Addon<br>
</li><li>Local Version - The Version you have installed<br>
</li><li>Preferred Mapping - Which Mapping it will use to update the Addon</li></ul>

You can also Right-Click any Addon from the List and get a Context-Menu:<br>
<img src='http://waddu.flauschig.ch/images/ctx_addon.png' />

<ul><li>Check for Update - Checks this Addon if it needs Updating<br>
</li><li>Update - Update this Addon with the Preferred Mapping<br>
</li><li>Ignore - WADDU will never touch this Addon (until un-ignored)<br>
</li><li>Mappings - Manually select the Preferred Mapping<br>
</li><li>Set as Updated - Set the Updated-Date of this Addon to "now"</li></ul>

<h3>The Mappings Screen</h3>

Here you see all known Mappings for the selected Addon, it's Relation to other Addons and it's known SubAddons.<br>
<br>
You can Right-Click any Mapping and get a Context-Menu:<br>
<img src='http://waddu.flauschig.ch/images/ctx_mapping.png' />

<ul><li>Change Log - Shows the ChangeLog of this Addon and Site (where possible)<br>
</li><li>Check Version - Gets the actual Version for this Addon and Site<br>
</li><li>Update - Updates the Addon from this Site (regardless if needed or not)<br>
</li><li>Set as Preferred - Sets this Mapping as the Preferred for this Addon<br>
</li><li>Info - Shows the Info-Page of this Addon and Site in your Browser<br>
</li><li>Download - Downloads the actual File for this Addon and Site with your Browser</li></ul>

<h3>The Thread Screen</h3>

Here you see what the Threads are doing. You see if a thread is checking a Version of if it is downloading a File and how much it has already downloaded.<br>
<br>
<h3>The Log Screen</h3>

Here you can see what WADDU is doing behind. You can select which Messages you want to see (select "Debug" for everything). You can also Right-Click it to clear it.<br>
<br><br>
The entire Log is saved into the File "log.txt" at the same Location where "Waddu.exe" is.