# 06. Examples and Workflows

This guide walks through practical examples and complete workflows using the UnrealPythonLibrary.

**Complete Reference:** [Examples.py](../UnrealProject/UnrealPythonLibrary/Plugins/UnrealPythonLibraryPlugin/Content/Python/PythonLibraries/Examples.py) (228 lines)

## Quick Start Examples

### Import the Libraries

```python
import unreal
from PythonLibraries import AssetFunctions as AF
from PythonLibraries import WorldFunctions as WF
from PythonLibraries import EditorFunctions as EF
from PythonLibraries import SequencerFunctions as SF
from PythonLibraries import QtFunctions as QF
from PythonLibraries import PythonHelpers as PH
```

## Asset Management

### Creating Assets

**Example:** [Examples.py:134-145](../UnrealProject/UnrealPythonLibrary/Plugins/UnrealPythonLibraryPlugin/Content/Python/PythonLibraries/Examples.py)

```python
# Create various asset types
material = AF.createGenericAsset('/Game/Materials/NewMaterial', unreal.Material)
level_sequence = AF.createGenericAsset('/Game/Cinematics/NewSequence', unreal.LevelSequence)
particle_system = AF.createGenericAsset('/Game/VFX/NewParticle', unreal.ParticleSystem)
data_table = AF.createGenericAsset('/Game/Data/NewTable', unreal.DataTable)

# Unique names automatically appended if asset exists
material_copy = AF.createGenericAsset('/Game/Materials/NewMaterial', unreal.Material)
# Creates: NewMaterial_0
```

### Directory Operations

**Example:** [Examples.py:18-36](../UnrealProject/UnrealPythonLibrary/Plugins/UnrealPythonLibraryPlugin/Content/Python/PythonLibraries/Examples.py)

```python
# Create directory
AF.createDirectory('/Game/MyProject/Characters')

# Duplicate entire directory
AF.duplicateDirectory(
    '/Game/MyProject/Characters',
    '/Game/MyProject/Characters_Backup'
)

# Rename directory
AF.renameDirectory(
    '/Game/MyProject/Characters',
    '/Game/MyProject/Heroes'
)

# Check if exists
if AF.directoryExist('/Game/MyProject/Heroes'):
    print('Directory exists')

# Delete directory
AF.deleteDirectory('/Game/MyProject/Temp')
```

### Asset Operations

**Example:** [Examples.py:38-64](../UnrealProject/UnrealPythonLibrary/Plugins/UnrealPythonLibraryPlugin/Content/Python/PythonLibraries/Examples.py)

```python
# Duplicate asset
AF.duplicateAsset(
    '/Game/Materials/Master',
    '/Game/Materials/Master_Copy'
)

# Rename asset
AF.renameAsset(
    '/Game/Materials/Master_Copy',
    '/Game/Materials/Master_Variant'
)

# Check if asset exists
if AF.assetExist('/Game/Materials/Master_Variant'):
    print('Asset exists')

# Save asset
AF.saveAsset('/Game/Materials/Master_Variant')

# Delete asset
AF.deleteAsset('/Game/Materials/Temp')
```

### Showing and Opening Assets

**Example:** [Examples.py:10-16](../UnrealProject/UnrealPythonLibrary/Plugins/UnrealPythonLibraryPlugin/Content/Python/PythonLibraries/Examples.py)

```python
# Show assets in Content Browser
AF.showAssetsInContentBrowser([
    '/Game/Textures/MyTexture',
    '/Game/Materials/MyMaterial',
    '/Game/Meshes/MyMesh'
])

# Open assets in their editors
AF.openAssets([
    '/Game/Textures/MyTexture',
    '/Game/Materials/MyMaterial'
])
```

### Asset Selection

**Example:** [Examples.py:155-167](../UnrealProject/UnrealPythonLibrary/Plugins/UnrealPythonLibraryPlugin/Content/Python/PythonLibraries/Examples.py)

```python
# Get currently selected assets
selected = AF.getSelectedAssets()
for asset in selected:
    print(asset.get_path_name())

# Programmatically select assets
AF.setSelectedAssets([
    '/Game/Textures/Texture1',
    '/Game/Materials/Material1',
    '/Game/Meshes/Mesh1'
])

# Folder selection
selected_folders = AF.getSelectedFolders()
print(selected_folders)

# Select folders
AF.setSelectedFolders([
    '/Game/Textures',
    '/Game/Materials'
])
```

### Folder Colors for Organization

**Example:** [Examples.py:176-204](../UnrealProject/UnrealPythonLibrary/Plugins/UnrealPythonLibraryPlugin/Content/Python/PythonLibraries/Examples.py)

```python
# Color-code folders
AF.setDirectoryColor('/Game/Characters', unreal.LinearColor(1, 0, 0, 1))  # Red
AF.setDirectoryColor('/Game/Environment', unreal.LinearColor(0, 1, 0, 1))  # Green
AF.setDirectoryColor('/Game/VFX', unreal.LinearColor(0, 0, 1, 1))  # Blue

# Create gradient of colored folders (visual organization)
base_path = '/Game/Levels/'
for level_num in range(100):
    # Calculate gradient color
    progress = level_num / 100.0
    r = 1.0 - progress
    g = progress
    b = 0.0

    color = unreal.LinearColor(r, g, b, 1)
    path = f'{base_path}Level_{level_num:03d}'

    AF.setDirectoryColor(path, color)
    AF.createDirectory(path)
```

## Importing Assets

### Batch Import with Options

**Example:** [Examples.py:70-78](../UnrealProject/UnrealPythonLibrary/Plugins/UnrealPythonLibraryPlugin/Content/Python/PythonLibraries/Examples.py)

```python
# Build import tasks for different asset types
texture_task = AF.buildImportTask(
    'C:/Assets/Textures/Albedo.TGA',
    '/Game/Textures'
)

sound_task = AF.buildImportTask(
    'C:/Assets/Audio/Footstep.WAV',
    '/Game/Sounds'
)

# Static mesh with options
static_mesh_options = AF.buildStaticMeshImportOptions()
static_mesh_options.auto_generate_collision = True
static_mesh_options.combine_meshes = False

static_mesh_task = AF.buildImportTask(
    'C:/Assets/Meshes/Building.FBX',
    '/Game/Meshes',
    static_mesh_options
)

# Skeletal mesh with options
skeletal_mesh_options = AF.buildSkeletalMeshImportOptions()
skeletal_mesh_options.import_mesh = True
skeletal_mesh_options.import_animations = False

skeletal_mesh_task = AF.buildImportTask(
    'C:/Assets/Characters/Hero.FBX',
    '/Game/Characters',
    skeletal_mesh_options
)

# Execute all imports
AF.executeImportTasks([
    texture_task,
    sound_task,
    static_mesh_task,
    skeletal_mesh_task
])

# Import animation separately (needs existing skeleton)
animation_options = AF.buildAnimationImportOptions('/Game/Characters/Hero_Skeleton')
animation_task = AF.buildImportTask(
    'C:/Assets/Animations/Walk.FBX',
    '/Game/Animations',
    animation_options
)
AF.executeImportTasks([animation_task])
```

### Complete Import Pipeline

```python
def import_character_with_animations(fbx_folder, game_path):
    """Complete pipeline for importing character with multiple animations"""

    # 1. Import skeletal mesh first
    skeletal_options = AF.buildSkeletalMeshImportOptions()
    skeletal_options.import_mesh = True
    skeletal_options.import_animations = False  # Separate animations

    character_task = AF.buildImportTask(
        f'{fbx_folder}/Character.fbx',
        f'{game_path}/Mesh',
        skeletal_options
    )
    AF.executeImportTasks([character_task])

    # 2. Get the created skeleton
    skeleton_path = f'{game_path}/Mesh/Character_Skeleton'

    # 3. Import all animations
    animation_files = ['Idle', 'Walk', 'Run', 'Jump', 'Attack']
    animation_tasks = []

    for anim_name in animation_files:
        anim_options = AF.buildAnimationImportOptions(skeleton_path)
        task = AF.buildImportTask(
            f'{fbx_folder}/Animations/{anim_name}.fbx',
            f'{game_path}/Animations',
            anim_options
        )
        animation_tasks.append(task)

    AF.executeImportTasks(animation_tasks)

# Use it
import_character_with_animations(
    'C:/GameAssets/Hero',
    '/Game/Characters/Hero'
)
```

## World and Actor Management

### Querying Actors

**Example:** [Examples.py:110-122](../UnrealProject/UnrealPythonLibrary/Plugins/UnrealPythonLibraryPlugin/Content/Python/PythonLibraries/Examples.py)

```python
# Get all actors
all_actors = WF.getAllActors()

# Get actors by class
static_meshes = WF.getAllActors(actor_class=unreal.StaticMeshActor)
lights = WF.getAllActors(actor_class=unreal.Light)

# Get actors by tag
collectibles = WF.getAllActors(actor_tag='Collectible')

# Combine filters
enemy_meshes = WF.getAllActors(
    actor_class=unreal.StaticMeshActor,
    actor_tag='Enemy'
)
```

### Spawning Blueprint Actors

**Example:** [Examples.py:80-86](../UnrealProject/UnrealPythonLibrary/Plugins/UnrealPythonLibraryPlugin/Content/Python/PythonLibraries/Examples.py)

```python
# Spawn Blueprint actor with full configuration
actor = WF.spawnBlueprintActor(
    '/Game/Blueprints/Pickup',
    location=unreal.Vector(1000.0, 400.0, 0.0),
    rotation=unreal.Rotator(0.0, 90.0, 0.0),
    scale=unreal.Vector(2.0, 2.0, 2.0),
    properties={
        'tags': ['Collectible', 'HealthPack'],
        'hidden': False
    }
)

# Focus viewport on spawned actor
EF.focusViewportOnActor(actor)
```

### Actor Selection

**Example:** [Examples.py:116-124](../UnrealProject/UnrealPythonLibrary/Plugins/UnrealPythonLibraryPlugin/Content/Python/PythonLibraries/Examples.py)

```python
# Get selected actors
selected = WF.getSelectedActors()
for actor in selected:
    print(actor.get_actor_label())

# Select every other actor
all_actors = WF.getAllActors()
actors_to_select = []
for i, actor in enumerate(all_actors):
    if i % 2 == 0:
        actors_to_select.append(actor)

WF.selectActors(actors_to_select)

# Clear selection
WF.selectActors([])
```

## Editor Control

### Viewport Manipulation

**Example:** [Examples.py:220-228](../UnrealProject/UnrealPythonLibrary/Plugins/UnrealPythonLibraryPlugin/Content/Python/PythonLibraries/Examples.py)

```python
# Set viewport camera position
viewport_index = EF.getActiveViewportIndex()
EF.setViewportLocationAndRotation(
    unreal.Vector(0, 0, 1000),
    unreal.Rotator(-90, 0, 0),  # Top-down view
    viewport_index
)

# Focus on actor
actors = WF.getAllActors(actor_tag='MainCharacter')
if actors:
    EF.focusViewportOnActor(actors[0])
```

### Console Commands

**Example:** [Examples.py:206-209](../UnrealProject/UnrealPythonLibrary/Plugins/UnrealPythonLibraryPlugin/Content/Python/PythonLibraries/Examples.py)

```python
# Execute console commands
commands = [
    'r.ScreenPercentage 100',  # Set resolution scale
    'r.Color.Max 6',           # HDR intensity
    'stat fps',                # Show FPS counter
    'stat unit',               # Show frame timing
    'viewmode lit',            # Set lit view mode
    'viewmode unlit',          # Set unlit view mode
]

for cmd in commands:
    EF.executeConsoleCommand(cmd)
```

## Complete Workflows

### Workflow 1: Procedural Scene Generation

```python
def generate_forest(blueprint_path, grid_size=10, spacing=500):
    """Generate a grid of trees with randomization"""
    import random

    print(f'Generating {grid_size}x{grid_size} forest...')

    # Create directory for organization
    AF.createDirectory('/Game/ProceduralScenes/Forest')

    # Spawn trees in grid
    actors = []
    for x in range(grid_size):
        for y in range(grid_size):
            # Calculate position with random offset
            location = unreal.Vector(
                x * spacing + random.uniform(-50, 50),
                y * spacing + random.uniform(-50, 50),
                0
            )

            # Random rotation
            rotation = unreal.Rotator(
                0,
                random.uniform(0, 360),
                0
            )

            # Random scale
            scale_factor = random.uniform(0.8, 1.2)
            scale = unreal.Vector(scale_factor, scale_factor, scale_factor)

            # Spawn tree
            actor = WF.spawnBlueprintActor(
                blueprint_path,
                location,
                rotation,
                scale,
                {'tags': ['Tree', 'Procedural']}
            )
            actors.append(actor)

    # Select all spawned actors
    WF.selectActors(actors)

    # Focus viewport on center
    center_location = unreal.Vector(
        (grid_size * spacing) / 2,
        (grid_size * spacing) / 2,
        500
    )
    EF.setViewportLocationAndRotation(
        center_location,
        unreal.Rotator(-45, 180, 0),
        0
    )

    print(f'Spawned {len(actors)} trees')

# Use it
generate_forest('/Game/Blueprints/Tree_Oak', grid_size=20, spacing=400)
```

### Workflow 2: Asset Organization and Cleanup

```python
def organize_and_cleanup_assets():
    """Organize assets into proper folders and clean up temp files"""

    # Create organized structure
    folders = [
        '/Game/Art/Textures',
        '/Game/Art/Materials',
        '/Game/Art/Meshes',
        '/Game/Audio/Music',
        '/Game/Audio/SFX',
        '/Game/Blueprints/Characters',
        '/Game/Blueprints/Items',
    ]

    for folder in folders:
        AF.createDirectory(folder)

    # Color-code by category
    AF.setDirectoryColor('/Game/Art', unreal.LinearColor(1, 0.5, 0, 1))  # Orange
    AF.setDirectoryColor('/Game/Audio', unreal.LinearColor(0, 1, 1, 1))  # Cyan
    AF.setDirectoryColor('/Game/Blueprints', unreal.LinearColor(0.5, 0, 1, 1))  # Purple

    # Delete temp assets
    temp_assets = AF.getAssetsInPath('/Game/Temp', recursive=True)
    for asset in temp_assets:
        AF.deleteAsset(asset.get_path_name())

    # Save all remaining assets
    AF.saveDirectory('/Game/', recursive=True)

    print('Organization complete!')

organize_and_cleanup_assets()
```

### Workflow 3: Screenshot All Actors

```python
def screenshot_all_actors(output_folder='C:/Screenshots'):
    """Take screenshots of all actors from multiple angles"""
    import os

    actors = WF.getAllActors(actor_class=unreal.StaticMeshActor)

    camera_angles = [
        (unreal.Vector(500, 0, 200), unreal.Rotator(-20, 180, 0)),    # Front
        (unreal.Vector(-500, 0, 200), unreal.Rotator(-20, 0, 0)),     # Back
        (unreal.Vector(0, 500, 200), unreal.Rotator(-20, 270, 0)),    # Left
        (unreal.Vector(0, -500, 200), unreal.Rotator(-20, 90, 0)),    # Right
        (unreal.Vector(0, 0, 1000), unreal.Rotator(-90, 0, 0)),       # Top
    ]

    angle_names = ['front', 'back', 'left', 'right', 'top']

    for actor in actors:
        actor_name = actor.get_actor_label()
        actor_location = actor.get_actor_location()

        # Focus on actor
        WF.selectActors([actor])
        EF.focusViewportOnActor(actor)

        # Take screenshots from each angle
        for i, (offset, rotation) in enumerate(camera_angles):
            camera_location = actor_location + offset
            EF.setViewportLocationAndRotation(camera_location, rotation, 0)

            # Take high-res screenshot
            filename = f'{actor_name}_{angle_names[i]}'
            EF.executeConsoleCommand(f'HighResShot 2 filename={filename}')

    print(f'Screenshots saved for {len(actors)} actors')

screenshot_all_actors()
```

### Workflow 4: Progress Dialog for Long Operations

**Example:** [Examples.py:88-97](../UnrealProject/UnrealPythonLibrary/Plugins/UnrealPythonLibraryPlugin/Content/Python/PythonLibraries/Examples.py)

```python
def process_many_assets_with_progress():
    """Show progress dialog for slow operations"""

    assets = AF.getAssetsInPath('/Game/', recursive=True)
    total = len(assets)

    # Create progress dialog
    with unreal.ScopedSlowTask(total, 'Processing assets...') as slow_task:
        slow_task.make_dialog(True)  # Show dialog

        for i, asset in enumerate(assets):
            # Check if user cancelled
            if slow_task.should_cancel():
                print('User cancelled')
                break

            # Update progress
            slow_task.enter_progress_frame(
                1,
                f'Processing {i+1}/{total}: {asset.get_name()}'
            )

            # Do work
            AF.saveAsset(asset.get_path_name())

    print('Processing complete!')

process_many_assets_with_progress()
```

## Object Introspection

**Example:** [Examples.py:211-218](../UnrealProject/UnrealPythonLibrary/Plugins/UnrealPythonLibraryPlugin/Content/Python/PythonLibraries/Examples.py)

```python
# Get all properties of an object
actor = WF.getAllActors()[0]
properties = PH.getAllProperties(actor)

for prop in properties:
    try:
        value = actor.get_editor_property(prop)
        print(f'{prop:.<50} {value}')
    except:
        print(f'{prop:.<50} (unable to read)')

# Type casting
obj = unreal.load_asset('/Game/Textures/MyTexture')
if PH.cast(obj, unreal.Texture2D):
    print('Object is a Texture2D')
    # Now safe to call Texture2D methods
```

## UI Window Example

**Example:** [Examples.py:106-108](../UnrealProject/UnrealPythonLibrary/Plugins/UnrealPythonLibraryPlugin/Content/Python/PythonLibraries/Examples.py)

```python
# Spawn custom Qt window
from QtWindows import QtWindowOne
window = QF.spawnQtWindow(QtWindowOne.QtWindowOne)

# Window will:
# - Show real-time timer
# - Allow selecting random actor
# - Animate selected actor up/down
# - Update every frame
```

## Best Practices from Examples

### 1. Batch Operations

```python
# Bad: One at a time
for asset_path in asset_paths:
    AF.saveAsset(asset_path)

# Good: Batch with progress
AF.saveDirectory('/Game/MyAssets', recursive=True)
```

### 2. Error Handling

```python
# Always check if operations succeeded
if AF.createDirectory('/Game/NewFolder'):
    print('Success')
else:
    print('Failed - folder may already exist')
```

### 3. Asset Path Validation

```python
# Check before operations
if AF.assetExist('/Game/Materials/Master'):
    AF.duplicateAsset('/Game/Materials/Master', '/Game/Materials/Copy')
else:
    print('Source asset does not exist')
```

### 4. Organize with Tags

```python
# Tag spawned actors for easy querying later
WF.spawnBlueprintActor(
    blueprint_path,
    location,
    properties={'tags': ['Procedural', 'Tree', 'Forest_01']}
)

# Later, find all trees
trees = WF.getAllActors(actor_tag='Tree')
```

## Complete Example Reference

All examples are documented in [Examples.py](../UnrealProject/UnrealPythonLibrary/Plugins/UnrealPythonLibraryPlugin/Content/Python/PythonLibraries/Examples.py):

- **Lines 10-16**: Content Browser operations
- **Lines 18-68**: Directory and asset management
- **Lines 70-78**: Import pipeline
- **Lines 80-86**: Actor spawning
- **Lines 88-97**: Progress dialogs
- **Lines 106-108**: Qt windows
- **Lines 110-132**: Actor queries and selection
- **Lines 134-145**: Generic asset creation
- **Lines 155-174**: Asset and folder selection (C++)
- **Lines 176-204**: Folder color coding
- **Lines 206-209**: Console commands
- **Lines 211-218**: Property introspection
- **Lines 220-228**: Viewport control

---

**Congratulations!** You've completed the UnrealPythonLibrary guided tour.

## Next Steps

- Experiment with the examples in [Examples.py](../UnrealProject/UnrealPythonLibrary/Plugins/UnrealPythonLibraryPlugin/Content/Python/PythonLibraries/Examples.py)
- Create your own procedural generation scripts
- Build custom Qt windows for your workflow
- Explore the [Unreal Engine Python API](https://docs.unrealengine.com/en-US/PythonAPI/)

---

**Key Takeaways:**
1. Use batch operations for efficiency
2. Always show progress for long operations
3. Organize assets with folders and tags
4. Leverage Qt windows for interactive tools
5. Check [Examples.py](../UnrealProject/UnrealPythonLibrary/Plugins/UnrealPythonLibraryPlugin/Content/Python/PythonLibraries/Examples.py) for comprehensive patterns
