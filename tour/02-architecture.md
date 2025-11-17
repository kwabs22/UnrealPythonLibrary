# 02. Architecture

## System Design Overview

UnrealPythonLibrary uses a **modular pipeline architecture** that separates concerns across different layers:

```
┌─────────────────────────────────────────────────┐
│         User Python Scripts                     │
│    (Your procedural generation code)            │
└────────────────┬────────────────────────────────┘
                 │
                 ↓
┌─────────────────────────────────────────────────┐
│         Path Setup Layer                        │
│         AppendPaths.py                          │
└────────────────┬────────────────────────────────┘
                 │
                 ↓
┌─────────────────────────────────────────────────┐
│      Core Python Libraries (Modular)            │
├─────────────────────────────────────────────────┤
│  AssetFunctions      → Asset pipeline           │
│  WorldFunctions      → Scene management         │
│  EditorFunctions     → Editor control           │
│  SequencerFunctions  → Animation system         │
│  QtFunctions         → UI framework             │
│  PythonHelpers       → Utilities                │
└────────────────┬────────────────────────────────┘
                 │
                 ↓
┌─────────────────────────────────────────────────┐
│         Unreal Python API                       │
│    (unreal, unreal_engine modules)              │
└────────────────┬────────────────────────────────┘
                 │
                 ↓
┌─────────────────────────────────────────────────┐
│      C++ Bridge Layer (CppLib)                  │
│    Blueprint Function Library                   │
│    (For operations requiring C++)               │
└────────────────┬────────────────────────────────┘
                 │
                 ↓
┌─────────────────────────────────────────────────┐
│         Unreal Engine Core                      │
│    (C++ Engine, Blueprint System)               │
└─────────────────────────────────────────────────┘
```

## Design Principles

### 1. Separation of Concerns

Each module has a specific responsibility:

| Module | Responsibility | File |
|--------|----------------|------|
| **AssetFunctions** | Asset lifecycle, import/export | [AssetFunctions.py](../UnrealProject/UnrealPythonLibrary/Plugins/UnrealPythonLibraryPlugin/Content/Python/PythonLibraries/AssetFunctions.py) |
| **WorldFunctions** | Actor spawning, scene queries | [WorldFunctions.py](../UnrealProject/UnrealPythonLibrary/Plugins/UnrealPythonLibraryPlugin/Content/Python/PythonLibraries/WorldFunctions.py) |
| **EditorFunctions** | Viewport, console, editor state | [EditorFunctions.py](../UnrealProject/UnrealPythonLibrary/Plugins/UnrealPythonLibraryPlugin/Content/Python/PythonLibraries/EditorFunctions.py) |
| **SequencerFunctions** | Animation, cinematics | [SequencerFunctions.py](../UnrealProject/UnrealPythonLibrary/Plugins/UnrealPythonLibraryPlugin/Content/Python/PythonLibraries/SequencerFunctions.py) |
| **QtFunctions** | Custom UI windows | [QtFunctions.py](../UnrealProject/UnrealPythonLibrary/Plugins/UnrealPythonLibraryPlugin/Content/Python/PythonLibraries/QtFunctions.py) |
| **PythonHelpers** | Type casting, introspection | [PythonHelpers.py](../UnrealProject/UnrealPythonLibrary/Plugins/UnrealPythonLibraryPlugin/Content/Python/PythonLibraries/PythonHelpers.py) |
| **CppLib** | Low-level engine access | [CppLib.cpp](../UnrealProject/UnrealPythonLibrary/Plugins/UnrealPythonLibraryPlugin/Source/UnrealPythonLibraryPlugin/Private/CppLib.cpp) |

### 2. Python-First Approach

**Philosophy:** Keep most logic in Python for rapid iteration and AI-assisted development.

- **Python** (812 lines): High-level workflows, asset pipelines, UI logic
- **C++** (minimal): Only for operations requiring low-level engine access

**Why Python-First?**
- Faster prototyping and iteration
- Better support for AI coding assistants (Codex, Co-pilot)
- No recompilation needed
- Easier debugging with Unreal's Python console

### 3. Modular Import System

[**AppendPaths.py**](../UnrealProject/UnrealPythonLibrary/Plugins/UnrealPythonLibraryPlugin/Content/Python/AppendPaths.py) sets up clean imports:

```python
# AppendPaths.py adds paths to sys.path
import sys
import os

# Add PythonLibraries directory
plugin_path = os.path.dirname(__file__)
sys.path.append(os.path.join(plugin_path, 'PythonLibraries'))
sys.path.append(os.path.join(plugin_path, 'QtWindows'))
```

This allows clean imports:
```python
from PythonLibraries import AssetFunctions as AF
```

Instead of complex path manipulation in every script.

### 4. Event-Driven Architecture

**Qt UI Integration** via [QtFunctions.py](../UnrealProject/UnrealPythonLibrary/Plugins/UnrealPythonLibraryPlugin/Content/Python/PythonLibraries/QtFunctions.py):

```python
# Register callback on Unreal's editor tick
def tick_callback(delta_time):
    # Update Qt windows
    for window in active_windows:
        window.onTick(delta_time)

# Integrate with Unreal's Slate tick system
unreal.register_slate_post_tick_callback(tick_callback)
```

This enables **real-time UI updates** synchronized with the editor.

## Key Architectural Patterns

### Pattern 1: Factory Pattern for Assets

[AssetFunctions.py:33-72](../UnrealProject/UnrealPythonLibrary/Plugins/UnrealPythonLibraryPlugin/Content/Python/PythonLibraries/AssetFunctions.py) implements a generic asset factory:

```python
def createGenericAsset(asset_path='', asset_class=None, unique_name=True):
    """
    Creates any type of Unreal asset using a factory pattern.

    Args:
        asset_path: '/Game/Folder/AssetName'
        asset_class: unreal.Material, unreal.StaticMesh, etc.
        unique_name: Auto-append number if name exists

    Returns:
        Created asset object
    """
    # Extract directory and name
    asset_path, asset_name = asset_path.rsplit('/', 1)

    # Get appropriate factory for asset class
    factory = unreal.AssetToolsHelpers.get_asset_tools().find_factory(asset_class)

    # Create asset
    asset = unreal.AssetToolsHelpers.get_asset_tools().create_asset(
        asset_name, asset_path, asset_class, factory
    )

    return asset
```

**Benefits:**
- Single function creates any asset type
- Type-safe with Python type hints
- Automatic name conflict resolution

### Pattern 2: Task-Based Import System

[AssetFunctions.py:226-345](../UnrealProject/UnrealPythonLibrary/Plugins/UnrealPythonLibraryPlugin/Content/Python/PythonLibraries/AssetFunctions.py) uses Unreal's task system:

```python
# 1. Build import task
task = buildImportTask(filename, destination_path)

# 2. Configure options
options = buildStaticMeshImportOptions()
options.auto_generate_collision = True
options.import_materials = True
task.options = options

# 3. Execute tasks (supports batch import)
executeImportTasks([task])
```

**Benefits:**
- Batch processing multiple imports
- Consistent option configuration
- Undo/redo support via Unreal's transaction system

### Pattern 3: Blueprint Class Loading

[WorldFunctions.py:52-73](../UnrealProject/UnrealPythonLibrary/Plugins/UnrealPythonLibraryPlugin/Content/Python/PythonLibraries/WorldFunctions.py) handles Blueprint classes correctly:

```python
def spawnBlueprintActor(blueprint_path, location=unreal.Vector(0,0,0)):
    """
    Spawns a Blueprint actor with proper class loading.

    Blueprint assets reference the _C (compiled) class.
    """
    # Load the Blueprint asset
    blueprint_asset = unreal.EditorAssetLibrary.load_asset(blueprint_path)

    # Get the generated class (Blueprint _C class)
    blueprint_class = blueprint_asset.generated_class()

    # Spawn actor from class
    actor = unreal.EditorLevelLibrary.spawn_actor_from_class(
        blueprint_class, location
    )

    return actor
```

**Critical Detail:** Blueprints require `.generated_class()` to get the spawnable class.

### Pattern 4: C++ Bridge for Property Introspection

[CppLib.cpp:28-67](../UnrealProject/UnrealPythonLibrary/Plugins/UnrealPythonLibraryPlugin/Source/UnrealPythonLibraryPlugin/Private/CppLib.cpp) provides reflection:

```cpp
TArray<FString> UCppLib::GetAllProperties(UObject* Object)
{
    TArray<FString> PropertyNames;

    if (!Object) return PropertyNames;

    // Iterate through all properties via reflection
    for (TFieldIterator<FProperty> PropIt(Object->GetClass()); PropIt; ++PropIt)
    {
        FProperty* Property = *PropIt;
        PropertyNames.Add(Property->GetName());
    }

    return PropertyNames;
}
```

**Why C++?** Python's `dir()` shows inherited properties; this gives **exact class properties**.

## Data Flow Example

### Example: Importing an FBX Asset

```
1. User Script
   └─> AF.importAsset(fbx_path, '/Game/Meshes')

2. AssetFunctions.py
   └─> buildImportTask(fbx_path, dest)
   └─> buildStaticMeshImportOptions()
   └─> executeImportTasks([task])

3. Unreal Python API
   └─> unreal.AssetTools.import_asset_tasks([task])

4. Unreal Engine Core (C++)
   └─> FAssetToolsModule::ImportAssetTasks()
   └─> FbxImporter loads file
   └─> StaticMesh asset created

5. Result
   └─> Returns StaticMesh object to Python
```

## Plugin Structure

### File Organization

```
UnrealPythonLibraryPlugin/
├── UnrealPythonLibraryPlugin.uplugin    # Plugin manifest
├── Content/
│   └── Python/                           # Python code
│       ├── AppendPaths.py               # Path setup
│       ├── PythonLibraries/             # Core modules
│       │   ├── AssetFunctions.py
│       │   ├── WorldFunctions.py
│       │   ├── EditorFunctions.py
│       │   ├── SequencerFunctions.py
│       │   ├── QtFunctions.py
│       │   ├── PythonHelpers.py
│       │   └── Examples.py
│       └── QtWindows/                    # UI components
│           ├── QtWindowOne.py
│           ├── QtWindowTwo.py
│           └── QtWindowThree.py
└── Source/
    └── UnrealPythonLibraryPlugin/
        ├── UnrealPythonLibraryPlugin.Build.cs    # Build config
        ├── Public/
        │   ├── UnrealPythonLibraryPlugin.h
        │   └── CppLib.h                          # C++ API header
        └── Private/
            ├── UnrealPythonLibraryPlugin.cpp
            └── CppLib.cpp                        # C++ implementation
```

### Plugin Dependencies

Defined in [UnrealPythonLibraryPlugin.uplugin](../UnrealProject/UnrealPythonLibrary/Plugins/UnrealPythonLibraryPlugin/UnrealPythonLibraryPlugin.uplugin):

```json
{
  "Modules": [
    {
      "Name": "UnrealPythonLibraryPlugin",
      "Type": "Editor",
      "LoadingPhase": "Default"
    }
  ],
  "Plugins": [
    {"Name": "PythonScriptPlugin", "Enabled": true},
    {"Name": "EditorScriptingUtilities", "Enabled": true},
    {"Name": "SequencerScripting", "Enabled": true}
  ]
}
```

## Discoverable API Design

Every function includes comprehensive documentation:

```python
def createGenericAsset(asset_path='', asset_class=None, unique_name=True):
    """
    Creates a new asset in the Content Browser.

    Args:
        asset_path (str): Full asset path like '/Game/Folder/AssetName'
        asset_class (UClass): Asset type (unreal.Material, etc.)
        unique_name (bool): Auto-append number if name exists

    Returns:
        UObject: The created asset

    Example:
        material = createGenericAsset('/Game/Materials/MyMat', unreal.Material)

    Links:
        https://docs.unrealengine.com/PythonAPI/class/AssetTools.html
    """
```

**Benefits:**
- Self-documenting API
- IDE autocomplete support
- Links to official Unreal documentation

## Next Steps

Now that you understand the architecture, continue to [03. Core Modules](03-core-modules.md) to dive deep into each Python library.

---

**Key Takeaways:**
1. Modular design with clear separation of concerns
2. Python-first for rapid iteration
3. C++ bridge only for low-level operations
4. Event-driven UI integration
5. Comprehensive documentation and examples
