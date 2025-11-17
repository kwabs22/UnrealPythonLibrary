# UnrealPythonLibrary Guided Tour

Welcome to the UnrealPythonLibrary guided tour! This repository provides a pipeline-oriented Python function library for Unreal Engine, focusing on procedural scene generation and editor automation.

## What You'll Learn

This tour will guide you through:
- The purpose and architecture of this library
- Core Python modules for asset and world manipulation
- C++ bridge layer for engine integration
- Qt UI integration for custom editor tools
- Practical examples and workflows

## Quick Navigation

| Section | Description |
|---------|-------------|
| [01. Getting Started](01-getting-started.md) | Project overview and setup |
| [02. Architecture](02-architecture.md) | System design and organization |
| [03. Core Modules](03-core-modules.md) | Python libraries for assets, world, and editor |
| [04. C++ Bridge](04-cpp-bridge.md) | C++ integration layer |
| [05. UI Integration](05-ui-integration.md) | Qt/PySide custom windows |
| [06. Examples](06-examples.md) | Practical workflows and patterns |

## Repository at a Glance

**Purpose:** Automation framework for Unreal Engine procedural content generation using Python

**Key Features:**
- Asset pipeline automation (create, import, manage)
- World and actor manipulation
- Editor viewport control
- Animation sequencer integration
- Custom Qt UI tools

**Technology Stack:**
- Unreal Engine 4+ with Python Script Plugin
- Python 2.7/3.x
- C++ (Unreal Engine API)
- Qt/PySide for UI

## Quick Links to Important Files

### Python Core Libraries
- [AssetFunctions.py](../UnrealProject/UnrealPythonLibrary/Plugins/UnrealPythonLibraryPlugin/Content/Python/PythonLibraries/AssetFunctions.py) - Asset pipeline (345 lines)
- [WorldFunctions.py](../UnrealProject/UnrealPythonLibrary/Plugins/UnrealPythonLibraryPlugin/Content/Python/PythonLibraries/WorldFunctions.py) - Actor and world management (74 lines)
- [EditorFunctions.py](../UnrealProject/UnrealPythonLibrary/Plugins/UnrealPythonLibraryPlugin/Content/Python/PythonLibraries/EditorFunctions.py) - Editor control (45 lines)
- [Examples.py](../UnrealProject/UnrealPythonLibrary/Plugins/UnrealPythonLibraryPlugin/Content/Python/PythonLibraries/Examples.py) - Comprehensive examples (228 lines)

### C++ Bridge Layer
- [CppLib.h](../UnrealProject/UnrealPythonLibrary/Plugins/UnrealPythonLibraryPlugin/Source/UnrealPythonLibraryPlugin/Public/CppLib.h) - C++ header
- [CppLib.cpp](../UnrealProject/UnrealPythonLibrary/Plugins/UnrealPythonLibraryPlugin/Source/UnrealPythonLibraryPlugin/Private/CppLib.cpp) - C++ implementation

### UI Components
- [QtWindowOne.py](../UnrealProject/UnrealPythonLibrary/Plugins/UnrealPythonLibraryPlugin/Content/Python/QtWindows/QtWindowOne.py) - Qt window example

## Start the Tour

Begin with [01. Getting Started](01-getting-started.md) to learn about the project's purpose and how to set it up.

---

**Note:** This is a fork that extends the original project with procedural scene generation capabilities. Original repository: https://github.com/AlexQuevillon/UnrealPythonLibrary
