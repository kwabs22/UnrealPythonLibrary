# 05. UI Integration

Learn how to create custom editor windows using Qt/PySide that integrate with Unreal's event loop.

## Overview

The library provides Qt/PySide integration for creating custom editor tools with:

- **Real-time updates** synchronized with Unreal's editor tick
- **Native look and feel** parented to Unreal's main window
- **Scene interaction** with access to all Python libraries
- **Event handling** for buttons, inputs, and callbacks

**Key File:** [QtFunctions.py](../UnrealProject/UnrealPythonLibrary/Plugins/UnrealPythonLibraryPlugin/Content/Python/PythonLibraries/QtFunctions.py)

## Architecture

```
Qt Window (.py + .ui)
        ↓
spawnQtWindow()
        ↓
┌───────────────────────────────────┐
│  1. Parent to Unreal window       │
│  2. Register tick callback        │
│  3. Setup close handler           │
└───────────────────────────────────┘
        ↓
Unreal Slate Post-Tick
        ↓
onTick(delta_time) called every frame
        ↓
Window updates in real-time
```

## Creating a Qt Window

### Step 1: Design UI (Qt Designer)

Create a `.ui` file using Qt Designer with buttons, labels, inputs, etc.

**Example:** [QtWindowOne.ui](../UnrealProject/UnrealPythonLibrary/Plugins/UnrealPythonLibraryPlugin/Content/Python/QtWindows/QtWindowOne.ui)

```xml
<?xml version="1.0" encoding="UTF-8"?>
<ui version="4.0">
 <class>Form</class>
 <widget class="QWidget" name="Form">
  <widget class="QPushButton" name="button_MoveRandom">
   <property name="text">
    <string>Move Random Actor</string>
   </property>
  </widget>
  <widget class="QLabel" name="lbl_Seconds">
   <property name="text">
    <string>0.0 Seconds</string>
   </property>
  </widget>
 </widget>
</ui>
```

### Step 2: Implement Python Class

Create a `.py` file with the same name as your `.ui` file.

**Example:** [QtWindowOne.py](../UnrealProject/UnrealPythonLibrary/Plugins/UnrealPythonLibraryPlugin/Content/Python/QtWindows/QtWindowOne.py)

```python
import unreal
from PySide import QtGui, QtUiTools

WINDOW_NAME = 'Qt Window One'
UI_FILE_FULLNAME = __file__.replace('.py', '.ui')

class QtWindowOne(QtGui.QWidget):
    def __init__(self, parent=None):
        super(QtWindowOne, self).__init__(parent)
        self.aboutToClose = None  # Cleanup callback

        # Load UI file
        self.widget = QtUiTools.QUiLoader().load(UI_FILE_FULLNAME)
        self.widget.setParent(self)

        self.setWindowTitle(WINDOW_NAME)
        self.setGeometry(100, 100, self.widget.width(), self.widget.height())

        self.initialiseWidget()

    def closeEvent(self, event):
        """Called when window is closed"""
        if self.aboutToClose:
            self.aboutToClose(self)
        event.accept()

    def onTick(self, delta_seconds):
        """Called every frame by Unreal"""
        # Your per-frame logic here
        pass
```

### Step 3: Initialize Your Window

```python
def initialiseWidget(self):
    """Connect UI elements to functions"""
    # Connect button clicks
    self.widget.button_MoveRandom.clicked.connect(self.moveRandomActorInScene)

    # Initialize variables
    self.time_while_this_window_is_open = 0.0
    self.random_actor = None
```

### Step 4: Spawn the Window

```python
from PythonLibraries import QtFunctions as QF
from QtWindows import QtWindowOne

# Spawn window
window = QF.spawnQtWindow(QtWindowOne.QtWindowOne)
```

## Complete Example: QtWindowOne

**Full implementation:** [QtWindowOne.py](../UnrealProject/UnrealPythonLibrary/Plugins/UnrealPythonLibraryPlugin/Content/Python/QtWindows/QtWindowOne.py)

This window demonstrates:
- Real-time timer display
- Button interaction
- Scene actor manipulation

### Key Components

#### 1. Initialization (Lines 31-35)

```python
def initialiseWidget(self):
    self.time_while_this_window_is_open = 0.0
    self.random_actor = None
    self.random_actor_is_going_up = True
    self.widget.button_MoveRandom.clicked.connect(self.moveRandomActorInScene)
```

Connects the button to a function and sets up state variables.

#### 2. Button Handler (Lines 37-42)

```python
def moveRandomActorInScene(self):
    import random
    import WorldFunctions

    # Get all static mesh actors
    all_actors = WorldFunctions.getAllActors(
        actor_class=unreal.StaticMeshActor
    )

    # Pick random actor
    rand = random.randrange(0, len(all_actors))
    self.random_actor = all_actors[rand]
```

When button is clicked, selects a random actor from the scene.

#### 3. Tick Handler (Lines 44-59)

```python
def onTick(self, delta_seconds):
    # Update timer
    self.time_while_this_window_is_open += delta_seconds
    self.widget.lbl_Seconds.setText("%.1f Seconds" % self.time_while_this_window_is_open)

    # Animate actor if one is selected
    if self.random_actor:
        actor_location = self.random_actor.get_actor_location()
        speed = 300.0 * delta_seconds

        # Bounce up and down
        if self.random_actor_is_going_up:
            if actor_location.z > 1000.0:
                self.random_actor_is_going_up = False
        else:
            speed = -speed
            if actor_location.z < 0.0:
                self.random_actor_is_going_up = True

        self.random_actor.add_actor_world_offset(
            unreal.Vector(0.0, 0.0, speed),
            False,
            False
        )
```

Called every frame:
- Updates time label
- Animates the selected actor (bounces up/down)

## How spawnQtWindow Works

**Implementation:** [QtFunctions.py:8-46](../UnrealProject/UnrealPythonLibrary/Plugins/UnrealPythonLibraryPlugin/Content/Python/PythonLibraries/QtFunctions.py)

### Step-by-Step Breakdown

#### 1. Create Window Instance (Lines 13-14)

```python
window = window_class()
window.show()
```

Instantiates your window class and shows it.

#### 2. Parent to Unreal (Lines 15-19)

```python
unreal_parent = unreal.parent_external_window_to_slate(window.winId())
```

Makes the Qt window a child of Unreal's main window so it:
- Stays on top of Unreal
- Closes when Unreal closes
- Appears in taskbar as part of Unreal

#### 3. Register Tick Callback (Lines 21-30)

```python
def tick_callback(delta_time):
    """Called every frame by Unreal"""
    for win in active_windows:
        if hasattr(win, 'onTick'):
            win.onTick(delta_time)

tick_handle = unreal.register_slate_post_tick_callback(tick_callback)
```

Registers a callback that runs every frame, calling `onTick()` on all active windows.

#### 4. Setup Close Handler (Lines 32-43)

```python
def on_close_window():
    """Cleanup when window closes"""
    active_windows.remove(window)
    unreal.unregister_slate_post_tick_callback(tick_handle)

window.aboutToClose = on_close_window
```

When window closes:
- Removes from active window list
- Unregisters tick callback to prevent memory leaks

## UI Element Access

Access UI elements defined in `.ui` file via `self.widget`:

```python
# Button
self.widget.button_MyButton.clicked.connect(self.onButtonClick)

# Label
self.widget.label_MyLabel.setText("New text")

# Line edit (text input)
text = self.widget.lineEdit_Input.text()
self.widget.lineEdit_Input.setText("New value")

# Checkbox
if self.widget.checkBox_Option.isChecked():
    # ...

# Combo box (dropdown)
selected = self.widget.comboBox_Options.currentText()
```

## Practical Use Cases

### Use Case 1: Asset Batch Processor

```python
class AssetBatchProcessor(QtGui.QWidget):
    def __init__(self, parent=None):
        super(AssetBatchProcessor, self).__init__(parent)
        # Setup UI...

    def processAssets(self):
        """Process all selected assets"""
        from PythonLibraries import AssetFunctions as AF

        selected = AF.getSelectedAssets()

        for i, asset in enumerate(selected):
            # Update progress
            progress = (i / len(selected)) * 100
            self.widget.progressBar.setValue(progress)

            # Process asset
            AF.saveAsset(asset.get_path_name())

    def onTick(self, delta_seconds):
        # Update UI with current selection count
        from PythonLibraries import AssetFunctions as AF
        count = len(AF.getSelectedAssets())
        self.widget.label_Count.setText(f"Selected: {count}")
```

### Use Case 2: Scene Generator

```python
class SceneGenerator(QtGui.QWidget):
    def __init__(self, parent=None):
        super(SceneGenerator, self).__init__(parent)
        # Setup UI...

    def generateScene(self):
        """Generate procedural scene"""
        from PythonLibraries import WorldFunctions as WF
        import random

        # Get parameters from UI
        count = int(self.widget.spinBox_Count.value())
        spread = float(self.widget.spinBox_Spread.value())
        blueprint_path = self.widget.lineEdit_Blueprint.text()

        # Spawn actors in grid
        for x in range(count):
            for y in range(count):
                location = unreal.Vector(
                    x * spread + random.uniform(-50, 50),
                    y * spread + random.uniform(-50, 50),
                    0
                )
                WF.spawnBlueprintActor(blueprint_path, location)
```

### Use Case 3: Animation Timeline Scrubber

```python
class TimelineScrubber(QtGui.QWidget):
    def __init__(self, parent=None):
        super(TimelineScrubber, self).__init__(parent)
        # Setup UI...
        self.current_time = 0.0

    def onTick(self, delta_seconds):
        """Update timeline in real-time"""
        if self.widget.checkBox_Play.isChecked():
            self.current_time += delta_seconds

            # Update slider
            self.widget.slider_Timeline.setValue(int(self.current_time * 10))

            # Update animation
            # (Would update level sequence playback here)
```

## Multiple Windows

You can have multiple windows open simultaneously:

```python
from PythonLibraries import QtFunctions as QF
from QtWindows import QtWindowOne, QtWindowTwo, QtWindowThree

# Spawn multiple windows
window1 = QF.spawnQtWindow(QtWindowOne.QtWindowOne)
window2 = QF.spawnQtWindow(QtWindowTwo.QtWindowTwo)
window3 = QF.spawnQtWindow(QtWindowThree.QtWindowThree)

# All will receive onTick() calls independently
```

## Available Qt Widgets

Common Qt widgets you can use in your `.ui` files:

| Widget | Purpose |
|--------|---------|
| `QPushButton` | Clickable button |
| `QLabel` | Text display |
| `QLineEdit` | Single-line text input |
| `QTextEdit` | Multi-line text input |
| `QCheckBox` | Checkbox |
| `QRadioButton` | Radio button |
| `QComboBox` | Dropdown menu |
| `QSpinBox` | Number input (integer) |
| `QDoubleSpinBox` | Number input (float) |
| `QSlider` | Slider control |
| `QProgressBar` | Progress indicator |
| `QListWidget` | List of items |
| `QTreeWidget` | Tree hierarchy |
| `QTableWidget` | Data table |

## Best Practices

### 1. Keep UI Responsive

```python
def onTick(self, delta_seconds):
    # Good: Light operations
    self.updateTimeDisplay(delta_seconds)

    # Bad: Heavy operations that freeze UI
    # self.processAllAssetsInProject()  # Don't do this!
```

### 2. Use Timers for Heavy Operations

```python
def processAssets(self):
    """Process one asset per frame to avoid freezing"""
    if not hasattr(self, 'assets_to_process'):
        self.assets_to_process = AF.getSelectedAssets()

    if self.assets_to_process:
        asset = self.assets_to_process.pop(0)
        AF.saveAsset(asset.get_path_name())
```

### 3. Clean Up Resources

```python
def closeEvent(self, event):
    """Always clean up when window closes"""
    # Unregister callbacks
    # Close file handles
    # Release references

    if self.aboutToClose:
        self.aboutToClose(self)
    event.accept()
```

### 4. Error Handling

```python
def onButtonClick(self):
    try:
        self.performOperation()
    except Exception as e:
        # Show error in UI
        self.widget.label_Status.setText(f"Error: {str(e)}")
        unreal.log_error(str(e))
```

## Additional Window Examples

The repository includes three template windows:

1. [QtWindowOne.py](../UnrealProject/UnrealPythonLibrary/Plugins/UnrealPythonLibraryPlugin/Content/Python/QtWindows/QtWindowOne.py) — Actor manipulation demo
2. [QtWindowTwo.py](../UnrealProject/UnrealPythonLibrary/Plugins/UnrealPythonLibraryPlugin/Content/Python/QtWindows/QtWindowTwo.py) — Template
3. [QtWindowThree.py](../UnrealProject/UnrealPythonLibrary/Plugins/UnrealPythonLibraryPlugin/Content/Python/QtWindows/QtWindowThree.py) — Template

You can copy and modify these as starting points for your own windows.

## Next Steps

Continue to [06. Examples](06-examples.md) to see complete workflows and practical usage patterns.

---

**Key Takeaways:**
1. Qt windows integrate seamlessly with Unreal's event loop
2. Use `.ui` files for visual design, `.py` for logic
3. `onTick()` enables real-time updates
4. Access all Python libraries from your windows
5. Multiple windows can run simultaneously
