Now that we have our script loading it is time to create a tab for our settings and start loading/saving those settings from localStorage.

To accomplish our tab creation we will load a utility script called [WazeWrap](https://greasyfork.org/en/scripts/24851-wazewrap) which we will do by adding the below @require line to our header

`// @require https://greasyfork.org/scripts/24851-wazewrap/code/WazeWrap.js?version=229392`

Our header will now look like:

```javascript
// ==UserScript==
// @name         WazeDev First Script
// @namespace    http://tampermonkey.net/
// @version      0.1
// @description  Learning to script!
// @author       You
// @include      https://beta.waze.com/*
// @include      https://www.waze.com/forum/*
// @include      https://www.waze.com/editor*
// @include      https://www.waze.com/*/editor*
// @exclude      https://www.waze.com/user/editor*
// @require https://greasyfork.org/scripts/24851-wazewrap/code/WazeWrap.js?version=229392
// @grant        none
// ==/UserScript==
```