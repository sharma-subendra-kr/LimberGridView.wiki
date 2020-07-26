## Classes

<dl>
<dt><a href="#LimberGridView">LimberGridView</a></dt>
<dd></dd>
</dl>

## Typedefs

<dl>
<dt><a href="#options">options</a> : <code>object</code></dt>
<dd><p>Parameters to constructor function</p>
</dd>
<dt><a href="#isMobileCheck">isMobileCheck</a> ⇒ <code>boolean</code></dt>
<dd></dd>
<dt><a href="#itemMouseDownMoveCheck">itemMouseDownMoveCheck</a> ⇒ <code>boolean</code></dt>
<dd></dd>
<dt><a href="#itemMouseDownResizeCheck">itemMouseDownResizeCheck</a> ⇒ <code>boolean</code></dt>
<dd></dd>
<dt><a href="#gridData">gridData</a> : <code>object</code></dt>
<dd><p>Warning: Keys here to be set only once during the application development lifecycle. Changes later on are dangerous and will result in unwanted behaviour. Output from function getGridData are scaled as per the dimensions defined here. If custom values are used then they should be passed everytime a new instance is created.</p>
</dd>
<dt><a href="#positionData">positionData</a> : <code>Array.&lt;object&gt;</code></dt>
<dd><p>Array of Position Data of the items on grid. These are scaled during the runtime. Use getGridData function to get data to store on the database which is scaled accorging to gridData.</p>
</dd>
<dt><a href="#callbacks">callbacks</a> : <code>object</code></dt>
<dd><p>Object containing all the callbacks</p>
</dd>
<dt><a href="#renderComplete">renderComplete</a> : <code>function</code></dt>
<dd></dd>
<dt><a href="#renderContent">renderContent</a> ⇒ <code>string</code> | <code>Element</code> | <code>object</code></dt>
<dd></dd>
<dt><a href="#addComplete">addComplete</a> : <code>function</code></dt>
<dd></dd>
<dt><a href="#removeComplete">removeComplete</a> : <code>function</code></dt>
<dd></dd>
<dt><a href="#moveComplete">moveComplete</a> : <code>function</code></dt>
<dd></dd>
<dt><a href="#resizeComplete">resizeComplete</a> : <code>function</code></dt>
<dd></dd>
<dt><a href="#renderPlugin">renderPlugin</a> : <code>function</code></dt>
<dd></dd>
<dt><a href="#removePlugin">removePlugin</a> : <code>function</code></dt>
<dd></dd>
<dt><a href="#publicConstants">publicConstants</a> : <code>object</code></dt>
<dd><p>Constants which you can change or set at any point of time to get the desired behaviour.</p>
</dd>
</dl>

<a name="LimberGridView"></a>

## LimberGridView
**Kind**: global class  

* [LimberGridView](#LimberGridView)
    * [.renderItem(index)](#LimberGridView+renderItem)
    * [.getGridData()](#LimberGridView+getGridData) ⇒ <code>object</code>
    * [.setDeskInteractMode(flag)](#LimberGridView+setDeskInteractMode)
    * [.setLatchMovedItem(flag)](#LimberGridView+setLatchMovedItem)
    * [.addItem(item)](#LimberGridView+addItem)
    * [.removeItem(index)](#LimberGridView+removeItem)
    * [.setIsMobileCheck(f)](#LimberGridView+setIsMobileCheck)

<a name="LimberGridView+renderItem"></a>

### limberGridView.renderItem(index)
Call this function to forcefully re-render the contents of the item. Internally calls renderContent. Must be called inside resizeComplete

**Kind**: instance method of [<code>LimberGridView</code>](#LimberGridView)  

| Param | Type | Description |
| --- | --- | --- |
| index | <code>number</code> | Index of item to force re-render. |

<a name="LimberGridView+getGridData"></a>

### limberGridView.getGridData() ⇒ <code>object</code>
Call this function to get positionData scaled according to gridData.

**Kind**: instance method of [<code>LimberGridView</code>](#LimberGridView)  
**Returns**: <code>object</code> - Object containing gridData and positionData.  
<a name="LimberGridView+setDeskInteractMode"></a>

### limberGridView.setDeskInteractMode(flag)
Call this function to change DESK_INTERACTION_MODE during runtime.

**Kind**: instance method of [<code>LimberGridView</code>](#LimberGridView)  

| Param | Type | Description |
| --- | --- | --- |
| flag | <code>string</code> | String "ADD" or "CUTSPACE" |

<a name="LimberGridView+setLatchMovedItem"></a>

### limberGridView.setLatchMovedItem(flag)
Call this function to change LATCH_MOVED_ITEM during runtime.

**Kind**: instance method of [<code>LimberGridView</code>](#LimberGridView)  

| Param | Type | Description |
| --- | --- | --- |
| flag | <code>boolean</code> | Boolean true or false. To latch or not to latch. |

<a name="LimberGridView+addItem"></a>

### limberGridView.addItem(item)
Call this function to add an item.

**Kind**: instance method of [<code>LimberGridView</code>](#LimberGridView)  

| Param | Type | Description |
| --- | --- | --- |
| item | <code>object</code> | Object with optional properties width and height. |

<a name="LimberGridView+removeItem"></a>

### limberGridView.removeItem(index)
Call this function to remove an item with the index.

**Kind**: instance method of [<code>LimberGridView</code>](#LimberGridView)  

| Param | Type | Description |
| --- | --- | --- |
| index | <code>number</code> | Index of the item to be removed. |

<a name="LimberGridView+setIsMobileCheck"></a>

### limberGridView.setIsMobileCheck(f)
Set isMobileCheck callback function during runtime

**Kind**: instance method of [<code>LimberGridView</code>](#LimberGridView)  

| Param | Type | Description |
| --- | --- | --- |
| f | [<code>isMobileCheck</code>](#isMobileCheck) | isMobileCheck callback to check if the screen is a mobile device screen. |

<a name="options"></a>

## options : <code>object</code>
Parameters to constructor function

**Kind**: global typedef  
**Properties**

| Name | Type | Description |
| --- | --- | --- |
| el | <code>string</code> \| <code>object</code> | id of the container or element object |
| editable | <code>boolean</code> | If enabled user can resize, move, cut space, interactivelu add on the desk. Default is true. |
| enableInteractiveAddAndCut | <code>boolean</code> | If enabled user can add and cut space on the desk. Default is true. |
| enableTouchInteraction | <code>boolean</code> | If enabled user can use touch interaction on items on desk and on the desk. Default is true. |
| autoArrange | <code>boolean</code> | If enabled first render is autoarranged. Autoarrange also happens when a faulty data is received during window resize. |
| reRenderOnResize | <code>boolean</code> | If enabled rerender on window resize. Passing false is dangerous. Default is true. |
| callback | [<code>isMobileCheck</code>](#isMobileCheck) | A callback that returns a boolean which tells that the screen is or is not a mobile screen |
| pseudoElementContainer | <code>string</code> \| <code>object</code> | The id of the element or the element where the pseudo elements are rendered that appear during moving. |
| callback | [<code>itemMouseDownMoveCheck</code>](#itemMouseDownMoveCheck) | A callback function to tell whether the mouse down event has occured at a desired location on the item for move event. |
| callback | [<code>itemMouseDownResizeCheck</code>](#itemMouseDownResizeCheck) | A callback function to tell whether the mouse down event has occured at a desired location on the item for resize event. |
| gridData | <code>object</code> | Warning: Keys here to be set only once during the application development lifecycle. Changes later on are dangerous and will result in unwanted behaviour. Output from function getGridData are scaled as per the dimensions defined here. If custom values are used then they should be passed everytime a new instance is created. |
| positionData | <code>Array.&lt;object&gt;</code> | input position data of items to render. |
| callbacks | <code>object</code> | An object containing various callbacks. |
| publicConstants | <code>object</code> | Constants which you can change or set at any point of time to get the desired behaviour. |

<a name="isMobileCheck"></a>

## isMobileCheck ⇒ <code>boolean</code>
**Kind**: global typedef  
**Returns**: <code>boolean</code> - Returns true if the screen matches media queries for a mobile screen.  
<a name="itemMouseDownMoveCheck"></a>

## itemMouseDownMoveCheck ⇒ <code>boolean</code>
**Kind**: global typedef  
**Returns**: <code>boolean</code> - Returns true if the mouse down happened at a desired location on the item for move event.  

| Param | Type | Description |
| --- | --- | --- |
| x | <code>Number</code> | point along the x axis axis where the mouse down happened on the item |
| y | <code>Number</code> | point along the y axis axis where the mouse down happened on the item |
| positionData | <code>object</code> | object for the item. |
| index | <code>number</code> | Index of the item in positionData array. |
| target | <code>object</code> | target element where the mouse down happened. |

<a name="itemMouseDownResizeCheck"></a>

## itemMouseDownResizeCheck ⇒ <code>boolean</code>
**Kind**: global typedef  
**Returns**: <code>boolean</code> - Returns true if the mouse down happened at a desired location on the item for resize event.  

| Param | Type | Description |
| --- | --- | --- |
| x | <code>Number</code> | point along the x axis axis where the mouse down happened on the item |
| y | <code>Number</code> | point along the y axis axis where the mouse down happened on the item |
| positionData | <code>object</code> | object for the item. |
| index | <code>number</code> | Index of the item in positionData array. |
| target | <code>object</code> | target element where the mouse down happened. |

<a name="gridData"></a>

## gridData : <code>object</code>
Warning: Keys here to be set only once during the application development lifecycle. Changes later on are dangerous and will result in unwanted behaviour. Output from function getGridData are scaled as per the dimensions defined here. If custom values are used then they should be passed everytime a new instance is created.

**Kind**: global typedef  
**Properties**

| Name | Type | Description |
| --- | --- | --- |
| WIDTH | <code>number</code> | Width of the Grid. It is scaled internally as per the device size for visual consistency. Default value is 1920. |
| HEIGHT | <code>number</code> | Height of the Grid. It is scaled internally as per the device size for visual consistency. Default value is 1080. |
| MARGIN | <code>number</code> | Margin or the items maintained by Arrange Engine. It is scaled internally as per the device size for visual consistency. Default value is 8. |
| MIN_HEIGHT_AND_WIDTH | <code>number</code> | Min height and width of the items. It is scaled internally as per the device size for visual consistency. A lower number affects the performance of the arrange algorithm. Default value is 150. |

<a name="positionData"></a>

## positionData : <code>Array.&lt;object&gt;</code>
Array of Position Data of the items on grid. These are scaled during the runtime. Use getGridData function to get data to store on the database which is scaled accorging to gridData.

**Kind**: global typedef  
**Properties**

| Name | Type | Description |
| --- | --- | --- |
| x | <code>number</code> | positon of item along the x axis. |
| y | <code>number</code> | positon of item along the y axis. |
| width | <code>number</code> | Width of the item. |
| height | <code>number</code> | Height of the item. |

<a name="callbacks"></a>

## callbacks : <code>object</code>
Object containing all the callbacks

**Kind**: global typedef  
**Properties**

| Name | Type | Description |
| --- | --- | --- |
| callback | [<code>renderComplete</code>](#renderComplete) | Callback function called after rendering of all the items or a single item are complete. This is not called after re-rendering of items whose indices are affected due to removal of any item. |
| callback | [<code>renderContent</code>](#renderContent) | Callback function called to get the contents to attach to the item as children. |
| callback | [<code>addComplete</code>](#addComplete) | Callback function called when addition of an item is complete. |
| callback | [<code>removeComplete</code>](#removeComplete) | Callback function called when removing of item is complete. |
| callback | [<code>moveComplete</code>](#moveComplete) | Callback function called when moving of item is complete. |
| callback | [<code>resizeComplete</code>](#resizeComplete) | Callback function called when resizing of item is complete. |
| callback | [<code>renderPlugin</code>](#renderPlugin) | Callback function called after renderContent and before renderComplete and addComplete but after removeComplete  for items to be rerender after a removeal of an item. |
| callback | [<code>removePlugin</code>](#removePlugin) | Callback function called before the item is removed from the DOM. Also before removeComplete. |

<a name="renderComplete"></a>

## renderComplete : <code>function</code>
**Kind**: global typedef  

| Param | Type | Description |
| --- | --- | --- |
| index | <code>undefined</code> \| <code>number</code> | Index is the index of the item rendered or undefined if the item was rendered by the constructor or on resize. |

<a name="renderContent"></a>

## renderContent ⇒ <code>string</code> \| <code>Element</code> \| <code>object</code>
**Kind**: global typedef  
**Returns**: <code>string</code> \| <code>Element</code> \| <code>object</code> - String representing DOM elements. Instance of an Element. Any object.  

| Param | Type | Description |
| --- | --- | --- |
| index | <code>number</code> | Index of the item. |
| width | <code>number</code> | Width of the item. |
| height | <code>number</code> | Height of the item. |
| type | <code>undefined</code> \| <code>string</code> | Type is undefined for all occurances except when item is freshly added. |

<a name="addComplete"></a>

## addComplete : <code>function</code>
**Kind**: global typedef  

| Param | Type | Description |
| --- | --- | --- |
| index | <code>number</code> | Index of the item added. |

<a name="removeComplete"></a>

## removeComplete : <code>function</code>
**Kind**: global typedef  

| Param | Type | Description |
| --- | --- | --- |
| index | <code>number</code> | Index of the item removed. |

<a name="moveComplete"></a>

## moveComplete : <code>function</code>
**Kind**: global typedef  

| Param | Type | Description |
| --- | --- | --- |
| index | <code>number</code> | Index of the item moved. |
| toX | <code>number</code> | Position along the x axis where the item is moved. |
| toY | <code>number</code> | Position along the y axis where the item is moved. |
| arrangedIndices | <code>Array.&lt;number&gt;</code> | Indices of the arranged items. |

<a name="resizeComplete"></a>

## resizeComplete : <code>function</code>
**Kind**: global typedef  

| Param | Type | Description |
| --- | --- | --- |
| index | <code>number</code> | Index of the resized item. |
| width | <code>number</code> | Width of the item resized. |
| height | <code>number</code> | Height of the item resized. |
| arrangedIndices | <code>Array.&lt;number&gt;</code> | Indices of the arranged items. |

<a name="renderPlugin"></a>

## renderPlugin : <code>function</code>
**Kind**: global typedef  

| Param | Type | Description |
| --- | --- | --- |
| renderData | <code>object</code> | Data received from renderContent callback. |
| element | <code>Element</code> | Element object of the item that is being rendered. |

<a name="removePlugin"></a>

## removePlugin : <code>function</code>
**Kind**: global typedef  

| Param | Type | Description |
| --- | --- | --- |
| element | <code>Element</code> | Element which is going to be removed. |

<a name="publicConstants"></a>

## publicConstants : <code>object</code>
Constants which you can change or set at any point of time to get the desired behaviour.

**Kind**: global typedef  
**Properties**

| Name | Type | Description |
| --- | --- | --- |
| mobileAspectRatio | <code>number</code> | A nummber denoting the aspect ratio of each item for mobile view e.g. 5:4. Default value is 5/4. |
| moveGuideRadius | <code>number</code> | Radius of the Move guide radius a pseudo element at the top left corner of the item. You can remove move guide for a customized look and feel. Default value is 10. |
| resizeSquareGuideLength | <code>number</code> | Length of the square that is rendered at the bottom right corner of the item as a pseudo element. Default value is 10. |
| resizeSquareGuideBorderWidth | <code>number</code> | Width of the border of the square that is rendered at the bottom right corner of the item as a pseudo element. Default value is 3. |
| autoScrollDistance | <code>number</code> | A number by which the grid or desk is scrolled automatically on height increments for touch mode. Default value is 50. |
| autoScrollPoint | <code>number</code> | A height above the bottom at which scroll happens automatically for touch mode. Default value is 50. |
| moveOrResizeHeightIncrements | <code>number</code> | A number by which the height of the grid view is increased while resizing, adding or cuttting space when you reach the bottom for touch mode. Default value is 50. |
| mouseDownTime | <code>number</code> | Time to wait before initiating move, add or resize routines for mouse interaction. Default value is 500ms. |
| touchHoldTime | <code>number</code> | Time to wait before initiating move, add or resize routines for touch mode. Default value is 300ms. |
| demoWaitTime | <code>number</code> | TIme to wait before a demo of resize or move is initiated. Waring a very low demo wait time will cause unwanted behaviour as the algorithm needs some time to calculate next positions. Default is 500ms. |
| windowResizeTimeTime | <code>number</code> | Time to wait before initiating resize routines. Default value is 1000ms. |
| deskInteraction | <code>string</code> | Flag which tells whether the user wants to add an item or cut space by mouse or touch interaction. Default value is ADD. |
| latchMovedItem | <code>boolean</code> | To latch or not to latch on to other items when overlapped while dragging to move an item. Default value is true. |
| animateMovedItem | <code>boolean</code> | Wether to animate or not to animate the moved item. Default value is false. |
| animateTime | <code>numer</code> | Time to wait before re-activating animate to the moved item. Re-activating means the moved item should animate if other items are moved resized later. This flag might have some more features later on. Default value is 250ms. |