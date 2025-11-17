# 01. Getting Started

## Project Overview

**UnrealPythonLibrary** is a pipeline-oriented Python function library for Unreal Engine that enables:

- **Procedural Scene Generation**: Create complex scenes using Python with AI assistance (Codex/Co-pilot)
- **Manual Asset Creation**: Support for rigged characters, items, textures, and collision meshes
- **Editor Automation**: Streamline repetitive tasks through Python scripting
- **Custom UI Tools**: Build interactive editor windows using Qt/PySide

This is a fork that extends the original project with enhanced procedural generation capabilities.

## Repository Structure

```
UnrealPythonLibrary/
├── UnrealProject/
│   └── UnrealPythonLibrary/
│       ├── Plugins/
│       │   └── UnrealPythonLibraryPlugin/        # Main plugin
│       │       ├── Content/Python/               # Python scripts
│       │       │   ├── PythonLibraries/          # Core modules
│       │       │   ├── QtWindows/                # UI components
│       │       │   └── AppendPaths.py            # Path setup
│       │       └── Source/                       # C++ code
│       │           └── UnrealPythonLibraryPlugin/
│       │               ├── Public/               # Headers
│       │               └── Private/              # Implementation
│       └── Config/                               # Engine config
├── MyForkFiles/                                  # Fork additions
└── tour/                                         # This guided tour
```

## Key Files to Know

### Entry Point
[**AppendPaths.py**](../UnrealProject/UnrealPythonLibrary/Plugins/UnrealPythonLibraryPlugin/Content/Python/AppendPaths.py)
- Sets up Python import paths
- Your first file to understand for imports

### Core Python Libraries
Located in: `Content/Python/PythonLibraries/`

1. [**AssetFunctions.py**](../UnrealProject/UnrealPythonLibrary/Plugins/UnrealPythonLibraryPlugin/Content/Python/PythonLibraries/AssetFunctions.py) (345 lines)
   - Most comprehensive module
   - Asset creation, deletion, duplication, renaming
   - FBX import/export with options
   - Content browser management

2. [**WorldFunctions.py**](../UnrealProject/UnrealPythonLibrary/Plugins/UnrealPythonLibraryPlugin/Content/Python/PythonLibraries/WorldFunctions.py) (74 lines)
   - Actor spawning and selection
   - Scene queries by class and tag
   - Blueprint actor instantiation

3. [**EditorFunctions.py**](../UnrealProject/UnrealPythonLibrary/Plugins/UnrealPythonLibraryPlugin/Content/Python/PythonLibraries/EditorFunctions.py) (45 lines)
   - Viewport camera control
   - Console command execution
   - Editor state manipulation

4. [**SequencerFunctions.py**](../UnrealProject/UnrealPythonLibrary/Plugins/UnrealPythonLibraryPlugin/Content/Python/PythonLibraries/SequencerFunctions.py) (46 lines)
   - Level sequence creation
   - Animation track management
   - Skeletal mesh animation binding

5. [**QtFunctions.py**](../UnrealProject/UnrealPythonLibrary/Plugins/UnrealPythonLibraryPlugin/Content/Python/PythonLibraries/QtFunctions.py) (46 lines)
   - Qt window spawning and management
   - Event loop integration with Unreal

6. [**PythonHelpers.py**](../UnrealProject/UnrealPythonLibrary/Plugins/UnrealPythonLibraryPlugin/Content/Python/PythonLibraries/PythonHelpers.py) (28 lines)
   - Utility functions
   - Type casting and introspection

### Learning Resources
[**Examples.py**](../UnrealProject/UnrealPythonLibrary/Plugins/UnrealPythonLibraryPlugin/Content/Python/PythonLibraries/Examples.py) (228 lines)
- Comprehensive usage examples for all modules
- Real-world workflow demonstrations
- **Start here** to see the library in action

### C++ Bridge
[**CppLib.h**](../UnrealProject/UnrealPythonLibrary/Plugins/UnrealPythonLibraryPlugin/Source/UnrealPythonLibraryPlugin/Public/CppLib.h) and [**CppLib.cpp**](../UnrealProject/UnrealPythonLibrary/Plugins/UnrealPythonLibraryPlugin/Source/UnrealPythonLibraryPlugin/Private/CppLib.cpp)
- Blueprint Function Library accessible from Python
- Low-level engine operations
- Property introspection and console commands

### UI Examples
[**QtWindowOne.py**](../UnrealProject/UnrealPythonLibrary/Plugins/UnrealPythonLibraryPlugin/Content/Python/QtWindows/QtWindowOne.py)
- Complete Qt window implementation
- Shows real-time interaction with Unreal world
- Time tracking and actor manipulation demo

## Prerequisites

To use this library, you need:

1. **Unreal Engine 4+** with Python Script Plugin enabled
2. **Python 2.7 or 3.x** (depending on your Unreal version)
3. **PySide/Qt** (for UI features)

### Required Unreal Plugins
Ensure these plugins are enabled in [UnrealPythonLibraryPlugin.uplugin](../UnrealProject/UnrealPythonLibrary/Plugins/UnrealPythonLibraryPlugin/UnrealPythonLibraryPlugin.uplugin):
- PythonScriptPlugin
- EditorScriptingUtilities
- SequencerScripting

## How to Use This Library

### 1. Import the Modules

```python
# In any Python script within Unreal
import unreal
from PythonLibraries import AssetFunctions as AF
from PythonLibraries import WorldFunctions as WF
from PythonLibraries import EditorFunctions as EF
```

### 2. Basic Workflow Example

```python
# Create a new asset
material = AF.createGenericAsset('/Game/MyMaterials/NewMaterial', unreal.Material)

# Spawn an actor in the world
blueprint_path = '/Game/Blueprints/MyBlueprint'
actor = WF.spawnBlueprintActor(blueprint_path, unreal.Vector(0, 0, 100))

# Focus viewport on the actor
EF.focusViewportOnActor(actor)
```

### 3. Explore the Examples

The best way to learn is through [Examples.py](../UnrealProject/UnrealPythonLibrary/Plugins/UnrealPythonLibraryPlugin/Content/Python/PythonLibraries/Examples.py), which contains 20+ documented examples covering:
- Asset creation and import
- Scene population with actors
- Animation sequence setup
- Custom UI windows
- Complex pipelines

## Asset Path Format

Unreal uses a specific asset path format:
```
/Game/FolderName/AssetName.AssetName
```

Example:
```python
# Correct
asset_path = '/Game/Characters/Hero.Hero'

# Incorrect
asset_path = '/Game/Characters/Hero'  # Missing .AssetName suffix
```

## Quick Start Checklist

- [ ] Open the Unreal project
- [ ] Enable Python Script Plugin in Editor Preferences
- [ ] Open the Output Log (Window → Developer Tools → Output Log)
- [ ] Open Python console (Window → Developer Tools → Python Console)
- [ ] Try running: `import unreal; print(unreal.EditorAssetLibrary.list_assets('/Game/'))`
- [ ] Read through [Examples.py](../UnrealProject/UnrealPythonLibrary/Plugins/UnrealPythonLibraryPlugin/Content/Python/PythonLibraries/Examples.py)
- [ ] Experiment with simple asset creation

## Next Steps

Continue to [02. Architecture](02-architecture.md) to understand how the library is designed and organized.

---

**External Resources:**
- [Unreal Engine Python API Documentation](https://docs.unrealengine.com/en-US/PythonAPI/)
- [Original Repository](https://github.com/AlexQuevillon/UnrealPythonLibrary)
