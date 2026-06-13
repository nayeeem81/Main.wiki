
---

## Summary

The **Panel Step Up/Down System** provides a complete, production-ready solution for drag-free panel reordering with:

✅ **Robust Selection:** Single-select with visual feedback  
✅ **Smart Buttons:** Contextual enable/disable based on position  
✅ **Order Tracking:** Real-time array of positions and IDs  
✅ **Server Integration:** CSRF-protected API posting  
✅ **Accessibility:** Keyboard support (Enter), proper ARIA labels  
✅ **UX Polish:** Smooth scrolling, visual states, error handling  
✅ **Extensibility:** Easy to customize and extend  

The system is ready for integration into Razor Pages applications with minimal configuration.
# Panel Step Up/Down System - Technical Documentation

## Table of Contents
1. [Overview](#overview)
2. [System Architecture](#system-architecture)
3. [Code Flow & Initialization](#code-flow--initialization)
4. [Core Functionality](#core-functionality)
5. [Data Structures](#data-structures)
6. [Event Handling](#event-handling)
7. [API Integration](#api-integration)
8. [Security & CSRF Protection](#security--csrf-protection)
9. [Usage Examples](#usage-examples)
10. [Error Handling](#error-handling)

---

## Overview

The **Panel Step Up/Down System** is a JavaScript module that enables users to reorder panel elements in a list by:

- **Selecting** individual panels with visual feedback
- **Moving** panels up or down one position at a time
- **Savechanges** with a button click or Enter key press
- **Persisting** the new order to a server API

### Key Features
✅ Single-select only (no multi-select)  
✅ Smart button visibility (shown only when panel is selected)  
✅ Arrow button state management (disabled at boundaries)  
✅ Smooth scrolling to keep panels in viewport  
✅ CSRF-protected POST requests  
✅ Real-time order tracking  
✅ Keyboard accessibility (Enter to save)

---

## System Architecture

### Component Hierarchy


### Relationships

---

## Code Flow & Initialization

### 1. Page Load Sequence


### Step 1: `ensurePanelIds()`
Ensures every panel has a unique identifier:

### Step 2: `initializePanelOrder()`
Builds the initial order tracking array:

**Output:**

### Step 3: `setupPanels()`
Attaches click event listeners:

---

## Core Functionality

### Selection Flow

#### User Clicks a Panel

#### `selectPanel()` Code

### Control Button Creation

#### `addControls()` Details

### Movement Flow

#### User Clicks Up Arrow (↑)

#### Example: Moving Up

**State Examples:**

### Save Flow

#### User Clicks Save Button or Presses Enter

---

## Data Structures

### `panelOrder` Array

**Type:** `Array<{ id: string, position: number }>`

**Purpose:** Tracks current panel ordering with positions

**Example:**


### DOM Attributes

**Panel ID Hierarchy:**

**Selected Panel:**
---

## Event Handling

### Click Events

| Event | Handler | Action |
|-------|---------|--------|
| Panel single click | `selectPanel()` | Select panel, show controls |
| Panel double-click | `unselectPanel()` | Deselect, hide controls |
| Up arrow click | `moveUp()` | Move panel up, update order |
| Down arrow click | `moveDown()` | Move panel down, update order |
| Save button click | `doSave()` | POST order to server |

### Keyboard Events

| Key | Condition | Action |
|-----|-----------|--------|
| Enter | Panel selected | Call `doSave()` |

### Content Events

---

## API Integration

### Server Endpoint

**Route:** `POST /PageContent/Pages/UpdatePositions`
**Area:** `PageContent`
**Controller:** `PagesController`
**Action:** `UpdatePositions`

### Request Payload


### Response Example

### `postPanelPositionArray()` Details

---

## Security & CSRF Protection

### CSRF Token Retrieval

The system looks for CSRF tokens in this order:


### Razor Page Setup

Add to your layout or Razor Page:

---

### Server-Side Validation

The controller action requires validation:


## Usage Examples

### Basic HTML Setup


### With Data Attributes


### Customizing Save Action

The system POSTs to `UpdatePositions` by default. To use a different action:

---

## Error Handling

### Common Issues & Solutions

#### Issue: CSRF Token Not Found

**Symptom:** POST request fails with 400/403 error

**Solution:**

#### Issue: Panels Not Getting IDs

**Symptom:** Console shows `null` in panelOrder

**Solution:**

#### Issue: Controls Not Appearing After Selection

**Symptom:** Clicking panel doesn't show buttons

**Solution:**

#### Issue: Server Returns 404

**Symptom:** POST request returns 404 error

**Solution:**
---

## Complete Flow Diagram

---

## Performance Considerations

### DOM Updates
- Controls are created/destroyed on select/unselect (minimal DOM churn)
- Panel reordering via `insertBefore()` (efficient DOM manipulation)
- Event listeners bound once at initialization

### Array Operations
- `updatePanelOrder()` rebuilds array on each move (O(n) operation)
- Array map operation is lightweight for typical use (10-100 panels)

### Network
- Single POST request on save (efficient)
- Includes entire order in one payload

### Optimization Tips
### Custom Move Handler

---

## Extension Points

### Custom Save Handler
