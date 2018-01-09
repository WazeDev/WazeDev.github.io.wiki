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

In order to get started we will need to declare our layer variable at the top of the script.
```javascript
var wazedevSelectedLayer;
```

Next, at the beginning of our `init` method we will instantiate our layer.  This is done with a new OpenLayers.Layer.Vector object.  To this constructor we will pass the layer name and set the properties.  The properties that we are most concerned about are giving it a unique name (I typically just added two underscores to the same name I passed as the first parameter) and a styleMap if necessary.  For this script we are not going to use a styleMap for the layer, instead we will define a style and pass it to the Openlayers.Feature.Vector that will be drawn. Below will be our layer definition.

Note: You will see many scripts also define a property for `displayInLayerSwitcher` which used to be how you would add a layer to the layer menu.  The way the layer menu is built has changed and this property no longer has any affect, so it can be omitted.

```javascript
wazedevSelectedLayer = new OL.Layer.Vector("wazedevSelectedLayer",{uniqueName: "__wazedevSelectedLayer"});
        W.map.addLayer(wazedevSelectedLayer);
        wazedevSelectedLayer.setVisibility(true);
```

So now we have a layer that we can draw on when the user selects a segment or a Place.  Now we need to set up our event handler for when something is selected/de-selected.  To do this we use the following:

```javascript
 W.selectionManager.events.register("selectionchanged", null, callback);
```

Likewise, to unregister the event:
```javascript
 W.selectionManager.events.unregister("selectionchanged", null, callback);
```
We will add a check in our `initializeSettings` function, after loading out settings from `localStorage`, to check if the script is Enabled.  If it is, we will set up our `selectionchanged` handler.

```javascript
        if(settings.Enabled)
            W.selectionManager.events.register("selectionchanged", null, drawSelection);
```
Next we need to modify our Enabled checkbox's changed handler to add and remove this event handler.  When the script is disabled it will also need to clear the layer to make sure anything that has been drawn is removed.  We will add the following:
```javascript
if(this.checked)
    W.selectionManager.events.register("selectionchanged", null, drawSelection);
else
{
    W.selectionManager.events.unregister("selectionchanged", null, drawSelection);
    wazedevSelectedLayer.removeAllFeatures();
}
```

Our `initializeSettings` method should now look like this:
```javascript
function initializeSettings()
    {
        loadSettings();
        setChecked('wazedevEnabled', settings.Enabled);

        $('#wazedevUsername').text(W.loginManager.user.userName);
        $('#wazedevRank').text(W.loginManager.user.normalizedLevel);
        $('#wazedevTotalEdits').text(W.loginManager.user.totalEdits);
        $('#wazedevTotalPoints').text(W.loginManager.user.totalPoints);
        $('#wazedevAM').text(W.loginManager.user.isAreaManager);
        $('#wazedevEditableAreas').text(W.loginManager.user.areas.length);

        if(settings.Enabled)
            W.selectionManager.events.register("selectionchanged", null, drawSelection);

        $('.wazedevSettingsCheckbox').change(function() {
             var settingName = $(this)[0].id.substr(7);
            settings[settingName] = this.checked;
            saveSettings();
            if(this.checked)
                W.selectionManager.events.register("selectionchanged", null, drawSelection);
            else
            {
                W.selectionManager.events.unregister("selectionchanged", null, drawSelection);
                wazedevSelectedLayer.removeAllFeatures();
            }
        });
    }
```