# Tether Link - Multiplayer Rope Physics

## Usage Guide

[Installation](#installation) · [Quick Start](#quick-start) · [Demo Map](#demo-map) · [Rope Settings](#tether-chain-settings) · [Blueprint Functions](#blueprint-functions) · [Blueprint Events](#blueprint-events) · [Troubleshooting](#troubleshooting)

---

## Overview

**Tether Link** is a C++ runtime plugin for Unreal Engine 5 that connects multiplayer characters with ropes. Players can pull teammates, wrap ropes around obstacles and rescue each other using their normal movement controls.

If a teammate falls over a ledge, **one player can hold them** by running away from the edge. **Two players can pull them back up** once both ropes are tight. No extra pull button is required.

```text
Player A ───── 5 m ───── Player B ───── 5 m ───── Player C
```

Each neighboring pair has its own rope. Player B feels the pull from both sides. If C falls, A can help B as soon as the rope between A and B tightens.

---

## Main Features

- Automatic player linking or custom team order
- Movement-based pulling, dragging and load sharing
- Rope wrapping around posts and corners
- Co-op rescues on static ledges
- Adjustable rope length, pull strength, resistance and hanging load
- Custom rope material, color, radius and attachment socket
- Server-authoritative rope physics with client-side movement prediction
- Blueprint functions and events for multiplayer gameplay

---

## Installation

### Fab Installation

1. Install **Tether Link** for your Unreal Engine version through Fab or the Epic Games Launcher.
2. Open **Edit → Plugins** and enable **Tether Link** and **Procedural Mesh Component**.
3. Restart the editor if prompted.

### Manual Installation

Close Unreal Editor and copy the `TetherLink` folder into your project's `Plugins` folder. Check that the plugin descriptor is in this location.

```text
YourProject/Plugins/TetherLink/TetherLink.uplugin
```

If you are using the source package, build your project's Editor target before reopening the project. Enable both plugins under **Edit → Plugins**.

---

## Quick Start

### 1. Character Setup

1. Duplicate your existing **Character Blueprint** and open the copy.
2. Select **File → Reparent Blueprint** and choose **Tether Character**.
3. Check that the character uses **Tether Movement Component**.
4. In **Class Defaults**, keep both **Replicates** and **Replicate Movement** enabled.
5. Compile and save the Blueprint.

> **Custom movement** — If your character already uses a custom movement component, integrate its prediction and saved moves with `TetherMovementComponent` before switching your main character.

### 2. GameMode and Level Setup

1. Set the new character as your GameMode's **Default Pawn Class**.
2. Check **World Settings → GameMode Override** to make sure the level uses that GameMode.
3. Place one **Tether Chain** actor in the level and leave **Auto Link Players** enabled.
4. Place neighboring **Player Starts** less than **500 cm** apart for the default rope length. Leave enough room for each character to spawn.

### 3. Multiplayer Test

Open the **Play** dropdown and use these settings.

| Setting | Value |
| --- | --- |
| Play Mode | New Editor Window (PIE) |
| Net Mode | Play As Listen Server |
| Number of Players | 3 |

Start the session. The first rope appears when the second compatible player joins. The third player connects to the second.

### 4. Try a Rescue

1. Have Player C walk off a static ledge with a clear landing area.
2. Run Player B directly away from the edge at full speed. Once the first swing settles, B can hold C in place.
3. Move Player A away from B until the rope between A and B tightens.
4. Keep A and B running away from the edge together. C rises and climbs over the ledge automatically.

If B stops pulling before A joins in, C's weight starts dragging B toward the edge. In a two-player session, you can practice holding a teammate. Use three players to complete the lift.

---

## Demo Map

If your package includes **L_TetherCliff**, you can test the plugin immediately after installation.

1. In the Content Browser, enable **Settings → Show Plugin Content**.
2. Open **TetherLink Content → Demo → Maps → L_TetherCliff**.
3. Choose **Play As Listen Server** with **2 players** for pulling and wrapping or **3 players** for a full rescue.

| Demo Control | Action |
| --- | --- |
| WASD | Move |
| Mouse | Look around |
| Space | Jump |
| R | Reset the entire team |

Open **BP_TetherEvents** to see how the demo binds the rope events. Check the **Output Log** while playing to see which players triggered them.

If the Demo folder is unavailable, follow [Quick Start](#quick-start) in your own level.

---

## Rope Wrapping

Give posts and walls simple collision that matches their shape. Enable **Wrap Obstacles** on the Tether Chain and configure the obstacle's collision settings.

| Setting | Value |
| --- | --- |
| Collision Enabled | Query Only or Query and Physics |
| Response to the selected Rope Channel | Block |
| Default Rope Channel | Pawn |

Walk around a post while your teammate stays still. The rope follows the surface and pulls each player toward the nearest contact point. Walk back around the post in the opposite direction to unwrap it.

A **5 m** rope with **2 m** wrapped around a post leaves **3 m** to share between the two free ends.

---

## Tether Chain Settings

Select **Tether Chain** in your level and open **Details → Tether**.

| Setting | Default | Description |
| --- | --- | --- |
| Auto Link Players | On | Connects compatible characters in player controller order. |
| Max Players | 8 | Sets the player limit per chain from 2 to 32. The demo map has three spawn points. |
| Rope Length | 500 cm | Sets the length of each link from 150 to 5000 cm. |
| Pull Strength | 1.5 | Scales dragging, sliding and lifting together. Range is 0.25 to 10. |
| Standing Resistance | 4.5 | Higher values make idle teammates harder to drag. |
| Hanging Load | 205 | Higher values increase the downward pull of a hanging player. |
| Wrap Obstacles | On | Allows the rope to wrap around posts and corners. |
| Rope Channel | Pawn | Selects the collision channel used for obstacle queries. |
| Ledge Contact | On | Allows players to be pulled over static ledges. |
| Rope Radius | 1.65 cm | Controls rope thickness and obstacle clearance. |
| Waist Socket | None | Attaches the visible rope to a socket on the character mesh. |
| Rope Material | BasicShapeMaterial | Sets the material used to draw the rope. |
| Rope Color | Brown | Tints materials that expose a vector parameter named `Color`. |

### Adjusting Pull Strength

Try **0.75** for a gentler pull, **1.5** for the default behavior or **3.0** for faster dragging and lifting.

Increasing **Pull Strength** alone keeps the same rescue balance. With the default load and resistance, one teammate holds a hanging player and two lift them.

---

## Blueprint Functions

Call these functions on a **Tether Chain** reference on the **server**.

| Function | Usage |
| --- | --- |
| **Set Members** | Pass an ordered array of characters. A successful call switches the chain to manual linking. An empty array detaches everyone. |
| **Set Pull Strength** | Changes the pull strength at runtime and replicates the new value to clients. |
| **Set Rope Enabled** | Enables or disables rope simulation and rendering for the entire chain. Disabling clears existing wraps. |

For example, call **Set Pull Strength** with **New Strength** set to `3.0` when your team enters a boost zone. Set it back to `1.5` when they leave to restore the default.

### Custom Player Order

To connect A directly to C and place B at the other end, disable **Auto Link Players** and call **Set Members** once all three characters have spawned.

```text
Make Array [A, C, B] → Set Members → Return Value
```

The resulting chain is **A — C — B**. Check the return value before starting the round. Each character must be unique and can belong to only one chain at a time.

### Character State

From a **Tether Character** reference, call **Get Tether Movement** to access the following nodes.

- **Is Tethered** checks whether the character is linked.
- **Is Being Dragged On Ground** checks for passive dragging on the owning client or server.

---

## Blueprint Events

Drag from a **Tether Chain** reference in your Blueprint and bind the events you need on **BeginPlay**.

| Event | Outputs | When It Fires |
| --- | --- | --- |
| **On Rope Taut** | Link Index, Player A, Player B | A rope comes under tension. Link indices start at 0. |
| **On Player Hanging** | Player | The rope catches a falling player, even if two links support them. |
| **On Player Rescued** | Player | The rescued player lands after being pulled over a ledge. Requires **Ledge Contact**. |

### Example — Award a Rescue Point

1. On **BeginPlay**, use **Bind Event to On Player Rescued**.
2. Create a custom event from the red **Event** pin.
3. Connect the custom event to **Switch Has Authority**.
4. From **Authority**, add one point to your team's score.

The **Player** output identifies the rescued character. Use it to show the correct name in your rescue notification.

---

## Camera and Animation

Open **Character Movement → Tether** on your character.

- **Follow Drag** turns the camera toward the pull when the player stops looking around. Disable it if your own camera system handles this.
- **Animate Ground Drag** supplies movement information to the animation graph while a teammate drags the character.

In **Tether Character → Class Defaults → Tether → Camera**, **Ignore Linked Players For Camera** keeps teammates from pushing the camera forward.

---

## Multiplayer

The server validates movement and calculates rope forces and contact points. Each client predicts its own movement and draws the rope locally from the replicated data.

Late joiners receive the current tension and hanging states. Previous rescues are not replayed. If you bind events after play begins, get the **Links** array from your Tether Chain. Use **Break Tether Link State** on each entry and check **Under Tension**, **Hanging A** and **Hanging B**.

Your game handles session creation, matchmaking and invitations. Tether Link works with your existing multiplayer session.

---

## Troubleshooting

| Problem | What to Check |
| --- | --- |
| No rope appears | Make sure two compatible characters are in the same session. Check the active GameMode, pawn class, replication settings and **Auto Link Players**. |
| The rope passes through a post | Check simple collision, **Wrap Obstacles** and the obstacle's response to **Rope Channel**. |
| A hanging player stays in place | Use two helpers, tighten both ropes and pull away from the edge. Check **Ledge Contact** and leave room to land. |
| **Set Members** returns false | Call it on the server. Check for duplicate characters, membership in another chain and the **Max Players** limit. |
| The rope stretches briefly | Sudden falls, ledge transitions and network corrections can temporarily affect the visible rope length. |

Each rope supports up to **60 obstacle contacts** and **one static ledge**. Ropes do not collide with each other or form knots.

---

## Help

For questions or support, join our [Discord](https://discord.gg/AsFK3tzqNm) or email [contact@voidy.games](mailto:contact@voidy.games).

---

## Developer

**Batuu**

