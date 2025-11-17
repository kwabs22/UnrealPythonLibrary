# Exploration Game Implementation Guide

This guide demonstrates how to use UnrealPythonLibrary to create open-world exploration games with procedural environments, collectibles, and discovery mechanics.

## Project Setup

### 1. Create Project Structure

```python
import unreal
from PythonLibraries import AssetFunctions as AF
from PythonLibraries import WorldFunctions as WF
from PythonLibraries import EditorFunctions as EF
import random
import math

def setup_exploration_project():
    """Creates organized folder structure for an exploration game"""

    folders = [
        # Character
        '/Game/Exploration/Characters/Player',
        '/Game/Exploration/Characters/Player/Animations',
        '/Game/Exploration/Characters/NPCs',

        # Environment
        '/Game/Exploration/Environment/Terrain',
        '/Game/Exploration/Environment/Biomes/Forest',
        '/Game/Exploration/Environment/Biomes/Desert',
        '/Game/Exploration/Environment/Biomes/Mountains',
        '/Game/Exploration/Environment/Biomes/Caves',
        '/Game/Exploration/Environment/Water',
        '/Game/Exploration/Environment/Weather',

        # Props and Interactables
        '/Game/Exploration/Props/Nature/Trees',
        '/Game/Exploration/Props/Nature/Rocks',
        '/Game/Exploration/Props/Nature/Plants',
        '/Game/Exploration/Props/Structures/Ancient',
        '/Game/Exploration/Props/Structures/Modern',

        # Collectibles
        '/Game/Exploration/Collectibles/Artifacts',
        '/Game/Exploration/Collectibles/Resources',
        '/Game/Exploration/Collectibles/Secrets',

        # POI (Points of Interest)
        '/Game/Exploration/POI/Landmarks',
        '/Game/Exploration/POI/Dungeons',
        '/Game/Exploration/POI/Villages',
        '/Game/Exploration/POI/Camps',

        # Wildlife
        '/Game/Exploration/Wildlife/Animals',
        '/Game/Exploration/Wildlife/Birds',
        '/Game/Exploration/Wildlife/Fish',

        # UI
        '/Game/Exploration/UI/Map',
        '/Game/Exploration/UI/Compass',
        '/Game/Exploration/UI/Journal',
        '/Game/Exploration/UI/Discovery',

        # Systems
        '/Game/Exploration/Blueprints/Discovery',
        '/Game/Exploration/Blueprints/FastTravel',
        '/Game/Exploration/Blueprints/Climbing',

        # Maps
        '/Game/Exploration/Maps/Overworld',
        '/Game/Exploration/Maps/Regions',
        '/Game/Exploration/Maps/Interiors',
    ]

    for folder in folders:
        AF.createDirectory(folder)

    # Color-code folders
    AF.setDirectoryColor('/Game/Exploration/Environment', unreal.LinearColor(0, 1, 0, 1))      # Green
    AF.setDirectoryColor('/Game/Exploration/Props', unreal.LinearColor(0.6, 0.4, 0.2, 1))      # Brown
    AF.setDirectoryColor('/Game/Exploration/Collectibles', unreal.LinearColor(1, 1, 0, 1))     # Yellow
    AF.setDirectoryColor('/Game/Exploration/POI', unreal.LinearColor(1, 0, 0, 1))              # Red
    AF.setDirectoryColor('/Game/Exploration/Wildlife', unreal.LinearColor(0.5, 1, 0.5, 1))     # Light Green

    print("Exploration project structure created!")

setup_exploration_project()
```

## Procedural World Generation

### 2. Biome System - Forest Generation

```python
def generate_forest_biome(
    center_location,
    radius=5000,
    tree_density=0.3,
    variation=True
):
    """Generates a procedural forest biome"""

    tree_blueprints = [
        '/Game/Exploration/Props/Nature/Trees/Oak',
        '/Game/Exploration/Props/Nature/Trees/Pine',
        '/Game/Exploration/Props/Nature/Trees/Birch',
    ]

    rock_blueprint = '/Game/Exploration/Props/Nature/Rocks/Boulder'
    plant_blueprint = '/Game/Exploration/Props/Nature/Plants/Bush'

    spawned_objects = []

    # Calculate number of objects
    area = math.pi * radius * radius
    tree_count = int(area * tree_density / 10000)  # Trees per square meter

    print(f"Generating forest with ~{tree_count} trees...")

    with unreal.ScopedSlowTask(tree_count, "Generating forest...") as task:
        task.make_dialog(True)

        for i in range(tree_count):
            if task.should_cancel():
                break

            task.enter_progress_frame(1)

            # Random position within radius
            angle = random.uniform(0, 360)
            distance = random.uniform(0, radius)

            x = center_location.x + distance * math.cos(math.radians(angle))
            y = center_location.y + distance * math.sin(math.radians(angle))
            z = center_location.z

            location = unreal.Vector(x, y, z)

            # Random tree type
            tree_bp = random.choice(tree_blueprints)

            # Random rotation
            rotation = unreal.Rotator(0, random.uniform(0, 360), 0)

            # Random scale (if variation enabled)
            if variation:
                scale_factor = random.uniform(0.8, 1.3)
                scale = unreal.Vector(scale_factor, scale_factor, scale_factor)
            else:
                scale = unreal.Vector(1, 1, 1)

            # Spawn tree
            tree = WF.spawnBlueprintActor(
                tree_bp,
                location,
                rotation,
                scale,
                properties={'tags': ['Tree', 'Forest', 'Nature']}
            )
            spawned_objects.append(tree)

            # Occasionally add rocks (10% chance)
            if random.random() < 0.1:
                rock_offset = unreal.Vector(
                    random.uniform(-200, 200),
                    random.uniform(-200, 200),
                    0
                )
                rock = WF.spawnBlueprintActor(
                    rock_blueprint,
                    location + rock_offset,
                    unreal.Rotator(0, random.uniform(0, 360), 0),
                    unreal.Vector(random.uniform(0.5, 2.0), random.uniform(0.5, 2.0), random.uniform(0.5, 2.0)),
                    properties={'tags': ['Rock', 'Forest', 'Nature']}
                )
                spawned_objects.append(rock)

            # Occasionally add plants (20% chance)
            if random.random() < 0.2:
                plant_offset = unreal.Vector(
                    random.uniform(-150, 150),
                    random.uniform(-150, 150),
                    0
                )
                plant = WF.spawnBlueprintActor(
                    plant_blueprint,
                    location + plant_offset,
                    unreal.Rotator(0, random.uniform(0, 360), 0),
                    properties={'tags': ['Plant', 'Forest', 'Nature']}
                )
                spawned_objects.append(plant)

    print(f"Forest biome complete: {len(spawned_objects)} objects")
    return spawned_objects

# Generate forest at origin
forest = generate_forest_biome(
    unreal.Vector(0, 0, 0),
    radius=3000,
    tree_density=0.4
)
```

### 3. Mountain Range Generator

```python
def generate_mountain_range(
    start_location,
    end_location,
    num_peaks=5,
    peak_height_range=(1000, 3000)
):
    """Generates a mountain range between two points"""

    mountain_blueprint = '/Game/Exploration/Props/Nature/Mountains/Peak'
    rock_blueprint = '/Game/Exploration/Props/Nature/Rocks/MountainRock'

    mountains = []

    # Calculate positions along the line
    for i in range(num_peaks):
        t = i / float(num_peaks - 1) if num_peaks > 1 else 0

        # Interpolate position
        x = start_location.x + (end_location.x - start_location.x) * t
        y = start_location.y + (end_location.y - start_location.y) * t

        # Add some randomness
        x += random.uniform(-500, 500)
        y += random.uniform(-500, 500)

        # Random height
        height = random.uniform(peak_height_range[0], peak_height_range[1])

        location = unreal.Vector(x, y, height)

        # Random scale
        scale_factor = random.uniform(0.8, 1.5)
        scale = unreal.Vector(scale_factor, scale_factor, scale_factor)

        # Spawn mountain
        mountain = WF.spawnBlueprintActor(
            mountain_blueprint,
            location,
            unreal.Rotator(0, random.uniform(0, 360), 0),
            scale,
            properties={'tags': ['Mountain', 'Terrain', f'Peak_{i+1}']}
        )
        mountains.append(mountain)

        # Add rocks around base
        for j in range(random.randint(5, 15)):
            rock_offset = unreal.Vector(
                random.uniform(-800, 800),
                random.uniform(-800, 800),
                random.uniform(-200, 200)
            )

            rock = WF.spawnBlueprintActor(
                rock_blueprint,
                location + rock_offset,
                unreal.Rotator(
                    random.uniform(-30, 30),
                    random.uniform(0, 360),
                    random.uniform(-30, 30)
                ),
                unreal.Vector(
                    random.uniform(0.5, 2.5),
                    random.uniform(0.5, 2.5),
                    random.uniform(0.5, 2.5)
                ),
                properties={'tags': ['Rock', 'Mountain', 'Terrain']}
            )
            mountains.append(rock)

    print(f"Generated mountain range with {num_peaks} peaks")
    return mountains

# Generate mountain range
mountains = generate_mountain_range(
    unreal.Vector(-5000, -5000, 0),
    unreal.Vector(5000, 5000, 0),
    num_peaks=7
)
```

### 4. River System Generator

```python
def generate_river_path(
    start_location,
    end_location,
    width=500,
    segments=20,
    meandering=300
):
    """Generates a winding river from start to end"""

    water_plane_blueprint = '/Game/Exploration/Environment/Water/RiverSegment'

    river_segments = []

    for i in range(segments + 1):
        t = i / float(segments)

        # Linear interpolation
        x = start_location.x + (end_location.x - start_location.x) * t
        y = start_location.y + (end_location.y - start_location.y) * t
        z = start_location.z + (end_location.z - start_location.z) * t

        # Add sine wave for meandering
        perpendicular_offset = math.sin(t * math.pi * 4) * meandering
        angle = math.atan2(
            end_location.y - start_location.y,
            end_location.x - start_location.x
        )

        x += perpendicular_offset * math.sin(angle)
        y += perpendicular_offset * -math.cos(angle)

        location = unreal.Vector(x, y, z)

        # Calculate rotation to next segment
        if i < segments:
            next_t = (i + 1) / float(segments)
            next_x = start_location.x + (end_location.x - start_location.x) * next_t
            next_y = start_location.y + (end_location.y - start_location.y) * next_t

            rotation_yaw = math.degrees(math.atan2(next_y - y, next_x - x))
            rotation = unreal.Rotator(0, rotation_yaw, 0)
        else:
            rotation = unreal.Rotator(0, 0, 0)

        # Spawn river segment
        segment = WF.spawnBlueprintActor(
            water_plane_blueprint,
            location,
            rotation,
            unreal.Vector(1, width / 100, 1),
            properties={'tags': ['River', 'Water', f'Segment_{i}']}
        )
        river_segments.append(segment)

    print(f"Generated river with {len(river_segments)} segments")
    return river_segments

# Generate river
river = generate_river_path(
    unreal.Vector(-8000, -8000, 100),
    unreal.Vector(8000, 8000, 50),
    width=400,
    segments=30,
    meandering=200
)
```

## Points of Interest

### 5. Ancient Ruins Generator

```python
def generate_ancient_ruins(location, ruin_type='temple', size='medium'):
    """Generates procedural ancient ruins"""

    sizes = {
        'small': {'columns': 4, 'radius': 500},
        'medium': {'columns': 8, 'radius': 1000},
        'large': {'columns': 12, 'radius': 1500},
    }

    config = sizes.get(size, sizes['medium'])

    column_blueprint = '/Game/Exploration/Props/Structures/Ancient/Column'
    platform_blueprint = '/Game/Exploration/Props/Structures/Ancient/Platform'
    rubble_blueprint = '/Game/Exploration/Props/Structures/Ancient/Rubble'

    ruins_objects = []

    # Central platform
    platform = WF.spawnBlueprintActor(
        platform_blueprint,
        location,
        unreal.Rotator(0, 0, 0),
        unreal.Vector(config['radius']/100, config['radius']/100, 1),
        properties={'tags': ['Ruins', ruin_type, 'Platform']}
    )
    ruins_objects.append(platform)

    # Columns in a circle
    for i in range(config['columns']):
        angle = (i / float(config['columns'])) * 360

        col_x = location.x + config['radius'] * math.cos(math.radians(angle))
        col_y = location.y + config['radius'] * math.sin(math.radians(angle))

        col_location = unreal.Vector(col_x, col_y, location.z)

        # Some columns broken (30% chance)
        if random.random() < 0.3:
            # Broken column (shorter, tilted)
            height_scale = random.uniform(0.3, 0.7)
            tilt = random.uniform(-15, 15)
            column = WF.spawnBlueprintActor(
                column_blueprint,
                col_location,
                unreal.Rotator(tilt, angle, 0),
                unreal.Vector(1, 1, height_scale),
                properties={'tags': ['Ruins', ruin_type, 'Column', 'Broken']}
            )
        else:
            # Intact column
            column = WF.spawnBlueprintActor(
                column_blueprint,
                col_location,
                unreal.Rotator(0, angle, 0),
                unreal.Vector(1, 1, 1),
                properties={'tags': ['Ruins', ruin_type, 'Column', 'Intact']}
            )

        ruins_objects.append(column)

    # Add scattered rubble
    rubble_count = random.randint(10, 20)
    for i in range(rubble_count):
        angle = random.uniform(0, 360)
        distance = random.uniform(config['radius'] * 0.5, config['radius'] * 1.5)

        rubble_x = location.x + distance * math.cos(math.radians(angle))
        rubble_y = location.y + distance * math.sin(math.radians(angle))

        rubble_location = unreal.Vector(rubble_x, rubble_y, location.z)

        rubble = WF.spawnBlueprintActor(
            rubble_blueprint,
            rubble_location,
            unreal.Rotator(
                random.uniform(-30, 30),
                random.uniform(0, 360),
                random.uniform(-30, 30)
            ),
            unreal.Vector(
                random.uniform(0.5, 2.0),
                random.uniform(0.5, 2.0),
                random.uniform(0.5, 2.0)
            ),
            properties={'tags': ['Ruins', ruin_type, 'Rubble']}
        )
        ruins_objects.append(rubble)

    print(f"Generated {ruin_type} ruins with {len(ruins_objects)} objects")
    return ruins_objects

# Generate ruins
ruins = generate_ancient_ruins(
    unreal.Vector(2000, 2000, 0),
    ruin_type='temple',
    size='large'
)
```

### 6. Collectible Placement System

```python
def place_collectibles(
    region_bounds,
    collectible_types,
    total_count=50,
    clustering=True
):
    """
    Places collectibles across the map
    region_bounds: (min_x, max_x, min_y, max_y)
    collectible_types: list of (blueprint_path, spawn_chance)
    """

    min_x, max_x, min_y, max_y = region_bounds

    collectibles = []

    # Generate cluster centers if clustering enabled
    if clustering:
        cluster_count = max(3, total_count // 10)
        cluster_centers = []

        for i in range(cluster_count):
            center = unreal.Vector(
                random.uniform(min_x, max_x),
                random.uniform(min_y, max_y),
                0
            )
            cluster_centers.append(center)

    for i in range(total_count):
        # Choose collectible type based on spawn chance
        rand = random.random()
        cumulative = 0
        selected_blueprint = collectible_types[0][0]

        for blueprint, chance in collectible_types:
            cumulative += chance
            if rand <= cumulative:
                selected_blueprint = blueprint
                break

        # Determine location
        if clustering and random.random() < 0.7:  # 70% near clusters
            cluster = random.choice(cluster_centers)
            location = unreal.Vector(
                cluster.x + random.uniform(-1000, 1000),
                cluster.y + random.uniform(-1000, 1000),
                random.uniform(0, 200)
            )
        else:
            location = unreal.Vector(
                random.uniform(min_x, max_x),
                random.uniform(min_y, max_y),
                random.uniform(0, 200)
            )

        # Spawn collectible
        collectible = WF.spawnBlueprintActor(
            selected_blueprint,
            location,
            unreal.Rotator(0, random.uniform(0, 360), 0),
            properties={'tags': ['Collectible', 'Pickup', f'Item_{i}']}
        )
        collectibles.append(collectible)

    print(f"Placed {len(collectibles)} collectibles")
    return collectibles

# Place various collectibles
collectible_types = [
    ('/Game/Exploration/Collectibles/Artifacts/Coin', 0.5),      # 50% coins
    ('/Game/Exploration/Collectibles/Artifacts/Gem', 0.3),       # 30% gems
    ('/Game/Exploration/Collectibles/Artifacts/Relic', 0.15),    # 15% relics
    ('/Game/Exploration/Collectibles/Secrets/Secret', 0.05),     # 5% secrets
]

collectibles = place_collectibles(
    region_bounds=(-10000, 10000, -10000, 10000),
    collectible_types=collectible_types,
    total_count=100,
    clustering=True
)
```

### 7. Fast Travel Point System

```python
def create_fast_travel_network(locations_dict):
    """
    Creates fast travel points with discoverable markers
    locations_dict: {'Name': (x, y, z)}
    """

    fast_travel_blueprint = '/Game/Exploration/Blueprints/FastTravel/TravelPoint'
    marker_blueprint = '/Game/Exploration/Blueprints/FastTravel/MapMarker'

    travel_points = []

    for name, (x, y, z) in locations_dict.items():
        location = unreal.Vector(x, y, z)

        # Spawn fast travel point
        travel_point = WF.spawnBlueprintActor(
            fast_travel_blueprint,
            location,
            properties={
                'tags': ['FastTravel', 'POI', name],
                'display_name': name,
            }
        )
        travel_points.append(travel_point)

        # Add visible marker above
        marker_location = unreal.Vector(x, y, z + 500)
        marker = WF.spawnBlueprintActor(
            marker_blueprint,
            marker_location,
            properties={'tags': ['MapMarker', name]}
        )
        travel_points.append(marker)

    print(f"Created {len(locations_dict)} fast travel points")
    return travel_points

# Create travel network
travel_locations = {
    'Starting Village': (0, 0, 100),
    'Ancient Temple': (5000, 5000, 200),
    'Mountain Peak': (3000, -3000, 2000),
    'Forest Clearing': (-4000, 2000, 150),
    'Desert Oasis': (6000, -2000, 50),
    'Coastal Port': (-6000, -6000, 10),
}

travel_network = create_fast_travel_network(travel_locations)
```

## Wildlife and Ecosystem

### 8. Wildlife Spawning System

```python
def populate_wildlife(biome_type, center, radius=5000, animal_density=0.05):
    """Spawns wildlife appropriate for the biome"""

    # Define animals per biome
    biome_animals = {
        'forest': [
            ('/Game/Exploration/Wildlife/Animals/Deer', 0.4),
            ('/Game/Exploration/Wildlife/Animals/Rabbit', 0.3),
            ('/Game/Exploration/Wildlife/Animals/Bear', 0.1),
            ('/Game/Exploration/Wildlife/Animals/Wolf', 0.2),
        ],
        'desert': [
            ('/Game/Exploration/Wildlife/Animals/Lizard', 0.5),
            ('/Game/Exploration/Wildlife/Animals/Snake', 0.3),
            ('/Game/Exploration/Wildlife/Animals/Scorpion', 0.2),
        ],
        'mountain': [
            ('/Game/Exploration/Wildlife/Animals/Mountain_Goat', 0.5),
            ('/Game/Exploration/Wildlife/Animals/Eagle', 0.3),
            ('/Game/Exploration/Wildlife/Animals/Mountain_Lion', 0.2),
        ],
    }

    if biome_type not in biome_animals:
        print(f"Unknown biome type: {biome_type}")
        return []

    animals_config = biome_animals[biome_type]

    # Calculate count
    area = math.pi * radius * radius
    animal_count = int(area * animal_density / 10000)

    animals = []

    for i in range(animal_count):
        # Random position
        angle = random.uniform(0, 360)
        distance = random.uniform(0, radius)

        x = center.x + distance * math.cos(math.radians(angle))
        y = center.y + distance * math.sin(math.radians(angle))

        location = unreal.Vector(x, y, center.z)

        # Select animal type
        rand = random.random()
        cumulative = 0
        selected_blueprint = animals_config[0][0]

        for blueprint, chance in animals_config:
            cumulative += chance
            if rand <= cumulative:
                selected_blueprint = blueprint
                break

        # Spawn animal
        animal = WF.spawnBlueprintActor(
            selected_blueprint,
            location,
            unreal.Rotator(0, random.uniform(0, 360), 0),
            properties={'tags': ['Wildlife', biome_type, 'Animal']}
        )
        animals.append(animal)

    print(f"Populated {biome_type} with {len(animals)} animals")
    return animals

# Populate forest with wildlife
forest_wildlife = populate_wildlife(
    'forest',
    unreal.Vector(0, 0, 0),
    radius=3000,
    animal_density=0.08
)
```

## Custom Editor Tools

### 9. World Generation Tool

```python
# Save as: Content/Python/QtWindows/WorldGenerator.py

import unreal
from PySide import QtGui
from PythonLibraries import WorldFunctions as WF

class WorldGenerator(QtGui.QWidget):
    def __init__(self, parent=None):
        super(WorldGenerator, self).__init__(parent)
        self.aboutToClose = None
        self.setWindowTitle("Exploration World Generator")
        self.setGeometry(100, 100, 500, 600)

        layout = QtGui.QVBoxLayout()

        # Title
        title = QtGui.QLabel("Procedural World Generator")
        title.setStyleSheet("font-size: 16px; font-weight: bold;")
        layout.addWidget(title)

        # Biome selection
        layout.addWidget(QtGui.QLabel("Biome Type:"))
        self.biome_combo = QtGui.QComboBox()
        self.biome_combo.addItems(['Forest', 'Desert', 'Mountains', 'Mixed'])
        layout.addWidget(self.biome_combo)

        # Size
        layout.addWidget(QtGui.QLabel("World Size (radius in meters):"))
        self.size_spin = QtGui.QSpinBox()
        self.size_spin.setRange(1000, 50000)
        self.size_spin.setValue(5000)
        self.size_spin.setSingleStep(1000)
        layout.addWidget(self.size_spin)

        # Density
        layout.addWidget(QtGui.QLabel("Object Density:"))
        self.density_slider = QtGui.QSlider(QtCore.Qt.Horizontal)
        self.density_slider.setRange(1, 10)
        self.density_slider.setValue(5)
        self.density_label = QtGui.QLabel("Medium")
        layout.addWidget(self.density_slider)
        layout.addWidget(self.density_label)
        self.density_slider.valueChanged.connect(self.updateDensityLabel)

        # Features checkboxes
        layout.addWidget(QtGui.QLabel("Include Features:"))
        self.check_ruins = QtGui.QCheckBox("Ancient Ruins")
        self.check_ruins.setChecked(True)
        layout.addWidget(self.check_ruins)

        self.check_wildlife = QtGui.QCheckBox("Wildlife")
        self.check_wildlife.setChecked(True)
        layout.addWidget(self.check_wildlife)

        self.check_collectibles = QtGui.QCheckBox("Collectibles")
        self.check_collectibles.setChecked(True)
        layout.addWidget(self.check_collectibles)

        self.check_water = QtGui.QCheckBox("Rivers/Lakes")
        self.check_water.setChecked(False)
        layout.addWidget(self.check_water)

        # Buttons
        btn_layout = QtGui.QHBoxLayout()

        self.btn_generate = QtGui.QPushButton("Generate World")
        self.btn_generate.clicked.connect(self.generateWorld)
        btn_layout.addWidget(self.btn_generate)

        self.btn_clear = QtGui.QPushButton("Clear All")
        self.btn_clear.clicked.connect(self.clearWorld)
        btn_layout.addWidget(self.btn_clear)

        layout.addLayout(btn_layout)

        # Progress
        self.progress = QtGui.QProgressBar()
        layout.addWidget(self.progress)

        # Status
        self.status_label = QtGui.QLabel("Ready to generate")
        layout.addWidget(self.status_label)

        self.setLayout(layout)

    def updateDensityLabel(self):
        value = self.density_slider.value()
        labels = {1: "Very Low", 3: "Low", 5: "Medium", 7: "High", 9: "Very High"}
        self.density_label.setText(labels.get(value, "Medium"))

    def generateWorld(self):
        self.status_label.setText("Generating world...")
        self.btn_generate.setEnabled(False)

        biome = self.biome_combo.currentText().lower()
        radius = self.size_spin.value()
        density = self.density_slider.value() / 10.0

        center = unreal.Vector(0, 0, 0)

        # Import generation functions (simplified - would import from actual module)
        # generate_forest_biome(center, radius, density, True)

        # Example generation
        object_count = 0

        if biome == 'forest':
            # Would call: generate_forest_biome()
            object_count += 100
        elif biome == 'mountains':
            # Would call: generate_mountain_range()
            object_count += 50

        if self.check_ruins.isChecked():
            # Would call: generate_ancient_ruins()
            object_count += 20

        if self.check_wildlife.isChecked():
            # Would call: populate_wildlife()
            object_count += 30

        if self.check_collectibles.isChecked():
            # Would call: place_collectibles()
            object_count += 50

        self.status_label.setText(f"World generated! {object_count} objects created")
        self.btn_generate.setEnabled(True)

    def clearWorld(self):
        # Clear all generated objects
        tags_to_clear = ['Tree', 'Rock', 'Mountain', 'Wildlife', 'Collectible', 'Ruins']

        total_cleared = 0
        for tag in tags_to_clear:
            actors = WF.getAllActors(actor_tag=tag)
            for actor in actors:
                actor.destroy_actor()
            total_cleared += len(actors)

        self.status_label.setText(f"Cleared {total_cleared} objects")

    def closeEvent(self, event):
        if self.aboutToClose:
            self.aboutToClose(self)
        event.accept()
```

## Complete Workflows

### 10. Full Open World Generation

```python
def create_complete_exploration_world(world_name="ExplorationWorld"):
    """Generates a complete open world with all features"""

    print(f"Creating {world_name}...")

    # Setup structure
    setup_exploration_project()

    center = unreal.Vector(0, 0, 0)

    # 1. Generate forest biome (main area)
    print("Generating forest...")
    forest = generate_forest_biome(center, radius=4000, tree_density=0.35)

    # 2. Add mountain range
    print("Generating mountains...")
    mountains = generate_mountain_range(
        unreal.Vector(-8000, -8000, 0),
        unreal.Vector(8000, 8000, 0),
        num_peaks=6
    )

    # 3. Add river
    print("Generating river...")
    river = generate_river_path(
        unreal.Vector(-10000, 5000, 150),
        unreal.Vector(10000, -5000, 50),
        width=500,
        segments=40
    )

    # 4. Place ruins
    print("Creating ancient ruins...")
    ruin_locations = [
        (unreal.Vector(3000, 3000, 0), 'large'),
        (unreal.Vector(-4000, 4000, 0), 'medium'),
        (unreal.Vector(5000, -3000, 0), 'small'),
    ]

    for location, size in ruin_locations:
        generate_ancient_ruins(location, 'temple', size)

    # 5. Place collectibles
    print("Placing collectibles...")
    collectible_types = [
        ('/Game/Exploration/Collectibles/Artifacts/Coin', 0.5),
        ('/Game/Exploration/Collectibles/Artifacts/Gem', 0.3),
        ('/Game/Exploration/Collectibles/Artifacts/Relic', 0.15),
        ('/Game/Exploration/Collectibles/Secrets/Secret', 0.05),
    ]

    place_collectibles(
        region_bounds=(-8000, 8000, -8000, 8000),
        collectible_types=collectible_types,
        total_count=150,
        clustering=True
    )

    # 6. Add wildlife
    print("Populating wildlife...")
    populate_wildlife('forest', center, radius=4000, animal_density=0.06)

    # 7. Create fast travel network
    print("Setting up fast travel...")
    travel_locations = {
        'Village Center': (0, 0, 100),
        'Mountain Shrine': (5000, 5000, 1500),
        'Riverside Camp': (0, -3000, 60),
        'Ancient Temple': (3000, 3000, 100),
    }
    create_fast_travel_network(travel_locations)

    # 8. Save everything
    print("Saving world...")
    AF.saveDirectory('/Game/Exploration', recursive=True)

    # 9. Set camera for overview
    EF.setViewportLocationAndRotation(
        unreal.Vector(0, -10000, 8000),
        unreal.Rotator(-40, 90, 0),
        0
    )

    print(f"{world_name} generation complete!")

create_complete_exploration_world("OpenWorld_01")
```

## Best Practices

1. **Organize with Tags**: Use comprehensive tagging
   - `['Tree', 'Oak', 'Forest', 'Nature']`
   - `['Collectible', 'Rare', 'Artifact', 'Temple']`

2. **Performance**: Use LOD and culling for large worlds

3. **Procedural Variation**: Always add randomness to avoid repetition

4. **Clustering**: Group related objects for realistic distribution

5. **Height Variation**: Account for terrain height in spawning

## Next Steps

- Implement terrain height sampling
- Create dungeon generator
- Build quest system
- Add weather system
- Implement day/night cycle
- Create climbing system
- Build discovery/fog of war
- Add environmental puzzles

---

**See Also:**
- [Main Tour](../tour/README.md)
- [Core Modules Guide](../tour/03-core-modules.md)
- [Examples](../tour/06-examples.md)
