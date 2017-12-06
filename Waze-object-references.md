The best method for exploring what is available to interact with WME is to open the console and explore the W object.  What is expressed below will (likely) never be fully representative of what is available in the W object due to the complexity and the WME devs changing things as they need to for new feature development or bug fixes.

## Selection Changed
`W.selectionManager.events.register('selectionchanged', this, callbackFunc);`

In your `callbackFunc` you should check if you have any selected items before proceeding (assuming you are going to do something with a Place/Segment once it is selected) since this event fires when something is selected **and** when de-selected.  You can check if you have anything selected with either `W.selectionManager.hasSelectedItems()` or `W.selectionManager.selectedItems.count > 0`.
