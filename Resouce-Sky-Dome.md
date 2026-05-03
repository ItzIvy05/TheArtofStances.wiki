# Sky Dome Mesh Creation Guide

This guide explains how to create a Sky Dome mesh for use with [Custom Skills Framework](https://www.nexusmods.com/skyrimspecialedition/mods/41780).

I went through hell figuring this out, so hopefully this makes the process easier for anyone making their own custom skill tree.

## Goal

The goal is to define where each perk node appears and how the skill tree is arranged.

## Tools Needed

Recommended tools:

- NifSkope
- Blender (optional, but recommended)

## Method One: Blender

This method uses Blender to calculate the distance, spacing, and angle between perk nodes.

First, we are going to use a custom Python script I wrote for Blender.

### Steps

1. Load the mesh into Blender.
2. Go to the **Scripting** tab.
3. Click **New**.
4. Paste the script below.
5. Click **Run Script**.

```python
import bpy
import math
import re

PREFIX = "Point"
COUNT = 19

# Flip this if the order goes the wrong way
DIRECTION = -1

KEEP_POINT00_LOCKED = True
KEEP_Z = True


def point_index(name):
    m = re.match(r"^Point(\d+)", name)
    if not m:
        return None
    return int(m.group(1))


# Find Point00 to Point18
found = {}

for obj in bpy.data.objects:
    idx = point_index(obj.name)
    if idx is None:
        continue

    if 0 <= idx < COUNT:
        exact = f"{PREFIX}{idx:02d}"
        if idx not in found or obj.name == exact:
            found[idx] = obj

missing = [i for i in range(COUNT) if i not in found]
if missing:
    raise Exception("Missing: " + ", ".join(f"{PREFIX}{i:02d}" for i in missing))

points = [found[i] for i in range(COUNT)]

p0 = points[0]

# Use LOCAL location, same style as NIF node values
x0 = p0.location.x
y0 = p0.location.y
z0 = p0.location.z

radius = math.sqrt(x0 * x0 + y0 * y0)

if radius == 0:
    raise Exception("Point00 is at X/Y 0. Move Point00 outward first.")

start_angle = math.atan2(y0, x0)
step = (math.tau / COUNT) * DIRECTION

for i, obj in enumerate(points):
    old_z = obj.location.z

    angle = start_angle + step * i

    new_x = math.cos(angle) * radius
    new_y = math.sin(angle) * radius

    if KEEP_POINT00_LOCKED and i == 0:
        new_x = x0
        new_y = y0

    obj.location.x = new_x
    obj.location.y = new_y

    if KEEP_Z:
        obj.location.z = old_z
    else:
        obj.location.z = z0

    print(
        f"{obj.name}: "
        f"X {obj.location.x:.6f} "
        f"Y {obj.location.y:.6f} "
        f"Z {obj.location.z:.6f}"
    )

bpy.context.view_layer.update()
```

This script will calculate proper coordinates for each `Point` node.

After running the script, select each point in Blender and copy its location values from **Object Properties**. Then paste those values into the matching node's **Translation** section in NifSkope.

If your layout also needs rotation changes, adjust the **Rotation** values in NifSkope separately. The script is mainly for fixing node position and spacing.

## Basic Workflow

```text
Start with a working CSF mesh/reference
        ↓
Duplicate or edit the node layout
        ↓
Place nodes in Blender or NifSkope
        ↓
Check spacing and rotation
        ↓
Save/export the mesh
        ↓
Connect it to the custom skill tree
        ↓
Test in-game
        ↓
Adjust until the layout looks correct
```

Do not wait until the end to test everything. Test often.

## Plan the Tree First

Before editing the mesh, decide:

- How many total skill nodes the tree needs.
- Which node is the starting node.
- Which nodes are branches.
- Which nodes are capstones or mastery perks.
- Whether the layout should be a circle, oval, semi-circle, or branching shape.

For The Art of Stances, a circular or semi-circular layout works well because it gives the tree a combat-school / stance-disciplines look.

## Node Count Matters

Always confirm the total node count before spacing anything.

The angle step is:

```text
360 / total number of nodes
```

For example, if the tree has 19 total nodes:

```text
360 / 19 = 18.9473684211 degrees
```

Using the wrong number throws the entire circle off.

```text
19 nodes means use 360 / 19
18 nodes means use 360 / 18
30 nodes means use 360 / 30
```

Do not use `360 / 18` for a 19-node tree.

## Formula for Any Number of Skill Nodes

Use this formula so the method works for any number of skills in one mesh.

```text
N = total number of skill nodes
Index = current node number, starting at 0
AngleStep = 360 / N
Angle = StartAngle + (Index * AngleStep)
```

Then place each node with:

```text
X = CenterX + RadiusX * cos(Angle)
Y = CenterY + RadiusY * sin(Angle)
Z = chosen Z value or original Z value
```

For a perfect circle:

```text
RadiusX = RadiusY
```

For a wider oval tree:

```text
RadiusX > RadiusY
```

This is useful because the CSF menu space is usually wider than it is tall.

## Formula Variables

| Variable | Meaning |
|---|---|
| `N` | Total number of skill nodes in the mesh |
| `Index` | Current node number, starting from `0` |
| `AngleStep` | Spacing between each node |
| `StartAngle` | Rotates the whole layout without changing spacing |
| `Angle` | Final angle for the current node |
| `CenterX` | Horizontal center of the tree |
| `CenterY` | Vertical center of the tree |
| `RadiusX` | Width of the circle or oval |
| `RadiusY` | Height of the circle or oval |
| `Z` | Depth value used by the mesh |

## Example: 19 Nodes

```text
N = 19
AngleStep = 360 / 19
AngleStep = 18.9473684211 degrees
```

Angles are generated like this:

```text
Node 0  = StartAngle + (0  * 18.9473684211)
Node 1  = StartAngle + (1  * 18.9473684211)
Node 2  = StartAngle + (2  * 18.9473684211)
Node 3  = StartAngle + (3  * 18.9473684211)
...
Node 18 = StartAngle + (18 * 18.9473684211)
```

For a different tree size, only change `N`.

```text
8 nodes  = 360 / 8  = 45 degrees each
12 nodes = 360 / 12 = 30 degrees each
19 nodes = 360 / 19 = 18.9473684211 degrees each
30 nodes = 360 / 30 = 12 degrees each
```

## Generic Node Tracking Table

| Node | Purpose | Formula Angle | X Formula | Y Formula | Z | Notes |
|---|---|---|---|---|---|---|
| 0 | Start | `StartAngle + (0 * 360/N)` | `CenterX + RadiusX * cos(Angle)` | `CenterY + RadiusY * sin(Angle)` |  | Anchor node |
| 1 |  | `StartAngle + (1 * 360/N)` | `CenterX + RadiusX * cos(Angle)` | `CenterY + RadiusY * sin(Angle)` |  |  |
| 2 |  | `StartAngle + (2 * 360/N)` | `CenterX + RadiusX * cos(Angle)` | `CenterY + RadiusY * sin(Angle)` |  |  |
| ... |  | `StartAngle + (Index * 360/N)` | `CenterX + RadiusX * cos(Angle)` | `CenterY + RadiusY * sin(Angle)` |  |  |
| N-1 | Final node | `StartAngle + ((N-1) * 360/N)` | `CenterX + RadiusX * cos(Angle)` | `CenterY + RadiusY * sin(Angle)` |  |  |

## Blender Notes

Blender is useful when many nodes need to be moved into a clean pattern.

General approach:

1. Select the node objects.
2. Pick a center point.
3. Decide whether one node should stay fixed.
4. Calculate the radius from the fixed node to the center.
5. Place the rest of the nodes evenly using the formula.
6. Keep each node's local orientation readable.

Important:

- Do not randomly reset rotations if the node orientation already works.
- Do not move nodes too far from the intended hand-placed design unless rebuilding the whole tree.
- Preserve Z unless depth needs to change.

## NifSkope Notes

NifSkope is useful for manual fixes and final checking.

Check:

- Translation values.
- Rotation values.
- Node visibility.
- Node scale.
- Parent/child relationships.
- Whether any node is too faint or hidden.

If a node looks faint or invisible in-game, check:

- Scale.
- Material.
- Alpha.
- Z position.
- Whether it is behind another mesh part.
- Whether the mesh branch is enabled and visible.

## Keeping One Node Fixed

Sometimes the first node should stay exactly where it is and the rest of the tree should be adjusted around it.

In that case:

1. Treat the first node as the anchor.
2. Use its current position as the reference point.
3. Calculate the center and radius from that anchor.
4. Place the remaining nodes using equal angle spacing.

This avoids destroying a layout that already mostly works.

## Rotation Notes

Position and rotation are separate problems.

A node can be correctly placed but still look wrong if its rotation is off.

When adjusting rotation:

- Keep the front of the node facing the menu camera.
- Avoid random flipping.
- Test in-game after major rotation edits.
- Save backups before mass rotation edits.

## Backup Rule

Before doing any large edit, make a backup.

Suggested backup names:

```text
stances_skilltree_before_circle_edit.nif
stances_skilltree_after_circle_edit.nif
stances_skilltree_ingame_test_01.nif
stances_skilltree_final.nif
```

## In-Game Testing Checklist

Check:

- The skill tree opens correctly.
- Every node is visible.
- The starting node is clear.
- Branches are readable.
- Nodes are evenly spaced.
- No node is hidden behind another node.
- No node is too faint.
- Perk selection works.
- The mastery/capstone perk is visually obvious.

Take screenshots after each test so changes can be compared.

## Final Rule

```text
Small edit → save backup → test in-game → screenshot → adjust
```

The important lesson is not one exact coordinate set. The important lesson is knowing the formula so the mesh can support as many skill nodes as needed.
