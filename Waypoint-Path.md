# Waypoint Path (Path Library / Director)

Plugin file: **`WaypointPath.cslist`**

Attach this script to an **Empty** (or any management atom). One instance stores **multiple named routes** and drives a person or ordinary atom that already has **`CharactorController.cslist`** or **`ObjectController.cslist`**.

> **Important:** Bake NavMesh first (NavMeshBuilder). The agent must be able to pathfind normally (`Is Sync` / `Start Move` on the agent plugin).

### Quick start

1. Add `WaypointPath.cslist` on an Empty.
2. Set **Agent Atom** to the full UID of the person / object that has CharactorController or ObjectController.
3. Turn on **Is Active**.
4. Create waypoints (right-column buttons, or desktop pick: **Shift + Middle mouse** append, **Ctrl+Shift + Middle mouse** overwrite the current edit point).
5. Press **Start Patrol (Current Route)** (or enable **Auto Start On Scene Load**).

Routes are saved with the scene via **`RoutesJson`** (Full store). You do not need a separate file for normal scene use.

### UI layout

* **Right column, top:** plugin help (**Waypoint Director / Path Library**).
* **Right column, rest:** **Waypoint Edit**, then **Action Parameters**.
* **Left column:** Runtime / Gizmos → Agent → Route Library → Path Settings / Chain → Patrol Control → Event Triggers.

---

## Runtime / Gizmos

* **Is Active**: Master switch. Turn this on before patrol or pick mode. When off, the plugin is idle (pick / undo hotkeys / patrol do not run).
* **Debug Log**: Extra SuperController log messages (start, complete, chain, validate, etc.).
* **Draw Path Gizmos**: Draw the route polyline and waypoint markers in the scene.
* **Snap To NavMesh**: Sample waypoint positions onto the NavMesh when possible (pick, patrol drive, preview).
* **Auto Start On Scene Load**: After the scene loads and the library is ready, automatically start the route selected in **Auto-Start Route**. Toggling this on while the scene is already open also tries to start.
* **Fire Path Triggers On Chain**: When a route finishes and chains into **Next Route After Complete**, also fire **Path Start / Path Complete** for each segment. Default is **off** to avoid nested trigger re-entrancy.
* **Chain: Enter Nearest Waypoint**: When chaining into the next route, start at the **closest playable waypoint** to the agent instead of index 0. Default **on**.
* **Entry Point As Start**: With nearest-entry chaining, treat that entry as the start of a wrap lap so the agent still visits the rest of the list before completing / chaining again. Default **on**.
* **Sync Edit Route To Playing**: While patrolling (especially after chaining), keep **Edit Route** aligned with the route currently playing so the editor list and gizmos match. Scene Auto-Start does **not** steal the editor onto another route.

Hidden storables (registered, not shown on the pane; still saved): **Draw Gizmos When Inactive**, **Stop Patrol On Deactivate** (default on — turning **Is Active** off stops the current patrol).

### What gizmos draw

* Always the **editor working list** (so **Edit Waypoint Index** matches the highlighted sphere).
* Skip points are dimmer and **do not** connect into the polyline.
* While patrolling a **different** route than the one you are editing, a faint overlay shows the live play list.
* A line from the agent to the current play target while moving.
* **Closed Path** (left, under Path Mode): for **Loop** only, draw a closing segment last→first. Once / PingPong never close.

Gizmos are simplified polyline + 8-segment wire circles (no Catmull-Rom / extra fill).

---

## Agent

* **Agent Atom**: Full atom UID of the controlled agent (person or object with CharactorController / ObjectController).  
  The director calls that plugin’s pathfinding (**Start Move**, target point). If the agent has no **Start Move** action, patrol will fail.

---

## Route library

One plugin holds a **library of named routes**. Each route has its own waypoint list, path mode, next-route link, and per-point data.

* **Edit Route**: Which route you are editing (and what **Start Patrol (Current Route)** starts).
* **Route Name**: Text field used when renaming.
* **New Route**: Create an empty route.
* **Duplicate Route**: Clone the current route (waypoints + settings).
* **Rename Route**: Apply the name from **Route Name**.
* **Delete Route**: Remove the current route (at least one route must remain).

Switching **Edit Route** flushes the current working list into the library and loads the selected route.

---

## Path settings / chain

These settings belong to the **current edit route** (saved per route in `RoutesJson`). Changing **Path Mode** while that route is playing also updates the live patrol mode.

* **Path Mode** (chooser default is **Loop**)
  * **Once**: Walk the playable list once, then complete (stop, or chain if Next is set).
  * **Loop**: After the last point, return to the first and keep looping until Stop. **If Next is set**, one full pass is treated as complete and the director chains (Loop alone never “completes”).
  * **PingPong**: Forward then reverse. **If Next is set**, reaching the end of the forward pass chains (same idea as Once + next).
* **Closed Path**: Gizmo-only close of Loop (see gizmos). Does not change walk order.
* **Next Route After Complete**: After the current route finishes a full pass, automatically start another route in the library. **None** = no chain.
* **Auto-Start Route**: Which route Auto Start uses on scene load (can differ from the route you are currently editing).
* **Arrive Distance**: How close the agent must get (XZ) to count as arrived.
* **Default Wait (s)**: Copied onto **new** waypoints when their wait is 0 (append / insert / pick). Patrol itself uses each point’s **Wait At Point**; 0 means no extra dwell.

### Chaining tips

* Build route A, set **Next Route After Complete** = B; build route B, optionally chain to C or None.
* **Once + Next** is the clearest A→B director chain. Loop / PingPong also chain after one pass when Next is set.
* Keep **Fire Path Triggers On Chain** off unless you need Timeline / logic on every segment start/end.
* Nearest entry avoids walking back to WP0 when the agent is already near another point on the next route.

---

## Patrol control

* **Start Patrol (Current Route)**: Begin following **Edit Route** from the start of its playable (non-skip) waypoints.
* **Stop**: Stop patrol and clear the active move.
* **Pause** / **Resume**: Pause and resume the current patrol.
* **Preview Go To Edit Point**: One-shot test: send the agent only to the currently selected **edit** waypoint (reachability check; does not start the full patrol).
* **Status**: Short text (Idle / moving index / wait / completed / chain).

Requires **Is Active**, a valid **Agent Atom**, and at least one non-skipped waypoint.

While patrolling, the agent follows a **skip-stripped clone** of the editor list. Live edits (position, atom, wait, skip, append, insert, delete, undo/redo) **update that clone and re-issue Start Move** when you are editing the same route that is playing — you do not need to press Start Patrol again.

---

## Waypoint edit (right column)

### Pick mode (desktop)

* **Pick Mode (Desktop Only)**: Enable scene picking (VR is not supported).
* **Shift + Middle mouse**: Append a new waypoint at the hit position.
* **Ctrl + Shift + Middle mouse**: Overwrite the **current edit index** position.
* Clicking on UI does not place points. **Is Active** must be on.

### Point fields

Changing these writes into the selected index immediately (no **Apply** button).

* **Edit Waypoint Index**: Select which point you are editing (highlighted in gizmos).
* **Waypoint Type**: **Position** (world `x,y,z`) or **Atom** (follow that atom’s transform as the goal). Atom goals are re-resolved while moving, so a moving target atom is followed.
* **Waypoint Name**: Optional name for **GoToWaypointName** and the list preview.
* **Position x,y,z**: Used when type is Position.
* **Waypoint Atom UID**: Used when type is Atom.
* **Wait At Point (s)**: Dwell after arriving before the next point. `0` = no extra wait.
* **Skip This Point**: Ignored when building the playable list (rebuilds live patrol if running).

Face-on-arrive (**None** / **WorldYaw** / **Atom** / **MoveDir**, yaw, face atom) is still stored per point but **hidden on the UI**.

### Edit buttons

* **This Edit Waypoint Arrive Trigger**: Per-waypoint EventTrigger for the **currently selected** index. Select the point first, then bind actions for that point only.
* **Append Waypoint** / **Insert At Index** / **Delete Current**
* **Undo (Ctrl+Z)** / **Redo (Ctrl+Y)** — desktop hotkeys work while **Is Active** is on (including when the mouse is over the plugin pane). Undo/redo also rebuilds a live patrol on the same route.

List preview under the buttons shows the current route’s points.

The following exist only as **callable actions** (not buttons on the pane): **ClearWaypoints**, **ValidateWaypoints**. Move Up / Move Down / Apply Edit / Sample From Agent are not on the current UI.

---

## Event triggers

VaM `EventTrigger` panels. `Trigger()` has **no payload** (cannot pass “this was waypoint 3” inside the trigger call).

| Trigger | When it fires |
|--------|----------------|
| **Path Start Trigger** | Real patrol begin: **Start Patrol**, **StartNamedRoute**, Auto-Start. **Not** when chaining into the next route unless **Fire Path Triggers On Chain** is on. |
| **Path Complete Trigger** | The path **finishes** (`FinishPathOnce`): Once last playable point, or Loop/PingPong with **Next** after one pass. **Loop with Next = None never completes** (it restarts). Suppressed on chain unless **Fire Path Triggers On Chain** is on. |
| **Arrive Trigger (global)** | Every playable waypoint arrival. Same action list for **all** points. Does **not** tell the target which index/name arrived. |
| **Loop Restart Trigger** | Loop wraps last → first **and** there is **no** next route. Not used when Loop chains after one lap. |
| **This Edit Waypoint Arrive Trigger** | Only that waypoint’s own trigger, after the global Arrive, if that point has actions. **This is how you bind different logic per point.** |

Use triggers to start Timeline, play animations, open UI, call other plugins, etc.

**If you need one global Arrive plus identity:** bind the receiver to also **read** a storable from this plugin (not shipped today). Until then, use **per-waypoint Arrive**.

---

## Action parameters (right, below edit) & callable actions

* **Route Name To Start/Switch**: Target route name for **StartNamedRoute** / **SwitchRoute**.
* **Jump Waypoint Name**: Target waypoint name for **GoToWaypointName**.

### Actions (Timeline / Trigger / other plugins)

| Action | Meaning |
|--------|---------|
| `StartPatrol` | Start current **Edit Route** |
| `StopPatrol` | Stop |
| `PausePatrol` / `ResumePatrol` | Pause / resume |
| `PreviewGoToEditPoint` | Preview move to edit index |
| `ClearWaypoints` | Clear current route points |
| `ValidateWaypoints` | Validate list (log) |
| `UndoWaypoints` / `RedoWaypoints` | Undo / redo |
| `DeleteCurrentWaypoint` | Delete edit index |
| `StartNamedRoute` | Start route named in **Route Name To Start/Switch** |
| `SwitchRoute` | Stop patrol and switch **Edit Route** to that name |
| `GoToWaypointIndex` | Jump live patrol target by play-list index |
| `GoToWaypointName` | Jump by **Jump Waypoint Name** (must be on the play list) |
| `SetAgentAtom` | Status hook; Agent Atom is already a storable |

---

## Notes / common issues

1. **Agent must have CharactorController or ObjectController** with working pathfinding and **Start Move**.
2. **Is Active** must be on for patrol, pick, and undo hotkeys.
3. Use **full atom UID** for Agent and waypoint atoms (Ctrl+C from the atom UI).
4. **Once + Next Route** is the clearest multi-stage chain. Loop without Next will not fire **Path Complete**.
5. Global **Arrive** cannot identify the point; use **This Edit Waypoint Arrive Trigger** per index.
6. If scene reload seems to wipe routes, check that **RoutesJson** is present on the plugin (the plugin guards against accidental empty overwrites during restore).
7. Ordinary atoms: put **ObjectController** on the object, set that object as **Agent Atom**, same director workflow as people.

Related wiki pages: [Basic navigation function](https://github.com/bosssu/AdvancedPathfindingSystem/wiki/Basic-navigation-function), [Pathfinding of ordinary atoms](https://github.com/bosssu/AdvancedPathfindingSystem/wiki/Pathfinding-of-ordinary-atoms), [Navigation Mesh baking component](https://github.com/bosssu/AdvancedPathfindingSystem/wiki/Navigation-Mesh-baking-component).
