# 03. Core Modules

This guide covers the six core Python modules that form the heart of the UnrealPythonLibrary.

## Module Overview

| Module | Lines | Purpose |
|--------|-------|---------|
| [AssetFunctions.py](../UnrealProject/UnrealPythonLibrary/Plugins/UnrealPythonLibraryPlugin/Content/Python/PythonLibraries/AssetFunctions.py) | 345 | Asset pipeline and import system |
| [WorldFunctions.py](../UnrealProject/UnrealPythonLibrary/Plugins/UnrealPythonLibraryPlugin/Content/Python/PythonLibraries/WorldFunctions.py) | 74 | Actor and world management |
| [EditorFunctions.py](../UnrealProject/UnrealPythonLibrary/Plugins/UnrealPythonLibraryPlugin/Content/Python/PythonLibraries/EditorFunctions.py) | 45 | Editor control and viewport |
| [SequencerFunctions.py](../UnrealProject/UnrealPythonLibrary/Plugins/UnrealPythonLibraryPlugin/Content/Python/PythonLibraries/SequencerFunctions.py) | 46 | Animation and cinematics |
| [QtFunctions.py](../UnrealProject/UnrealPythonLibrary/Plugins/UnrealPythonLibraryPlugin/Content/Python/PythonLibraries/QtFunctions.py) | 46 | UI window management |
| [PythonHelpers.py](../UnrealProject/UnrealPythonLibrary/Plugins/UnrealPythonLibraryPlugin/Content/Python/PythonLibraries/PythonHelpers.py) | 28 | Utility functions |

---

## 1. AssetFunctions.py

**File:** [AssetFunctions.py](../UnrealProject/UnrealPythonLibrary/Plugins/UnrealPythonLibraryPlugin/Content/Python/PythonLibraries/AssetFunctions.py)
**Size:** 345 lines (largest module)
**Purpose:** Complete asset lifecycle management

### Key Functions

#### Asset Creation

**`createGenericAsset(asset_path, asset_class, unique_name=True)`** — Lines 33-72

Creates any type of Unreal asset using the factory pattern.

```python
import unreal

# Create a material
material = createGenericAsset('/Game/Materials/MyMaterial', unreal.Material)

# Create a texture
texture = createGenericAsset('/Game/Textures/MyTexture', unreal.Texture2D)

# Create a static mesh (empty)
mesh = createGenericAsset('/Game/Meshes/MyMesh', unreal.StaticMesh)
```

**Key Features:**
- Automatic name conflict resolution with `unique_name`
- Works with any asset type
- Returns the created asset object

#### Asset Display

**`showAssetsInContentBrowser(asset_paths)`** — Lines 74-84

Opens and focuses Content Browser on specific assets.

```python
# Show multiple assets
showAssetsInContentBrowser([
    '/Game/Materials/MyMaterial',
    '/Game/Meshes/MyMesh'
])
```

#### Asset Management

**`deleteAsset(asset_path)`** — Lines 91-104

Safely deletes an asset with dependency checking.

```python
# Delete an asset
deleteAsset('/Game/Temp/UnusedMaterial')
```

**`saveAsset(asset_path)`** — Lines 106-120

Forces an asset to save to disk.

```python
# Save after modifications
saveAsset('/Game/Materials/ModifiedMaterial')
```

**`getSelectedAssets()`** — Lines 122-131

Returns currently selected assets in Content Browser.

```python
# Get selection
selected = getSelectedAssets()
for asset in selected:
    print(asset.get_path_name())
```

### Import System (Lines 226-345)

The import system is the most complex part of AssetFunctions. It uses Unreal's task-based import system for batch processing.

#### Core Import Functions

**`buildImportTask(filename, destination_path, options=None)`** — Lines 226-256

Creates an import task for a file.

```python
# Build task for FBX file
task = buildImportTask(
    'C:/Assets/character.fbx',
    '/Game/Characters'
)
```

**`executeImportTasks(tasks)`** — Lines 258-268

Executes one or more import tasks.

```python
# Execute multiple imports at once
tasks = [
    buildImportTask('mesh1.fbx', '/Game/Meshes'),
    buildImportTask('mesh2.fbx', '/Game/Meshes'),
    buildImportTask('texture.png', '/Game/Textures')
]
executeImportTasks(tasks)
```

#### Import Options Builders

**`buildStaticMeshImportOptions()`** — Lines 270-291

Configures static mesh import settings.

```python
options = buildStaticMeshImportOptions()
options.auto_generate_collision = True
options.combine_meshes = False
options.import_materials = True
options.import_textures = True

task = buildImportTask('model.fbx', '/Game/Meshes', options)
executeImportTasks([task])
```

**Available Settings:**
- `auto_generate_collision` — Auto collision generation
- `combine_meshes` — Merge all meshes into one
- `generate_lightmap_u_vs` — Create lightmap UVs
- `import_materials` — Import material slots
- `import_textures` — Import texture files

**`buildSkeletalMeshImportOptions()`** — Lines 293-318

Configures skeletal mesh (character) import settings.

```python
options = buildSkeletalMeshImportOptions()
options.import_mesh = True
options.import_animations = False  # Just the mesh, no anims
options.skeleton = existing_skeleton  # Use existing skeleton

task = buildImportTask('character.fbx', '/Game/Characters', options)
executeImportTasks([task])
```

**`buildAnimationImportOptions(skeleton)`** — Lines 320-345

Configures animation import for existing skeleton.

```python
# Must provide skeleton asset
skeleton = unreal.load_asset('/Game/Characters/HeroSkeleton')

options = buildAnimationImportOptions(skeleton)
options.import_mesh = False  # Animation only

task = buildImportTask('walk_anim.fbx', '/Game/Animations', options)
executeImportTasks([task])
```

### Directory Operations

**`getDirectoriesInPath(directory_path)`** — Lines 152-162

Lists subdirectories in a content folder.

```python
# Get all subdirectories
dirs = getDirectoriesInPath('/Game/Characters')
# Returns: ['/Game/Characters/Heroes', '/Game/Characters/Enemies']
```

**`getAssetsInPath(directory_path, recursive=True)`** — Lines 164-176

Lists all assets in a directory.

```python
# Get all materials recursively
materials = getAssetsInPath('/Game/Materials', recursive=True)

# Just top-level
top_materials = getAssetsInPath('/Game/Materials', recursive=False)
```

**`duplicateDirectory(source_path, destination_path)`** — Lines 189-199

Copies entire directory with all assets.

```python
# Duplicate a material library
duplicateDirectory(
    '/Game/Materials/DefaultLibrary',
    '/Game/Materials/ProjectLibrary'
)
```

### Critical Code Sections

**Lines 33-72**: Generic asset creation pattern
**Lines 226-268**: Task-based import system
**Lines 270-345**: Import options configuration

---

## 2. WorldFunctions.py

**File:** [WorldFunctions.py](../UnrealProject/UnrealPythonLibrary/Plugins/UnrealPythonLibraryPlugin/Content/Python/PythonLibraries/WorldFunctions.py)
**Size:** 74 lines
**Purpose:** Scene and actor management

### Key Functions

**`getAllActors(actor_class=None, actor_tag=None)`** — Lines 8-36

Query all actors in the level with optional filters.

```python
# Get all actors
all_actors = getAllActors()

# Get all static mesh actors
meshes = getAllActors(actor_class=unreal.StaticMeshActor)

# Get actors with specific tag
tagged = getAllActors(actor_tag='Collectible')

# Combine filters
enemies = getAllActors(
    actor_class=unreal.Character,
    actor_tag='Enemy'
)
```

**`getSelectedActors()`** — Lines 38-44

Returns currently selected actors in the viewport.

```python
selected = getSelectedActors()
for actor in selected:
    print(actor.get_actor_label())
```

**`selectActors(actors)`** — Lines 46-50

Programmatically selects actors in the viewport.

```python
# Select specific actors
enemies = getAllActors(actor_tag='Enemy')
selectActors(enemies)
```

**`spawnBlueprintActor(blueprint_path, location, rotation)`** — Lines 52-74

Spawns a Blueprint actor in the world.

```python
# Spawn at origin
actor = spawnBlueprintActor(
    '/Game/Blueprints/PickupItem',
    unreal.Vector(0, 0, 0)
)

# Spawn with rotation
actor = spawnBlueprintActor(
    '/Game/Blueprints/Door',
    unreal.Vector(100, 200, 0),
    unreal.Rotator(0, 90, 0)  # Rotated 90 degrees
)
```

**Critical Detail:** This function correctly handles Blueprint class loading using `.generated_class()` — see [WorldFunctions.py:62-64](../UnrealProject/UnrealPythonLibrary/Plugins/UnrealPythonLibraryPlugin/Content/Python/PythonLibraries/WorldFunctions.py).

### Usage Pattern: Scene Population

```python
# Common pattern: spawn multiple actors in a grid
for x in range(10):
    for y in range(10):
        location = unreal.Vector(x * 200, y * 200, 0)
        spawnBlueprintActor('/Game/Props/Tree', location)
```

---

## 3. EditorFunctions.py

**File:** [EditorFunctions.py](../UnrealProject/UnrealPythonLibrary/Plugins/UnrealPythonLibraryPlugin/Content/Python/PythonLibraries/EditorFunctions.py)
**Size:** 45 lines
**Purpose:** Editor state and viewport control

### Key Functions

**`focusViewportOnActor(actor)`** — Lines 8-18

Moves editor camera to focus on an actor.

```python
# Spawn and focus
actor = spawnBlueprintActor('/Game/Blueprints/Vehicle', unreal.Vector(0,0,0))
focusViewportOnActor(actor)
```

**`executeConsoleCommand(command)`** — Lines 20-29

Runs editor console commands.

```python
# Change viewport mode
executeConsoleCommand('viewmode unlit')

# Toggle stats
executeConsoleCommand('stat fps')

# Change rendering features
executeConsoleCommand('r.SetRes 1920x1080w')
```

**`getActiveViewportIndex()`** — Lines 31-35

Returns the currently active viewport (usually 0).

```python
viewport_index = getActiveViewportIndex()
```

**`setViewportLocationAndRotation(location, rotation, viewport_index)`** — Lines 37-45

Directly sets viewport camera position.

```python
# Move camera to specific position
setViewportLocationAndRotation(
    unreal.Vector(1000, 500, 200),
    unreal.Rotator(-30, 45, 0),
    viewport_index=0
)
```

### Usage Pattern: Automated Screenshots

```python
# Position camera and take screenshots
positions = [
    (unreal.Vector(0, 0, 500), unreal.Rotator(-90, 0, 0)),  # Top view
    (unreal.Vector(1000, 0, 100), unreal.Rotator(0, 180, 0)),  # Front
]

for loc, rot in positions:
    setViewportLocationAndRotation(loc, rot, 0)
    executeConsoleCommand('HighResShot 2')  # Take screenshot
```

---

## 4. SequencerFunctions.py

**File:** [SequencerFunctions.py](../UnrealProject/UnrealPythonLibrary/Plugins/UnrealPythonLibraryPlugin/Content/Python/PythonLibraries/SequencerFunctions.py)
**Size:** 46 lines
**Purpose:** Level Sequence and animation management

### Key Functions

**`getOrAddPossessableInSequenceAsset(sequence_asset, actor)`** — Lines 8-27

Adds an actor to a Level Sequence (cinematics).

```python
# Load or create sequence
sequence = unreal.load_asset('/Game/Cinematics/OpeningScene')

# Add actor to sequence
actor = getAllActors(actor_tag='Hero')[0]
possessable = getOrAddPossessableInSequenceAsset(sequence, actor)
```

**`addSkeletalAnimationTrackOnPossessable(sequence_asset, possessable, animation_asset)`** — Lines 29-46

Adds an animation track to an actor in a sequence.

```python
# Load animation
anim = unreal.load_asset('/Game/Animations/WalkCycle')

# Add animation track
addSkeletalAnimationTrackOnPossessable(sequence, possessable, anim)
```

### Usage Pattern: Cinematic Creation

```python
# Complete cinematic setup
sequence = createGenericAsset('/Game/Cinematics/Intro', unreal.LevelSequence)

# Add character
character = getAllActors(actor_tag='MainCharacter')[0]
possessable = getOrAddPossessableInSequenceAsset(sequence, character)

# Add walk animation
walk_anim = unreal.load_asset('/Game/Animations/Walk')
addSkeletalAnimationTrackOnPossessable(sequence, possessable, walk_anim)
```

---

## 5. QtFunctions.py

**File:** [QtFunctions.py](../UnrealProject/UnrealPythonLibrary/Plugins/UnrealPythonLibraryPlugin/Content/Python/PythonLibraries/QtFunctions.py)
**Size:** 46 lines
**Purpose:** Custom UI window management

### Key Function

**`spawnQtWindow(window_class)`** — Lines 8-46

Spawns a custom Qt window integrated with Unreal's event loop.

```python
from QtWindows import QtWindowOne

# Spawn window
window = spawnQtWindow(QtWindowOne.QtWindowOne)
```

### How It Works

The function handles three critical tasks:

1. **Parenting to Unreal** (Lines 15-19)
   ```python
   unreal_window = unreal.parent_external_window_to_slate(window.winId())
   ```

2. **Tick Callback Registration** (Lines 21-30)
   ```python
   def tick_callback(delta_time):
       for win in active_windows:
           if hasattr(win, 'onTick'):
               win.onTick(delta_time)
   ```

3. **Cleanup on Close** (Lines 32-43)
   ```python
   def on_close():
       active_windows.remove(window)
       unreal.unregister_slate_post_tick_callback(tick_handle)
   ```

**See [QtFunctions.py](../UnrealProject/UnrealPythonLibrary/Plugins/UnrealPythonLibraryPlugin/Content/Python/PythonLibraries/QtFunctions.py) for complete implementation.**

**Related:** See [05. UI Integration](05-ui-integration.md) for Qt window examples.

---

## 6. PythonHelpers.py

**File:** [PythonHelpers.py](../UnrealProject/UnrealPythonLibrary/Plugins/UnrealPythonLibraryPlugin/Content/Python/PythonLibraries/PythonHelpers.py)
**Size:** 28 lines
**Purpose:** Utility functions for Unreal objects

### Key Functions

**`cast(object_to_cast, object_class)`** — Lines 8-15

Safe type casting for Unreal objects.

```python
# Cast to specific type
actor = getAllActors()[0]
static_mesh_actor = cast(actor, unreal.StaticMeshActor)

if static_mesh_actor:
    mesh = static_mesh_actor.static_mesh_component
```

**`getAllProperties(uobject)`** — Lines 17-28

Lists all properties of an Unreal object (uses C++ bridge).

```python
# Inspect an actor
actor = getAllActors()[0]
properties = getAllProperties(actor)

for prop in properties:
    print(prop)
# Output: ['RootComponent', 'Tags', 'Layers', 'bHidden', ...]
```

**Note:** This calls [CppLib.GetAllProperties()](../UnrealProject/UnrealPythonLibrary/Plugins/UnrealPythonLibraryPlugin/Source/UnrealPythonLibraryPlugin/Private/CppLib.cpp) for accurate reflection data.

---

## Module Dependencies

```
PythonHelpers  (no dependencies)
    ↑
    │
EditorFunctions  (uses CppLib for viewport control)
    ↑
    │
AssetFunctions  (uses EditorFunctions for asset selection)
    ↑
    │
WorldFunctions  (uses AssetFunctions for Blueprint loading)
    ↑
    │
SequencerFunctions  (uses WorldFunctions for actor queries)
    ↑
    │
QtFunctions  (orchestrates all modules)
```

## Next Steps

Continue to [04. C++ Bridge](04-cpp-bridge.md) to understand the C++ integration layer.

---

**Quick Reference:**

- **Asset Operations**: [AssetFunctions.py](../UnrealProject/UnrealPythonLibrary/Plugins/UnrealPythonLibraryPlugin/Content/Python/PythonLibraries/AssetFunctions.py)
- **World Operations**: [WorldFunctions.py](../UnrealProject/UnrealPythonLibrary/Plugins/UnrealPythonLibraryPlugin/Content/Python/PythonLibraries/WorldFunctions.py)
- **Editor Control**: [EditorFunctions.py](../UnrealProject/UnrealPythonLibrary/Plugins/UnrealPythonLibraryPlugin/Content/Python/PythonLibraries/EditorFunctions.py)
- **Animations**: [SequencerFunctions.py](../UnrealProject/UnrealPythonLibrary/Plugins/UnrealPythonLibraryPlugin/Content/Python/PythonLibraries/SequencerFunctions.py)
- **Custom UI**: [QtFunctions.py](../UnrealProject/UnrealPythonLibrary/Plugins/UnrealPythonLibraryPlugin/Content/Python/PythonLibraries/QtFunctions.py)
- **Utilities**: [PythonHelpers.py](../UnrealProject/UnrealPythonLibrary/Plugins/UnrealPythonLibraryPlugin/Content/Python/PythonLibraries/PythonHelpers.py)
