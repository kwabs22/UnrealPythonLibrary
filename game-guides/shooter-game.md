# Shooter Game Implementation Guide

This guide demonstrates how to use UnrealPythonLibrary to set up and automate a first-person or third-person shooter game.

## Project Setup

### 1. Create Project Structure

```python
import unreal
from PythonLibraries import AssetFunctions as AF
from PythonLibraries import WorldFunctions as WF
from PythonLibraries import EditorFunctions as EF

def setup_shooter_project():
    """Creates organized folder structure for a shooter game"""

    # Main folders
    folders = [
        # Characters
        '/Game/Shooter/Characters/Player',
        '/Game/Shooter/Characters/Player/Animations',
        '/Game/Shooter/Characters/Player/Materials',
        '/Game/Shooter/Characters/Enemies',
        '/Game/Shooter/Characters/Enemies/Animations',

        # Weapons
        '/Game/Shooter/Weapons/Rifles',
        '/Game/Shooter/Weapons/Pistols',
        '/Game/Shooter/Weapons/Shotguns',
        '/Game/Shooter/Weapons/Melee',
        '/Game/Shooter/Weapons/Projectiles',

        # Levels
        '/Game/Shooter/Maps/Levels',
        '/Game/Shooter/Maps/Test',

        # Props and Cover
        '/Game/Shooter/Environment/Cover',
        '/Game/Shooter/Environment/Props',
        '/Game/Shooter/Environment/Destructibles',

        # Effects
        '/Game/Shooter/VFX/MuzzleFlashes',
        '/Game/Shooter/VFX/ImpactEffects',
        '/Game/Shooter/VFX/Explosions',

        # UI
        '/Game/Shooter/UI/HUD',
        '/Game/Shooter/UI/Menus',
        '/Game/Shooter/UI/Crosshairs',

        # Audio
        '/Game/Shooter/Audio/Weapons',
        '/Game/Shooter/Audio/Footsteps',
        '/Game/Shooter/Audio/Impacts',
        '/Game/Shooter/Audio/Music',

        # Blueprints
        '/Game/Shooter/Blueprints/GameModes',
        '/Game/Shooter/Blueprints/AI',
        '/Game/Shooter/Blueprints/Pickups',
    ]

    for folder in folders:
        AF.createDirectory(folder)

    # Color-code folders for organization
    AF.setDirectoryColor('/Game/Shooter/Characters', unreal.LinearColor(0, 1, 0, 1))     # Green
    AF.setDirectoryColor('/Game/Shooter/Weapons', unreal.LinearColor(1, 0, 0, 1))        # Red
    AF.setDirectoryColor('/Game/Shooter/Maps', unreal.LinearColor(0, 0.5, 1, 1))         # Blue
    AF.setDirectoryColor('/Game/Shooter/VFX', unreal.LinearColor(1, 0.5, 0, 1))          # Orange
    AF.setDirectoryColor('/Game/Shooter/Audio', unreal.LinearColor(1, 1, 0, 1))          # Yellow
    AF.setDirectoryColor('/Game/Shooter/UI', unreal.LinearColor(0.5, 0, 1, 1))           # Purple

    print("Shooter project structure created!")

# Run setup
setup_shooter_project()
```

## Asset Import Pipeline

### 2. Import Character with Animations

```python
def import_shooter_character(character_name, fbx_folder):
    """Imports a shooter character with all animations"""

    base_path = f'/Game/Shooter/Characters/{character_name}'

    # 1. Import skeletal mesh
    skeletal_options = AF.buildSkeletalMeshImportOptions()
    skeletal_options.import_mesh = True
    skeletal_options.import_animations = False
    skeletal_options.import_materials = True

    character_task = AF.buildImportTask(
        f'{fbx_folder}/{character_name}.fbx',
        base_path,
        skeletal_options
    )
    AF.executeImportTasks([character_task])

    # 2. Get skeleton reference
    skeleton_path = f'{base_path}/{character_name}_Skeleton'

    # 3. Import shooter-specific animations
    animations = {
        'Idle': 'Idle_Rifle',
        'Walk': 'Walk_Rifle',
        'Run': 'Run_Rifle',
        'Sprint': 'Sprint_Rifle',
        'Jump_Start': 'Jump_Start',
        'Jump_Loop': 'Jump_InAir',
        'Jump_Land': 'Jump_Land',
        'Crouch_Idle': 'Crouch_Idle',
        'Crouch_Walk': 'Crouch_Walk',
        'Reload': 'Reload_Rifle',
        'Fire': 'Fire_Rifle',
        'Aim_Idle': 'Aim_Idle',
        'Death': 'Death_01',
        'Hit_React_Front': 'HitReact_Front',
        'Hit_React_Back': 'HitReact_Back',
    }

    anim_path = f'{base_path}/Animations'

    tasks = []
    for anim_name, fbx_name in animations.items():
        anim_options = AF.buildAnimationImportOptions(skeleton_path)
        task = AF.buildImportTask(
            f'{fbx_folder}/Animations/{fbx_name}.fbx',
            anim_path,
            anim_options
        )
        tasks.append(task)

    AF.executeImportTasks(tasks)

    print(f"Imported {character_name} with {len(animations)} animations")

# Example usage
import_shooter_character('Soldier', 'C:/GameAssets/Soldier')
```

### 3. Import Weapons

```python
def import_weapon(weapon_name, weapon_type, fbx_path):
    """Imports a weapon mesh with proper organization"""

    destination = f'/Game/Shooter/Weapons/{weapon_type}'

    # Import static mesh
    static_options = AF.buildStaticMeshImportOptions()
    static_options.auto_generate_collision = True
    static_options.import_materials = True
    static_options.import_textures = True

    task = AF.buildImportTask(fbx_path, destination, static_options)
    AF.executeImportTasks([task])

    print(f"Imported {weapon_name} to {destination}")

# Import multiple weapons
weapons = [
    ('AR15', 'Rifles', 'C:/Weapons/AR15.fbx'),
    ('AK47', 'Rifles', 'C:/Weapons/AK47.fbx'),
    ('Glock', 'Pistols', 'C:/Weapons/Glock.fbx'),
    ('Desert_Eagle', 'Pistols', 'C:/Weapons/DesertEagle.fbx'),
    ('Pump_Shotgun', 'Shotguns', 'C:/Weapons/Shotgun.fbx'),
    ('Knife', 'Melee', 'C:/Weapons/Knife.fbx'),
]

for weapon_name, weapon_type, fbx_path in weapons:
    import_weapon(weapon_name, weapon_type, fbx_path)
```

## Level Generation

### 4. Procedural Cover System

```python
def generate_cover_arena(length=50, width=50, cover_spacing=5):
    """Generates tactical cover placement for shooter arena"""
    import random

    cover_blueprint = '/Game/Shooter/Blueprints/CoverWall'

    # Create grid of potential cover positions
    cover_actors = []

    for x in range(0, length, cover_spacing):
        for y in range(0, width, cover_spacing):
            # Random chance for cover placement (50%)
            if random.random() < 0.5:
                continue

            location = unreal.Vector(
                x * 100 + random.uniform(-50, 50),
                y * 100 + random.uniform(-50, 50),
                0
            )

            # Random rotation (0, 90, 180, 270)
            rotation = unreal.Rotator(0, random.choice([0, 90, 180, 270]), 0)

            # Spawn cover
            actor = WF.spawnBlueprintActor(
                cover_blueprint,
                location,
                rotation,
                properties={'tags': ['Cover', 'Destructible']}
            )
            cover_actors.append(actor)

    # Select all cover for inspection
    WF.selectActors(cover_actors)

    print(f"Spawned {len(cover_actors)} cover pieces")
    return cover_actors

# Generate arena
generate_cover_arena(length=30, width=30, cover_spacing=4)
```

### 5. Spawn Points System

```python
def create_spawn_system(team_count=2, spawns_per_team=5):
    """Creates player and enemy spawn points"""

    spawn_blueprint = '/Game/Shooter/Blueprints/PlayerStart'

    all_spawns = []

    for team in range(team_count):
        team_name = f'Team_{team + 1}'

        # Distribute spawns in team areas
        base_x = team * 5000  # Teams far apart

        for spawn_num in range(spawns_per_team):
            location = unreal.Vector(
                base_x + (spawn_num % 3) * 300,
                (spawn_num // 3) * 300,
                100
            )

            rotation = unreal.Rotator(0, 180 if team == 1 else 0, 0)

            spawn = WF.spawnBlueprintActor(
                spawn_blueprint,
                location,
                rotation,
                properties={
                    'tags': ['SpawnPoint', team_name],
                }
            )
            all_spawns.append(spawn)

    print(f"Created {len(all_spawns)} spawn points for {team_count} teams")
    return all_spawns

create_spawn_system(team_count=2, spawns_per_team=8)
```

### 6. Ammo and Health Pickup Placement

```python
def place_pickups(area_bounds=(100, 100), pickup_density=0.3):
    """Procedurally places health and ammo pickups"""
    import random

    health_blueprint = '/Game/Shooter/Blueprints/Pickups/HealthPack'
    ammo_blueprint = '/Game/Shooter/Blueprints/Pickups/AmmoBox'

    pickups = []

    grid_size = 5  # Meters between potential pickup points

    for x in range(0, area_bounds[0], grid_size):
        for y in range(0, area_bounds[1], grid_size):
            if random.random() > pickup_density:
                continue

            location = unreal.Vector(x * 100, y * 100, 50)

            # 70% ammo, 30% health
            blueprint = ammo_blueprint if random.random() < 0.7 else health_blueprint
            pickup_type = 'Ammo' if blueprint == ammo_blueprint else 'Health'

            pickup = WF.spawnBlueprintActor(
                blueprint,
                location,
                properties={'tags': ['Pickup', pickup_type]}
            )
            pickups.append(pickup)

    print(f"Placed {len(pickups)} pickups")
    return pickups

place_pickups(area_bounds=(50, 50), pickup_density=0.2)
```

## Custom Editor Tools

### 7. Weapon Configuration Window

```python
# Save as: Content/Python/QtWindows/WeaponEditor.py

import unreal
from PySide import QtGui, QtCore, QtUiTools
from PythonLibraries import AssetFunctions as AF
from PythonLibraries import WorldFunctions as WF

WINDOW_NAME = 'Weapon Editor'

class WeaponEditor(QtGui.QWidget):
    def __init__(self, parent=None):
        super(WeaponEditor, self).__init__(parent)
        self.aboutToClose = None

        # Create UI
        self.setWindowTitle(WINDOW_NAME)
        self.setGeometry(100, 100, 400, 500)

        layout = QtGui.QVBoxLayout()

        # Weapon selection
        layout.addWidget(QtGui.QLabel("Select Weapon:"))
        self.weapon_combo = QtGui.QComboBox()
        layout.addWidget(self.weapon_combo)

        # Weapon properties
        layout.addWidget(QtGui.QLabel("Damage:"))
        self.damage_spin = QtGui.QSpinBox()
        self.damage_spin.setRange(1, 200)
        self.damage_spin.setValue(30)
        layout.addWidget(self.damage_spin)

        layout.addWidget(QtGui.QLabel("Fire Rate (rounds/min):"))
        self.firerate_spin = QtGui.QSpinBox()
        self.firerate_spin.setRange(60, 1200)
        self.firerate_spin.setValue(600)
        layout.addWidget(self.firerate_spin)

        layout.addWidget(QtGui.QLabel("Magazine Size:"))
        self.mag_spin = QtGui.QSpinBox()
        self.mag_spin.setRange(1, 100)
        self.mag_spin.setValue(30)
        layout.addWidget(self.mag_spin)

        layout.addWidget(QtGui.QLabel("Range (meters):"))
        self.range_spin = QtGui.QSpinBox()
        self.range_spin.setRange(5, 1000)
        self.range_spin.setValue(100)
        layout.addWidget(self.range_spin)

        # Buttons
        btn_layout = QtGui.QHBoxLayout()

        self.btn_load = QtGui.QPushButton("Load Weapons")
        self.btn_load.clicked.connect(self.loadWeapons)
        btn_layout.addWidget(self.btn_load)

        self.btn_spawn = QtGui.QPushButton("Spawn in Scene")
        self.btn_spawn.clicked.connect(self.spawnWeapon)
        btn_layout.addWidget(self.btn_spawn)

        layout.addLayout(btn_layout)

        # Status
        self.status_label = QtGui.QLabel("Ready")
        layout.addWidget(self.status_label)

        self.setLayout(layout)

        # Load weapons on start
        self.loadWeapons()

    def loadWeapons(self):
        """Load all weapon assets from project"""
        self.weapon_combo.clear()

        # Get all weapon folders
        weapon_types = ['Rifles', 'Pistols', 'Shotguns', 'Melee']

        for weapon_type in weapon_types:
            path = f'/Game/Shooter/Weapons/{weapon_type}'
            if AF.directoryExist(path):
                assets = AF.getAssetsInPath(path, recursive=False)
                for asset in assets:
                    self.weapon_combo.addItem(asset.get_name(), asset.get_path_name())

        self.status_label.setText(f"Loaded {self.weapon_combo.count()} weapons")

    def spawnWeapon(self):
        """Spawn selected weapon in scene"""
        if self.weapon_combo.count() == 0:
            return

        weapon_path = self.weapon_combo.currentData()

        # Spawn at viewport center
        location = unreal.Vector(0, 0, 100)

        actor = WF.spawnBlueprintActor(
            weapon_path,
            location,
            properties={
                'tags': ['Weapon', 'Spawned']
            }
        )

        # Focus on spawned weapon
        from PythonLibraries import EditorFunctions as EF
        EF.focusViewportOnActor(actor)

        self.status_label.setText(f"Spawned {self.weapon_combo.currentText()}")

    def closeEvent(self, event):
        if self.aboutToClose:
            self.aboutToClose(self)
        event.accept()

# Spawn the window:
# from PythonLibraries import QtFunctions as QF
# from QtWindows import WeaponEditor
# window = QF.spawnQtWindow(WeaponEditor.WeaponEditor)
```

### 8. AI Patrol Path Generator

```python
def generate_patrol_paths(num_paths=5, waypoints_per_path=6, area_size=50):
    """Generates AI patrol waypoints"""
    import random

    waypoint_blueprint = '/Game/Shooter/Blueprints/AI/PatrolWaypoint'

    all_paths = []

    for path_id in range(num_paths):
        path_waypoints = []

        # Random start position
        start_x = random.uniform(0, area_size * 100)
        start_y = random.uniform(0, area_size * 100)

        for waypoint_num in range(waypoints_per_path):
            # Create circular or linear patrol pattern
            angle = (waypoint_num / waypoints_per_path) * 360
            radius = 500  # 5 meters radius

            location = unreal.Vector(
                start_x + radius * unreal.MathLibrary.cos(angle),
                start_y + radius * unreal.MathLibrary.sin(angle),
                100
            )

            waypoint = WF.spawnBlueprintActor(
                waypoint_blueprint,
                location,
                properties={
                    'tags': [f'PatrolPath_{path_id}', 'AIWaypoint', f'Waypoint_{waypoint_num}']
                }
            )
            path_waypoints.append(waypoint)

        all_paths.append(path_waypoints)

    print(f"Generated {num_paths} patrol paths with {waypoints_per_path} waypoints each")
    return all_paths

generate_patrol_paths(num_paths=3, waypoints_per_path=8, area_size=40)
```

## Testing and Iteration

### 9. Quick Level Test Setup

```python
def setup_quick_test():
    """Sets up a quick test scenario for shooter mechanics"""

    # Spawn player start
    player_start = WF.spawnBlueprintActor(
        '/Game/Shooter/Blueprints/PlayerStart',
        unreal.Vector(0, 0, 100),
        properties={'tags': ['PlayerStart']}
    )

    # Spawn test enemies in a circle
    enemy_blueprint = '/Game/Shooter/Blueprints/AI/EnemyBot'
    enemies = []

    for i in range(8):
        angle = (i / 8.0) * 360
        distance = 1000

        location = unreal.Vector(
            distance * unreal.MathLibrary.cos(angle),
            distance * unreal.MathLibrary.sin(angle),
            100
        )

        rotation = unreal.Rotator(0, angle + 180, 0)  # Face inward

        enemy = WF.spawnBlueprintActor(
            enemy_blueprint,
            location,
            rotation,
            properties={'tags': ['Enemy', 'TestEnemy']}
        )
        enemies.append(enemy)

    # Add some cover
    generate_cover_arena(length=20, width=20, cover_spacing=4)

    # Add pickups
    place_pickups(area_bounds=(30, 30), pickup_density=0.15)

    # Focus camera on center
    from PythonLibraries import EditorFunctions as EF
    EF.setViewportLocationAndRotation(
        unreal.Vector(0, -2000, 1000),
        unreal.Rotator(-30, 90, 0),
        0
    )

    print("Quick test setup complete!")
    print(f"- 1 player start")
    print(f"- {len(enemies)} test enemies")

setup_quick_test()
```

### 10. Batch Screenshot Weapons

```python
def screenshot_all_weapons():
    """Takes professional screenshots of all weapons"""

    weapon_paths = [
        '/Game/Shooter/Weapons/Rifles',
        '/Game/Shooter/Weapons/Pistols',
        '/Game/Shooter/Weapons/Shotguns',
        '/Game/Shooter/Weapons/Melee',
    ]

    for weapon_path in weapon_paths:
        if not AF.directoryExist(weapon_path):
            continue

        assets = AF.getAssetsInPath(weapon_path, recursive=False)

        for asset in assets:
            # Spawn weapon temporarily
            location = unreal.Vector(0, 0, 100)
            actor = WF.spawnBlueprintActor(
                asset.get_path_name(),
                location
            )

            # Position camera
            from PythonLibraries import EditorFunctions as EF
            EF.focusViewportOnActor(actor)

            # Take screenshot
            weapon_name = asset.get_name()
            EF.executeConsoleCommand(f'HighResShot 2 filename={weapon_name}_Preview')

            # Delete temporary actor
            actor.destroy_actor()

    print("Weapon screenshots complete!")

screenshot_all_weapons()
```

## Performance Optimization

### 11. LOD and Optimization Helper

```python
def optimize_shooter_assets():
    """Applies optimization settings to shooter assets"""

    # Get all static meshes in environment
    env_path = '/Game/Shooter/Environment'

    if AF.directoryExist(env_path):
        assets = AF.getAssetsInPath(env_path, recursive=True)

        count = 0
        with unreal.ScopedSlowTask(len(assets), "Optimizing assets...") as slow_task:
            slow_task.make_dialog(True)

            for asset_data in assets:
                if slow_task.should_cancel():
                    break

                slow_task.enter_progress_frame(1, f"Processing {asset_data.get_name()}")

                asset = asset_data.get_asset()
                if isinstance(asset, unreal.StaticMesh):
                    # Enable collision for cover objects
                    if 'Cover' in asset_data.get_path_name():
                        asset.set_editor_property('complex_collision', True)

                    count += 1

        print(f"Optimized {count} static meshes")

optimize_shooter_assets()
```

## Complete Workflow Example

### 12. Full Shooter Level Setup

```python
def create_complete_shooter_level(level_name):
    """Complete workflow: Create a full shooter level"""

    print(f"Creating shooter level: {level_name}")

    # 1. Setup structure
    setup_shooter_project()

    # 2. Generate arena with cover
    print("Generating cover arena...")
    generate_cover_arena(length=40, width=40, cover_spacing=5)

    # 3. Create spawn points
    print("Creating spawn system...")
    create_spawn_system(team_count=2, spawns_per_team=6)

    # 4. Place pickups
    print("Placing pickups...")
    place_pickups(area_bounds=(50, 50), pickup_density=0.25)

    # 5. Generate AI patrol paths
    print("Generating patrol paths...")
    generate_patrol_paths(num_paths=4, waypoints_per_path=6, area_size=40)

    # 6. Save everything
    print("Saving level...")
    AF.saveDirectory('/Game/Shooter', recursive=True)

    # 7. Position camera for overview
    from PythonLibraries import EditorFunctions as EF
    EF.setViewportLocationAndRotation(
        unreal.Vector(2000, 2000, 3000),
        unreal.Rotator(-45, 225, 0),
        0
    )

    print(f"Level '{level_name}' complete!")

# Execute complete workflow
create_complete_shooter_level("Arena_01")
```

## Best Practices

### Organization Tips

1. **Tag Everything**: Use tags for easy querying
   - `['Cover', 'Destructible']`
   - `['Enemy', 'AI', 'Patrol']`
   - `['Weapon', 'Rifle', 'Automatic']`

2. **Naming Conventions**:
   - Weapons: `WEP_RifleName`
   - Characters: `CH_CharacterName`
   - Animations: `ANIM_Action_Weapon`

3. **Batch Operations**: Always use progress dialogs for long operations

4. **Test Scenarios**: Create quick test setups for rapid iteration

## Next Steps

- Implement weapon stat database using Data Tables
- Create ammo and health pickup Blueprints
- Set up AI behavior trees
- Configure damage system
- Build HUD and crosshair system
- Implement multiplayer spawn logic

---

**See Also:**
- [Main Tour](../tour/README.md)
- [Core Modules Guide](../tour/03-core-modules.md)
- [Examples](../tour/06-examples.md)
