# Panel Step Up/Down JavaScript - Function Summary

## Overview
The `panel-step-updown.js` file provides a complete panel management system for reordering items with up/down arrow buttons. Users can select panels, move them up or down in the list, and save the new order to a server API.

## Data Flow
### User clicks panel (single click): 
1. selectPanel() → adds .selected class + controls ↓ 

### Users click over a Panel:
1. ↑/↓: moveUp() / moveDown() 
- reorders DOM 
- updatePanelOrder() 
- updates panelOrder array

### User clicks Save / presses Enter:
2. doSave()
- postPanelPositionArray() 
- POST /PageContent/Pages/UpdatePositions with array 
- Server persists order 
- unselectPanel()
- removes controls



---

## Core Functions

### `ensurePanelIds()`
**Purpose:** Ensure all panels have unique IDs for tracking and identification.  
**Parameters:** None  
**Returns:** Void  
**Usage:** Called during initialization to assign `data-panel-id` attributes to panel elements if they don't already have IDs.

---

### `initializePanelOrder()`
**Purpose:** Initialize and build the panel order array on page load.  
**Parameters:** None  
**Returns:** Void  
**Usage:** Called once during `DOMContentLoaded` event to capture the initial panel order.

---

### `setupPanels()`
**Purpose:** Attach event listeners to all panel elements.  
**Parameters:** None  
**Returns:** Void  
**Details:**
  - Single click to select a panel
  - Double-click to unselect a panel
  - Ignores double-clicks on single-click handler

---

### `selectPanel(panel)`
**Purpose:** Select a panel and show its control buttons (up, down, save).  
**Parameters:**
  - `panel` (HTMLElement): The panel div to select
**Returns:** Void  
**Details:**
  - Deselects previously selected panel
  - Adds `.selected` class to new panel
  - Creates and displays control buttons
  - Scrolls panel into view

---

### `addControls(panel)`
**Purpose:** Create and inject up arrow, down arrow, and save buttons into a selected panel.  
**Parameters:**
  - `panel` (HTMLElement): The panel to add controls to
**Returns:** Void  
**Details:**
  - Creates `.panel-controls` div container
  - Creates up arrow button (↑)
  - Creates down arrow button (↓)
  - Creates save button
  - Attaches click event listeners to each button
  - Calls `updateArrowVisibility()` to enable/disable as needed

---

### `removeControls(panel)`
**Purpose:** Remove control buttons from a panel.  
**Parameters:**
  - `panel` (HTMLElement): The panel to remove controls from
**Returns:** Void  
**Details:** Removes the entire `.panel-controls` container and its buttons.

---

### `updateArrowVisibility()`
**Purpose:** Enable/disable arrow buttons based on panel position.  
**Parameters:** None  
**Returns:** Void  
**Details:**
  - Disables up arrow if panel is first
  - Disables down arrow if panel is last
  - Adds `.disabled` class to greyed-out buttons

---

### `ensureVisible()`
**Purpose:** Scroll the selected panel into view smoothly.  
**Parameters:** None  
**Returns:** Void  
**Usage:** Uses `scrollIntoView()` with smooth behavior and `block: 'nearest'` positioning.

---

### `moveUp()`
**Purpose:** Move the selected panel up one position in the list.  
**Parameters:** None  
**Returns:** Void  
**Details:**
  - Validates panel is not already first
  - Inserts panel before its previous sibling
  - Updates order array
  - Updates arrow visibility
  - Scrolls panel into view

---

### `moveDown()`
**Purpose:** Move the selected panel down one position in the list.  
**Parameters:** None  
**Returns:** Void  
**Details:**
  - Validates panel is not already last
  - Inserts next panel before current panel
  - Updates order array
  - Updates arrow visibility
  - Scrolls panel into view

---

### `updatePanelOrder()`
**Purpose:** Rebuild the `panelOrder` array with current positions and IDs.  
**Parameters:** None  
**Returns:** Array of `{ id, position }` objects  
**Details:**
  - Maps all `.panel` elements
  - Extracts ID from `data-panel-id` or `id` attribute
  - Logs array to console for debugging
  - Updates global `panelOrder` variable

---

### `doSave()`
**Purpose:** Save the updated panel order to the server and unselect the panel.  
**Parameters:** None  
**Returns:** Async (Promise)  
**Details:**
  - Updates the panel order array
  - Calls `postPanelPositionArray()` to POST to server
  - Logs success to console
  - Catches and logs errors
  - Unselects panel after success

---

### `unselectPanel()`
**Purpose:** Deselect the currently selected panel and remove its controls.  
**Parameters:** None  
**Returns:** Void  
**Details:**
  - Removes `.selected` class
  - Removes control buttons
  - Sets `selectedPanel` to null

---

### `postPanelPositionArray(panelArray, action = 'UpdatePositions')`
**Purpose:** POST the entire updated panel order array to the server.  
**Parameters:**
  - `panelArray` (Array): Array of `{ id, position }` objects
  - `action` (String, optional): Controller action name (default: `'UpdatePositions'`)
**Returns:** Async (Promise) - JSON response from server or true  
**Details:**
  - Validates array is non-empty
  - Retrieves CSRF antiforgery token from meta tag or hidden input
  - POSTs to `POST /PageContent/Pages/{action}`
  - Includes antiforgery token in request headers
  - Handles JSON responses

---

## Event Listeners

### Document Keydown Event
**Trigger:** User presses Enter key  
**Action:** Calls `doSave()` if a panel is currently selected

### Document DOMContentLoaded Event
**Trigger:** Page loads  
**Action:** Initializes all panel functionality:
  1. `ensurePanelIds()`
  2. `initializePanelOrder()`
  3. `setupPanels()`

---

## Global Variables

| Variable | Type | Purpose |
|----------|------|---------|
| `listPanel` | HTMLElement | Reference to `.list-panel` container |
| `selectedPanel` | HTMLElement \| null | Currently selected panel |
| `panelOrder` | Array | Tracks `[{ id, position }, ...]` |

---

