At this point we have a script that reads & loads some user information into a tab, and saves & loads the checked state of our Enabled checkbox.  Now we need to do something when the script is enabled, either when loading WME or when the user toggles the Enabled setting.

When enabled:
* Attach `selectionchange` handler
* When we have items selected
  * When a segment is selected, retrieve the geometry
  * Draw the line according to the segment geometry retrieved
* When no items are selected
  * Clear the layer we were drawing on

When disabled:
* Detach the event handler
* Clear the layer we were drawing on
