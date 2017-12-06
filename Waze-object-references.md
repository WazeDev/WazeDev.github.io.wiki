The best method for exploring what is available to interact with WME is to open the console and explore the W object.  What is expressed below will (likely) never be fully representative of what is available in the W object due to the complexity and the WME devs changing things as they need to for new feature development or bug fixes.

## Chaning HN Edit Mode
`W.editingMediator.on('change:editingHouseNumbers', callbackFunc)`

In the callbackFunc you will need to detect if you are currently in HN edit mode, which you can do by checking this variable: `W.editingMediator.attributes.editingHouseNumbers`

## Selection Changed
`W.selectionManager.events.register('selectionchanged', this, callbackFunc);`

In your `callbackFunc` you should check if you have any selected items before proceeding (assuming you are going to do something with a Place/Segment once it is selected) since this event fires when something is selected **and** when de-selected.  You can check if you have anything selected with either `W.selectionManager.hasSelectedItems()` or `W.selectionManager.selectedItems.length > 0`.
