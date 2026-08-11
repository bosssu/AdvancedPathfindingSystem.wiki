
# Waypoint Path (Path Library / Director)

Plugin file: **`WaypointPath.cslist`**

Attach this script to an **Empty** (or any management atom). One instance can store **multiple named routes** and drive a character or ordinary atom that already has **`CharactorController.cslist`** or **`ObjectController.cslist`**.

> **Important:** Bake NavMesh first (NavMeshBuilder). The agent must be able to pathfind normally (Is Sync / Start Move available on the agent plugin).

### Quick start

1. Add `WaypointPath.cslist` on an Empty.
2. Set **Agent Atom** to the full UID of the person / object that has CharactorController or ObjectController.
3. Turn on **Is Active**.
4. Create waypoints (UI buttons, or desktop pick: **Shift + Middle mouse** to append, **Ctrl+Shift + Middle mouse** to overwrite the current edit point).
5. Press **Start Patrol (Current Route)** (or enable **Auto Start On Scene Load**).

Routes are saved with the scene via **`RoutesJson`** (Full store). You do not need a separate file for normal scene use.

---

## Runtime / Gizmos

<img width="268" height="253" alt="image" src="https://github.com/user-attachments/assets/97ce0452-d0a9-4b8e-89c0-9815fdfe1c50" />

* **Is Active**: Master switch. Turn this on before patrol or pick mode. When off, the plugin is idle.
* **Debug Log**: Extra SuperController log messages for troubleshooting (start, complete, chain, validate, etc.).
* **Draw Path Gizmos**: Draw the route polyline / waypoint markers in the scene.
* **Draw Gizmos When Inactive**: Still draw the path when **Is Active** is off (for editing layout without running).
* **Snap To NavMesh**: Sample waypoint positions onto the NavMesh when possible.
* **Auto Start On Scene Load**: After the scene loads and the library is ready, automatically start the route selected in **Auto-Start Route**.
* **Stop Patrol On Deactivate**: When you turn **Is Active** off, stop the current patrol.
* **Fire Path Triggers On Chain**: When a route finishes and chains into **Next Route After Complete**, also fire **Path Start / Path Complete** for each segment. Default is **off** to avoid nested trigger re-entrancy.
* **Sync Edit Route To Playing**: While patrolling (especially after chaining), keep the **Edit Route** chooser aligned with the route currently playing so UI and gizmos match.

---

## Agent

* **Agent Atom**: Full atom UID of the controlled agent (person or object with CharactorController / ObjectController).  
  The director calls that plugin’s pathfinding (**Start Move**, target point / atom, etc.). If the agent has no **Start Move** action, patrol will fail.

---

## Route library

<img width="267" height="268" alt="image" src="https://github.com/user-attachments/assets/c3293975-5926-4b17-84e7-4a7e98cf3750" />

One plugin holds a **library of named routes**. Each route has its own waypoint list, path mode, and optional next-route link.

* **Edit Route**: Which route you are editing (and usually starting with **Start Patrol**).
* **Route Name**: Text field used when renaming.
* **New Route**: Create an empty route.
* **Duplicate Route**: Clone the current route (waypoints + settings).
* **Rename Route**: Apply the name from **Route Name**.
* **Delete Route**: Remove the current route (at least one route must remain).

Switching **Edit Route** flushes the current working list into the library and loads the selected route for editing.

---

## Path settings / chain

<img width="274" height="363" alt="image" src="https://github.com/user-attachments/assets/579a2f9f-3e87-4ab2-8342-30a39f309f85" />

These settings belong to the **current edit route** (saved per route in `RoutesJson`).

* **Path Mode**
  * **Once**: Walk the list once, then complete (stop, or chain if Next is set).
  * **Loop**: After the last point, return to the first and keep looping (until Stop). If **Next Route After Complete** is set, completion / chain rules still apply when a full pass is treated as complete depending on setup—prefer **Once + Next** for simple A→B director chains; use **Loop** for continuous patrol on one route.
  * **PingPong**: Forward then reverse along the list.
* **Next Route After Complete**: After the current route finishes a full pass (typically **Once**), automatically start another route in the library. Set to **None** to stop after complete (or keep looping if mode is Loop with no chain).
* **Auto-Start Route**: Which route Auto Start uses on scene load (can differ from the route you are currently editing).
* **Arrive Distance**: How close the agent must get to count as “arrived” at a waypoint.
* **Default Wait (s)**: Default dwell time when a waypoint’s own wait is not specified / zero (see per-point wait).

### Chaining tips

* Build route A, set **Next Route After Complete** = B; build route B, optionally chain to C or None.
* Keep **Fire Path Triggers On Chain** off unless you need Timeline / logic on every segment start/end.
* Gizmo draw prefers the route you are editing; during play, the active play list is what the agent follows.

---

## Patrol control

<img width="263" height="241" alt="image" src="https://github.com/user-attachments/assets/2002c622-e19a-40c4-8554-f317b720770e" />

* **Start Patrol (Current Route)**: Begin following the **Edit Route** (or the route selected for play) from the start of its playable waypoints.
* **Stop**: Stop patrol and clear the active move.
* **Pause** / **Resume**: Pause and resume the current patrol.
* **Preview Go To Edit Point**: One-shot test: send the agent only to the currently selected edit waypoint (useful to check reachability).
* **Status**: Short text (Idle / Active / running index, etc.).

Requires **Is Active**, a valid **Agent Atom**, and at least one non-skipped waypoint.

---

## Waypoint edit

<img width="359" height="540" alt="image" src="https://github.com/user-attachments/assets/d0f79efb-e44c-4bab-9bd5-d6a2e18aab62" />


### Pick mode (desktop)

* **Pick Mode (Desktop Only)**: Enable scene picking (VR is not supported for this mode).
* **Shift + Middle mouse button**: Append a new waypoint at the hit position.
* **Ctrl + Shift + Middle mouse button**: Overwrite the **current edit index** position.
* Clicking on UI does not place points. **Is Active** must be on.

### Point fields

<img width="376" height="503" alt="image" src="https://github.com/user-attachments/assets/9a27a286-1c09-43a5-b78e-6234d6e5662b" />


* **Edit Waypoint Index**: Select which point you are editing.
* **Waypoint Type**: **Position** (world `x,y,z`) or **Atom** (follow that atom’s transform as the goal).
* **Waypoint Name**: Optional name for jump-by-name actions and readability in the list.
* **Position x,y,z**: Used when type is Position.
* **Waypoint Atom UID**: Used when type is Atom.
* **Wait At Point (s)**: Dwell after arriving before moving to the next point (0 = use default / no extra wait as configured).
* **Skip This Point**: Point is ignored when building the playable list.
* **Face Mode On Arrive**: **None** / **WorldYaw** / **Atom** / **MoveDir** — how the agent should face after arrival.
* **Face Yaw** / **Face Target Atom**: Used with WorldYaw / Atom face modes.

### Edit buttons

* **Apply Edit To Current**: Write UI fields into the selected index.
* **Append Waypoint** / **Insert At Index** / **Delete Current**
* **Undo** / **Redo** (also **Ctrl+Z** / **Ctrl+Y** while focused appropriately)
* **Move Up** / **Move Down**: Reorder points.
* **Sample From Agent Position**: Fill position from the agent’s current location.
* **Clear Route Waypoints**: Empty the current route’s list.
* **Validate All Waypoints**: Check atoms exist, NavMesh snap, etc. Results go to the log.
* List preview text shows the current route’s points for quick inspection.

---

## Event triggers

<img width="284" height="212" alt="image" src="https://github.com/user-attachments/assets/2358e25f-8c2a-4923-8c06-737132c4c7b2" />


Configure VaM-style event triggers (same idea as other plugins):

* **Path Start Trigger**: When a patrol segment starts.
* **Path Complete Trigger**: When a route pass completes.
* **Arrive Trigger (global)**: Fired on every waypoint arrival (all points).
* **Loop Restart Trigger**: When Loop returns to the beginning of the list.
* **Current Point Arrive Trigger**: Per-waypoint trigger stored with the **currently selected edit index** (edit the point first, then open this panel to bind actions for that point).

Use triggers to start Timeline, play animations, open UI, call other plugins, etc.

---

## Action parameters (right side) & callable actions

Text fields used by actions:

* **Route Name To Start/Switch**: Target route name for **StartNamedRoute** / **SwitchRoute**.
* **Jump Waypoint Name**: Target waypoint name for **GoToWaypointName**.

### Actions (for Timeline / Trigger / other plugins)

| Action | Meaning |
|--------|---------|
| `StartPatrol` | Start current route |
| `StopPatrol` | Stop |
| `PausePatrol` / `ResumePatrol` | Pause / resume |
| `PreviewGoToEditPoint` | Preview move to edit index |
| `ClearWaypoints` | Clear current route points |
| `ValidateWaypoints` | Validate list |
| `UndoWaypoints` / `RedoWaypoints` | Undo / redo |
| `DeleteCurrentWaypoint` | Delete edit index |
| `StartNamedRoute` | Start route named in **Route Name To Start/Switch** |
| `SwitchRoute` | Switch edit/play focus to that route name |
| `GoToWaypointIndex` | Jump patrol target by edit/play index (as implemented) |
| `GoToWaypointName` | Jump by **Jump Waypoint Name** |
| `SetAgentAtom` | Apply agent atom from the storable field |

---

## Notes / common issues

1. **Agent must have CharactorController or ObjectController** with working pathfinding and **Start Move**.
2. **Is Active** must be on for patrol and pick mode.
3. Use **full atom UID** for Agent and waypoint atoms (Ctrl+C from the atom UI).
4. **Once + Next Route** is the clearest way to chain multi-stage scenes (e.g. enter room → wait → leave).
5. If scene reload seems to wipe routes, check that **RoutesJson** is present on the plugin and you did not clear the library while callbacks were restoring (plugin guards against accidental empty overwrites).
6. Ordinary atoms: put **ObjectController** on the object, set that object as **Agent Atom**, same director workflow as people.

Related wiki pages: [Basic navigation function](https://github.com/bosssu/AdvancedPathfindingSystem/wiki/Basic-navigation-function), [Pathfinding of ordinary atoms](https://github.com/bosssu/AdvancedPathfindingSystem/wiki/Pathfinding-of-ordinary-atoms), [Navigation Mesh baking component](https://github.com/bosssu/AdvancedPathfindingSystem/wiki/Navigation-Mesh-baking-component).
