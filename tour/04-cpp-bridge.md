# 04. C++ Bridge Layer

The C++ bridge provides low-level engine access for operations that are difficult or impossible in Python.

## Overview

**Files:**
- [CppLib.h](../UnrealProject/UnrealPythonLibrary/Plugins/UnrealPythonLibraryPlugin/Source/UnrealPythonLibraryPlugin/Public/CppLib.h) — Header declarations
- [CppLib.cpp](../UnrealProject/UnrealPythonLibrary/Plugins/UnrealPythonLibraryPlugin/Source/UnrealPythonLibraryPlugin/Private/CppLib.cpp) — Implementation

**Pattern:** Blueprint Function Library (callable from Python and Blueprints)

```cpp
UCLASS()
class UCppLib : public UBlueprintFunctionLibrary
{
    GENERATED_BODY()

public:
    UFUNCTION(BlueprintCallable, Category = "Python Library")
    static TArray<FString> GetAllProperties(UObject* Object);

    // ... more functions
};
```

## Why C++?

Some operations require C++ because:

1. **Performance** — Critical path operations
2. **Engine Access** — Private/protected members
3. **Reflection** — Property introspection not exposed to Python
4. **Editor Integration** — Direct Slate UI manipulation

## Available Functions

### 1. Property Introspection

**`GetAllProperties(UObject* Object)`**

**Implementation:** [CppLib.cpp:28-67](../UnrealProject/UnrealPythonLibrary/Plugins/UnrealPythonLibraryPlugin/Source/UnrealPythonLibraryPlugin/Private/CppLib.cpp)

Returns exact properties of an object's class using C++ reflection.

```cpp
TArray<FString> UCppLib::GetAllProperties(UObject* Object)
{
    TArray<FString> PropertyNames;

    if (!Object)
    {
        UE_LOG(LogTemp, Warning, TEXT("GetAllProperties: Object is null"));
        return PropertyNames;
    }

    // Iterate through all properties using Unreal's reflection system
    for (TFieldIterator<FProperty> PropIt(Object->GetClass()); PropIt; ++PropIt)
    {
        FProperty* Property = *PropIt;
        FString PropertyName = Property->GetName();
        PropertyNames.Add(PropertyName);
    }

    return PropertyNames;
}
```

**Python Usage:**
```python
from PythonLibraries import PythonHelpers as PH

actor = getAllActors()[0]
properties = PH.getAllProperties(actor)  # Calls C++ via CppLib

for prop in properties:
    print(prop)
```

**Why C++?** Python's `dir()` includes inherited properties and methods. This gives **exact class-level properties**.

---

### 2. Console Commands

**`ExecuteConsoleCommand(FString Command)`**

**Implementation:** [CppLib.cpp:69-87](../UnrealProject/UnrealPythonLibrary/Plugins/UnrealPythonLibraryPlugin/Source/UnrealPythonLibraryPlugin/Private/CppLib.cpp)

Executes editor console commands with proper error handling.

```cpp
void UCppLib::ExecuteConsoleCommand(FString Command)
{
    if (GEditor)
    {
        if (GEditor->GetEditorWorldContext().World())
        {
            GEngine->Exec(
                GEditor->GetEditorWorldContext().World(),
                *Command
            );
        }
    }
    else
    {
        UE_LOG(LogTemp, Warning, TEXT("ExecuteConsoleCommand: GEditor is null"));
    }
}
```

**Python Usage:**
```python
from PythonLibraries import EditorFunctions as EF

EF.executeConsoleCommand('stat fps')
EF.executeConsoleCommand('viewmode unlit')
```

---

### 3. Asset Selection Management

**`GetSelectedAssets()`**

**Implementation:** [CppLib.cpp:89-106](../UnrealProject/UnrealPythonLibrary/Plugins/UnrealPythonLibraryPlugin/Source/UnrealPythonLibraryPlugin/Private/CppLib.cpp)

Returns currently selected assets in Content Browser.

```cpp
TArray<UObject*> UCppLib::GetSelectedAssets()
{
    TArray<UObject*> SelectedAssets;

    FContentBrowserModule& ContentBrowserModule =
        FModuleManager::LoadModuleChecked<FContentBrowserModule>("ContentBrowser");

    TArray<FAssetData> SelectedAssetData;
    ContentBrowserModule.Get().GetSelectedAssets(SelectedAssetData);

    for (const FAssetData& AssetData : SelectedAssetData)
    {
        if (UObject* Asset = AssetData.GetAsset())
        {
            SelectedAssets.Add(Asset);
        }
    }

    return SelectedAssets;
}
```

**Why C++?** Direct access to `FContentBrowserModule`, not exposed to Python.

---

**`SetSelectedAssets(TArray<UObject*> AssetsToSelect)`**

**Implementation:** [CppLib.cpp:108-131](../UnrealProject/UnrealPythonLibrary/Plugins/UnrealPythonLibraryPlugin/Source/UnrealPythonLibraryPlugin/Private/CppLib.cpp)

Programmatically selects assets in Content Browser.

```cpp
void UCppLib::SetSelectedAssets(const TArray<UObject*>& AssetsToSelect)
{
    TArray<FAssetData> AssetDataList;

    for (UObject* Asset : AssetsToSelect)
    {
        if (Asset)
        {
            AssetDataList.Add(FAssetData(Asset));
        }
    }

    FContentBrowserModule& ContentBrowserModule =
        FModuleManager::LoadModuleChecked<FContentBrowserModule>("ContentBrowser");

    ContentBrowserModule.Get().SyncBrowserToAssets(AssetDataList);
}
```

**Python Usage:**
```python
from PythonLibraries import AssetFunctions as AF

# Get all materials
materials = AF.getAssetsInPath('/Game/Materials')

# Select them in Content Browser (via C++)
AF.setSelectedAssets(materials)
```

---

### 4. Folder Management

**`GetSelectedFolders()`**

**Implementation:** [CppLib.cpp:133-151](../UnrealProject/UnrealPythonLibrary/Plugins/UnrealPythonLibraryPlugin/Source/UnrealPythonLibraryPlugin/Private/CppLib.cpp)

Returns selected folders in Content Browser.

```cpp
TArray<FString> UCppLib::GetSelectedFolders()
{
    TArray<FString> SelectedFolders;

    FContentBrowserModule& ContentBrowserModule =
        FModuleManager::LoadModuleChecked<FContentBrowserModule>("ContentBrowser");

    TArray<FString> SelectedPaths;
    ContentBrowserModule.Get().GetSelectedPathViewFolders(SelectedPaths);

    return SelectedPaths;
}
```

---

**`SetSelectedFolders(TArray<FString> FoldersToSelect)`**

**Implementation:** [CppLib.cpp:153-169](../UnrealProject/UnrealPythonLibrary/Plugins/UnrealPythonLibraryPlugin/Source/UnrealPythonLibraryPlugin/Private/CppLib.cpp)

Selects folders in Content Browser.

```cpp
void UCppLib::SetSelectedFolders(const TArray<FString>& FoldersToSelect)
{
    FContentBrowserModule& ContentBrowserModule =
        FModuleManager::LoadModuleChecked<FContentBrowserModule>("ContentBrowser");

    ContentBrowserModule.Get().SetSelectedPaths(FoldersToSelect, true);
}
```

---

**`SetFolderColor(FString FolderPath, FLinearColor Color)`**

**Implementation:** [CppLib.cpp:195-218](../UnrealProject/UnrealPythonLibrary/Plugins/UnrealPythonLibraryPlugin/Source/UnrealPythonLibraryPlugin/Private/CppLib.cpp)

Sets folder color in Content Browser (organizational feature).

```cpp
void UCppLib::SetFolderColor(const FString& FolderPath, const FLinearColor& Color)
{
    FContentBrowserModule& ContentBrowserModule =
        FModuleManager::LoadModuleChecked<FContentBrowserModule>("ContentBrowser");

    ContentBrowserModule.Get().SetPathViewFolderColor(FolderPath, Color);
}
```

**Python Usage:**
```python
import unreal

# Color-code folders
unreal.CppLib.set_folder_color('/Game/Characters', unreal.LinearColor(1, 0, 0, 1))  # Red
unreal.CppLib.set_folder_color('/Game/Environment', unreal.LinearColor(0, 1, 0, 1))  # Green
```

---

### 5. Asset Editor Control

**`CloseEditorForAssets(TArray<UObject*> Assets)`**

**Implementation:** [CppLib.cpp:171-182](../UnrealProject/UnrealPythonLibrary/Plugins/UnrealPythonLibraryPlugin/Source/UnrealPythonLibraryPlugin/Private/CppLib.cpp)

Closes open asset editors.

```cpp
void UCppLib::CloseEditorForAssets(const TArray<UObject*>& Assets)
{
    if (GEditor)
    {
        for (UObject* Asset : Assets)
        {
            if (Asset)
            {
                GEditor->GetEditorSubsystem<UAssetEditorSubsystem>()->CloseAllEditorsForAsset(Asset);
            }
        }
    }
}
```

---

**`GetAssetsOpenedInEditor()`**

**Implementation:** [CppLib.cpp:184-193](../UnrealProject/UnrealPythonLibrary/Plugins/UnrealPythonLibraryPlugin/Source/UnrealPythonLibraryPlugin/Private/CppLib.cpp)

Returns all assets currently open in editors.

```cpp
TArray<UObject*> UCppLib::GetAssetsOpenedInEditor()
{
    TArray<UObject*> OpenAssets;

    if (GEditor)
    {
        OpenAssets = GEditor->GetEditorSubsystem<UAssetEditorSubsystem>()->GetAllEditedAssets();
    }

    return OpenAssets;
}
```

---

### 6. Viewport Control

**`SetViewportLocationAndRotation(FVector Location, FRotator Rotation, int32 ViewportIndex)`**

**Implementation:** [CppLib.cpp:220-249](../UnrealProject/UnrealPythonLibrary/Plugins/UnrealPythonLibraryPlugin/Source/UnrealPythonLibraryPlugin/Private/CppLib.cpp)

Directly manipulates viewport camera.

```cpp
void UCppLib::SetViewportLocationAndRotation(
    FVector Location,
    FRotator Rotation,
    int32 ViewportIndex
)
{
    if (GEditor)
    {
        FLevelEditorViewportClient* ViewportClient =
            GetLevelViewportClient(ViewportIndex);

        if (ViewportClient)
        {
            ViewportClient->SetViewLocation(Location);
            ViewportClient->SetViewRotation(Rotation);
            ViewportClient->Invalidate();
        }
    }
}
```

**Why C++?** Direct access to `FLevelEditorViewportClient` for precise camera control.

---

**`GetActiveViewportIndex()`**

**Implementation:** [CppLib.cpp:251-269](../UnrealProject/UnrealPythonLibrary/Plugins/UnrealPythonLibraryPlugin/Source/UnrealPythonLibraryPlugin/Private/CppLib.cpp)

Returns the index of the currently active viewport.

```cpp
int32 UCppLib::GetActiveViewportIndex()
{
    if (GEditor)
    {
        FLevelEditorModule& LevelEditorModule =
            FModuleManager::GetModuleChecked<FLevelEditorModule>("LevelEditor");

        TSharedPtr<IAssetViewport> ActiveViewport =
            LevelEditorModule.GetFirstActiveViewport();

        if (ActiveViewport.IsValid())
        {
            // Implementation to find viewport index
            return 0;  // Simplified
        }
    }

    return -1;
}
```

---

### 7. Python Execution

**`ExecutePythonScript(FString PythonScript)`**

**Implementation:** [CppLib.cpp:271-289](../UnrealProject/UnrealPythonLibrary/Plugins/UnrealPythonLibraryPlugin/Source/UnrealPythonLibraryPlugin/Private/CppLib.cpp)

Executes Python code from C++.

```cpp
void UCppLib::ExecutePythonScript(const FString& PythonScript)
{
    FPythonScriptPlugin& PythonPlugin =
        FModuleManager::LoadModuleChecked<FPythonScriptPlugin>("PythonScriptPlugin");

    PythonPlugin.ExecPythonCommand(*PythonScript);
}
```

**Use Case:** Allows C++ callbacks to trigger Python scripts.

---

## Module Dependencies

The C++ module requires these Unreal modules (defined in [UnrealPythonLibraryPlugin.Build.cs](../UnrealProject/UnrealPythonLibrary/Plugins/UnrealPythonLibraryPlugin/Source/UnrealPythonLibraryPlugin/UnrealPythonLibraryPlugin.Build.cs)):

```csharp
PublicDependencyModuleNames.AddRange(new string[]
{
    "Core",
    "CoreUObject",
    "Engine",
    "UnrealEd",           // Editor functionality
    "ContentBrowser",     // Content Browser access
    "LevelEditor",        // Viewport access
    "PythonScriptPlugin"  // Python execution
});
```

## How Python Calls C++

The flow for calling C++ from Python:

```
Python Script
    ↓
unreal.CppLib.get_all_properties(object)
    ↓
Unreal Python Bindings (auto-generated)
    ↓
UCppLib::GetAllProperties(UObject*)
    ↓
Unreal Engine Reflection System
    ↓
Return TArray<FString>
    ↓
Python list of strings
```

## Complete Function Reference

| Function | Purpose | Lines |
|----------|---------|-------|
| `GetAllProperties` | Object reflection | [28-67](../UnrealProject/UnrealPythonLibrary/Plugins/UnrealPythonLibraryPlugin/Source/UnrealPythonLibraryPlugin/Private/CppLib.cpp) |
| `ExecuteConsoleCommand` | Console commands | [69-87](../UnrealProject/UnrealPythonLibrary/Plugins/UnrealPythonLibraryPlugin/Source/UnrealPythonLibraryPlugin/Private/CppLib.cpp) |
| `GetSelectedAssets` | Query selection | [89-106](../UnrealProject/UnrealPythonLibrary/Plugins/UnrealPythonLibraryPlugin/Source/UnrealPythonLibraryPlugin/Private/CppLib.cpp) |
| `SetSelectedAssets` | Set selection | [108-131](../UnrealProject/UnrealPythonLibrary/Plugins/UnrealPythonLibraryPlugin/Source/UnrealPythonLibraryPlugin/Private/CppLib.cpp) |
| `GetSelectedFolders` | Query folders | [133-151](../UnrealProject/UnrealPythonLibrary/Plugins/UnrealPythonLibraryPlugin/Source/UnrealPythonLibraryPlugin/Private/CppLib.cpp) |
| `SetSelectedFolders` | Select folders | [153-169](../UnrealProject/UnrealPythonLibrary/Plugins/UnrealPythonLibraryPlugin/Source/UnrealPythonLibraryPlugin/Private/CppLib.cpp) |
| `CloseEditorForAssets` | Close editors | [171-182](../UnrealProject/UnrealPythonLibrary/Plugins/UnrealPythonLibraryPlugin/Source/UnrealPythonLibraryPlugin/Private/CppLib.cpp) |
| `GetAssetsOpenedInEditor` | Query open assets | [184-193](../UnrealProject/UnrealPythonLibrary/Plugins/UnrealPythonLibraryPlugin/Source/UnrealPythonLibraryPlugin/Private/CppLib.cpp) |
| `SetFolderColor` | Color folders | [195-218](../UnrealProject/UnrealPythonLibrary/Plugins/UnrealPythonLibraryPlugin/Source/UnrealPythonLibraryPlugin/Private/CppLib.cpp) |
| `SetViewportLocationAndRotation` | Camera control | [220-249](../UnrealProject/UnrealPythonLibrary/Plugins/UnrealPythonLibraryPlugin/Source/UnrealPythonLibraryPlugin/Private/CppLib.cpp) |
| `GetActiveViewportIndex` | Query viewport | [251-269](../UnrealProject/UnrealPythonLibrary/Plugins/UnrealPythonLibraryPlugin/Source/UnrealPythonLibraryPlugin/Private/CppLib.cpp) |
| `ExecutePythonScript` | Run Python from C++ | [271-289](../UnrealProject/UnrealPythonLibrary/Plugins/UnrealPythonLibraryPlugin/Source/UnrealPythonLibraryPlugin/Private/CppLib.cpp) |

## Adding New C++ Functions

To add a new function to CppLib:

1. **Declare in [CppLib.h](../UnrealProject/UnrealPythonLibrary/Plugins/UnrealPythonLibraryPlugin/Source/UnrealPythonLibraryPlugin/Public/CppLib.h)**
   ```cpp
   UFUNCTION(BlueprintCallable, Category = "Python Library")
   static void MyNewFunction(FString Parameter);
   ```

2. **Implement in [CppLib.cpp](../UnrealProject/UnrealPythonLibrary/Plugins/UnrealPythonLibraryPlugin/Source/UnrealPythonLibraryPlugin/Private/CppLib.cpp)**
   ```cpp
   void UCppLib::MyNewFunction(FString Parameter)
   {
       // Implementation
   }
   ```

3. **Recompile plugin** (Unreal will auto-generate Python bindings)

4. **Call from Python**
   ```python
   unreal.CppLib.my_new_function("test")
   ```

## Next Steps

Continue to [05. UI Integration](05-ui-integration.md) to learn about custom Qt windows.

---

**Key Takeaways:**
1. C++ provides low-level engine access
2. Blueprint Function Library pattern makes C++ callable from Python
3. Used for Content Browser, viewport, and reflection operations
4. Minimal C++ code keeps the library Python-first
