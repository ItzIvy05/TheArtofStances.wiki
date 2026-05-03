# Sky Dome Mesh Creation Guide

This guide explains how to create a Sky Dome mesh for use with [Custom Skills Framework](https://www.nexusmods.com/skyrimspecialedition/mods/41780).

I went through hell figuring this out, so hopefully this makes the process easier for anyone making their own custom skill tree.

## Goal

The goal is to define where each perk node appears and how the skill tree is arranged.

## Node/Points Count Matters
Confirm the total node count before spacing anything.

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

## Tools Needed

Recommended tools:

- NifSkope
- Blender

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


### Now for nerds 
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