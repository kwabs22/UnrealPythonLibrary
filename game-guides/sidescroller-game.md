# Sidescroller Game Implementation Guide

This guide demonstrates how to use UnrealPythonLibrary to create 2D sidescrolling platformers with procedural level generation, enemies, and power-ups.

## Project Setup

### 1. Create Project Structure

```python
import unreal
from PythonLibraries import AssetFunctions as AF
from PythonLibraries import WorldFunctions as WF
from PythonLibraries import EditorFunctions as EF
import random

def setup_sidescroller_project():
    """Creates organized folder structure for a sidescroller game"""

    folders = [
        # Characters
        '/Game/Sidescroller/Characters/Player',
        '/Game/Sidescroller/Characters/Player/Animations',
        '/Game/Sidescroller/Characters/Enemies',
        '/Game/Sidescroller/Characters/Enemies/Types',
        '/Game/Sidescroller/Characters/Bosses',

        # Levels
        '/Game/Sidescroller/Levels/World1',
        '/Game/Sidescroller/Levels/World2',
        '/Game/Sidescroller/Levels/World3',
        '/Game/Sidescroller/Levels/Tutorial',

        # Platforms and Tiles
        '/Game/Sidescroller/Platforms/Ground',
        '/Game/Sidescroller/Platforms/Moving',
        '/Game/Sidescroller/Platforms/Falling',
        '/Game/Sidescroller/Platforms/Ice',

        # Hazards
        '/Game/Sidescroller/Hazards/Spikes',
        '/Game/Sidescroller/Hazards/Lava',
        '/Game/Sidescroller/Hazards/Saws',
        '/Game/Sidescroller/Hazards/Pits',

        # Collectibles
        '/Game/Sidescroller/Collectibles/Coins',
        '/Game/Sidescroller/Collectibles/PowerUps',
        '/Game/Sidescroller/Collectibles/HealthPickups',
        '/Game/Sidescroller/Collectibles/Special',

        # Props
        '/Game/Sidescroller/Props/Decorative',
        '/Game/Sidescroller/Props/Interactive',
        '/Game/Sidescroller/Props/Destructible',

        # UI
        '/Game/Sidescroller/UI/HUD',
        '/Game/Sidescroller/UI/Menus',
        '/Game/Sidescroller/UI/Lives',

        # VFX
        '/Game/Sidescroller/VFX/JumpDust',
        '/Game/Sidescroller/VFX/Explosions',
        '/Game/Sidescroller/VFX/Powerup',

        # Blueprints
        '/Game/Sidescroller/Blueprints/GameModes',
        '/Game/Sidescroller/Blueprints/Mechanics',
    ]

    for folder in folders:
        AF.createDirectory(folder)

    # Color-code folders
    AF.setDirectoryColor('/Game/Sidescroller/Characters', unreal.LinearColor(0, 1, 0, 1))       # Green
    AF.setDirectoryColor('/Game/Sidescroller/Platforms', unreal.LinearColor(0.6, 0.3, 0, 1))    # Brown
    AF.setDirectoryColor('/Game/Sidescroller/Hazards', unreal.LinearColor(1, 0, 0, 1))          # Red
    AF.setDirectoryColor('/Game/Sidescroller/Collectibles', unreal.LinearColor(1, 1, 0, 1))     # Yellow
    AF.setDirectoryColor('/Game/Sidescroller/Levels', unreal.LinearColor(0, 0.5, 1, 1))         # Blue

    print("Sidescroller project structure created!")

setup_sidescroller_project()
```

## Level Generation

### 2. Basic Platform Generator

```python
def generate_platform_level(
    level_length=100,
    tile_size=100,
    ground_height=0,
    platform_density=0.3
):
    """Generates a basic sidescroller level with platforms"""

    ground_tile_bp = '/Game/Sidescroller/Platforms/Ground/GroundTile'
    platform_bp = '/Game/Sidescroller/Platforms/Ground/Platform'

    spawned_objects = []

    # 1. Generate ground (base level)
    print(f"Generating ground ({level_length} tiles)...")
    for x in range(level_length):
        location = unreal.Vector(x * tile_size, 0, ground_height)

        ground_tile = WF.spawnBlueprintActor(
            ground_tile_bp,
            location,
            properties={'tags': ['Ground', 'Platform', f'Tile_{x}']}
        )
        spawned_objects.append(ground_tile)

    # 2. Generate floating platforms
    print("Generating floating platforms...")

    # Divide level into sections for platform placement
    section_width = 5  # Platforms every 5 tiles
    num_sections = level_length // section_width

    for section in range(num_sections):
        # Random chance to spawn platform
        if random.random() < platform_density:
            # Random position within section
            x_pos = (section * section_width + random.randint(1, section_width - 1)) * tile_size

            # Random height (200-600 units above ground)
            y_pos = 0
            z_pos = ground_height + random.randint(200, 600)

            # Random width (1-4 tiles)
            platform_width = random.randint(1, 4)

            for i in range(platform_width):
                location = unreal.Vector(x_pos + (i * tile_size), y_pos, z_pos)

                platform = WF.spawnBlueprintActor(
                    platform_bp,
                    location,
                    properties={
                        'tags': ['Platform', 'Floating', f'Section_{section}']
                    }
                )
                spawned_objects.append(platform)

    print(f"Level generated: {len(spawned_objects)} objects")
    return spawned_objects

# Generate basic level
level = generate_platform_level(level_length=150, platform_density=0.4)
```

### 3. Advanced Level Generator with Patterns

```python
def generate_advanced_level(level_length=100, difficulty='medium'):
    """Generates a level with challenge patterns"""

    tile_size = 100
    ground_height = 0

    # Define difficulty settings
    difficulty_settings = {
        'easy': {
            'gap_frequency': 0.1,
            'gap_size_range': (1, 2),
            'hazard_frequency': 0.05,
            'enemy_frequency': 0.1,
        },
        'medium': {
            'gap_frequency': 0.15,
            'gap_size_range': (2, 3),
            'hazard_frequency': 0.1,
            'enemy_frequency': 0.15,
        },
        'hard': {
            'gap_frequency': 0.2,
            'gap_size_range': (2, 4),
            'hazard_frequency': 0.15,
            'enemy_frequency': 0.2,
        },
    }

    settings = difficulty_settings.get(difficulty, difficulty_settings['medium'])

    ground_tile_bp = '/Game/Sidescroller/Platforms/Ground/GroundTile'
    platform_bp = '/Game/Sidescroller/Platforms/Ground/Platform'
    spike_bp = '/Game/Sidescroller/Hazards/Spikes/SpikeRow'
    coin_bp = '/Game/Sidescroller/Collectibles/Coins/Coin'
    enemy_bp = '/Game/Sidescroller/Characters/Enemies/Types/BasicEnemy'

    spawned_objects = []
    i = 0

    while i < level_length:
        x_pos = i * tile_size

        # Randomly create gaps
        if random.random() < settings['gap_frequency']:
            gap_size = random.randint(*settings['gap_size_range'])

            # Add coins over the gap
            for g in range(gap_size):
                coin_x = (i + g + 0.5) * tile_size
                coin_z = ground_height + 300

                for coin_layer in range(random.randint(1, 3)):
                    coin = WF.spawnBlueprintActor(
                        coin_bp,
                        unreal.Vector(coin_x, 0, coin_z + (coin_layer * 100)),
                        properties={'tags': ['Coin', 'Collectible', 'Gap']}
                    )
                    spawned_objects.append(coin)

            i += gap_size
            continue

        # Place ground tile
        ground_tile = WF.spawnBlueprintActor(
            ground_tile_bp,
            unreal.Vector(x_pos, 0, ground_height),
            properties={'tags': ['Ground', 'Platform']}
        )
        spawned_objects.append(ground_tile)

        # Add hazards
        if random.random() < settings['hazard_frequency']:
            spike = WF.spawnBlueprintActor(
                spike_bp,
                unreal.Vector(x_pos, 0, ground_height + 50),
                properties={'tags': ['Hazard', 'Spike']}
            )
            spawned_objects.append(spike)

        # Add enemies
        if random.random() < settings['enemy_frequency']:
            enemy = WF.spawnBlueprintActor(
                enemy_bp,
                unreal.Vector(x_pos, 0, ground_height + 100),
                properties={'tags': ['Enemy', 'AI']}
            )
            spawned_objects.append(enemy)

        # Add coins above platform occasionally
        if random.random() < 0.3:
            coin = WF.spawnBlueprintActor(
                coin_bp,
                unreal.Vector(x_pos, 0, ground_height + 200),
                properties={'tags': ['Coin', 'Collectible']}
            )
            spawned_objects.append(coin)

        i += 1

    print(f"Advanced level ({difficulty}) generated: {len(spawned_objects)} objects")
    return spawned_objects

# Generate challenging level
level = generate_advanced_level(level_length=200, difficulty='hard')
```

### 4. Vertical Climbing Section

```python
def generate_climbing_section(
    start_x,
    start_z,
    height=1000,
    num_platforms=10
):
    """Generates a vertical climbing challenge"""

    platform_bp = '/Game/Sidescroller/Platforms/Ground/Platform'
    coin_bp = '/Game/Sidescroller/Collectibles/Coins/Coin'

    platforms = []

    current_z = start_z
    current_x = start_x

    for i in range(num_platforms):
        # Alternate left and right
        if i % 2 == 0:
            current_x += random.randint(100, 300)
        else:
            current_x += random.randint(-300, -100)

        # Increase height
        current_z += height / num_platforms

        # Platform width (1-3 tiles)
        width = random.randint(1, 3)

        for w in range(width):
            platform = WF.spawnBlueprintActor(
                platform_bp,
                unreal.Vector(current_x + (w * 100), 0, current_z),
                properties={'tags': ['Platform', 'Climbing', f'Layer_{i}']}
            )
            platforms.append(platform)

        # Add coin above platform
        coin = WF.spawnBlueprintActor(
            coin_bp,
            unreal.Vector(current_x + 50, 0, current_z + 150),
            properties={'tags': ['Coin', 'Climbing']}
        )
        platforms.append(coin)

    print(f"Climbing section: {num_platforms} platforms")
    return platforms

# Add climbing section
climbing = generate_climbing_section(
    start_x=5000,
    start_z=0,
    height=2000,
    num_platforms=15
)
```

### 5. Moving Platform System

```python
def create_moving_platforms(
    positions,
    movement_pattern='horizontal'
):
    """
    Creates moving platforms
    positions: list of (x, y, z, distance, speed)
    movement_pattern: 'horizontal', 'vertical', 'circular'
    """

    moving_platform_bp = '/Game/Sidescroller/Platforms/Moving/MovingPlatform'

    platforms = []

    for i, (x, y, z, distance, speed) in enumerate(positions):
        platform = WF.spawnBlueprintActor(
            moving_platform_bp,
            unreal.Vector(x, y, z),
            properties={
                'tags': ['Platform', 'Moving', movement_pattern],
                'movement_pattern': movement_pattern,
                'movement_distance': distance,
                'movement_speed': speed,
            }
        )
        platforms.append(platform)

    print(f"Created {len(platforms)} moving platforms")
    return platforms

# Create horizontal moving platforms
moving_platform_configs = [
    (3000, 0, 300, 500, 100),  # x, y, z, distance, speed
    (4000, 0, 400, 600, 150),
    (5000, 0, 500, 400, 80),
]

moving_platforms = create_moving_platforms(
    moving_platform_configs,
    movement_pattern='horizontal'
)
```

## Enemy and Hazard Placement

### 6. Enemy Patrol System

```python
def setup_enemy_patrols(
    level_bounds,
    enemy_type='basic',
    patrol_count=10
):
    """Sets up enemy patrols with waypoints"""

    enemy_blueprint = f'/Game/Sidescroller/Characters/Enemies/Types/{enemy_type.capitalize()}Enemy'
    waypoint_blueprint = '/Game/Sidescroller/Blueprints/AI/PatrolWaypoint'

    min_x, max_x = level_bounds

    patrols = []

    for i in range(patrol_count):
        # Random patrol start position
        patrol_x = random.randint(min_x, max_x - 500)
        patrol_z = 100  # Just above ground

        # Create patrol waypoints (left and right)
        waypoint_distance = random.randint(200, 800)

        waypoint_left = WF.spawnBlueprintActor(
            waypoint_blueprint,
            unreal.Vector(patrol_x, 0, patrol_z),
            properties={'tags': ['Waypoint', f'Patrol_{i}', 'Left']}
        )

        waypoint_right = WF.spawnBlueprintActor(
            waypoint_blueprint,
            unreal.Vector(patrol_x + waypoint_distance, 0, patrol_z),
            properties={'tags': ['Waypoint', f'Patrol_{i}', 'Right']}
        )

        # Spawn enemy at midpoint
        enemy_x = patrol_x + (waypoint_distance / 2)

        enemy = WF.spawnBlueprintActor(
            enemy_blueprint,
            unreal.Vector(enemy_x, 0, patrol_z),
            properties={
                'tags': ['Enemy', enemy_type, f'Patrol_{i}'],
                'patrol_id': i,
            }
        )

        patrols.append({
            'enemy': enemy,
            'waypoints': [waypoint_left, waypoint_right]
        })

    print(f"Created {len(patrols)} enemy patrols")
    return patrols

# Setup patrols
patrols = setup_enemy_patrols(
    level_bounds=(0, 15000),
    enemy_type='basic',
    patrol_count=15
)
```

### 7. Hazard Patterns

```python
def create_hazard_gauntlet(
    start_x,
    length=20,
    hazard_type='spike'
):
    """Creates a section filled with hazards"""

    hazard_blueprints = {
        'spike': '/Game/Sidescroller/Hazards/Spikes/SpikeRow',
        'saw': '/Game/Sidescroller/Hazards/Saws/RotatingSaw',
        'lava': '/Game/Sidescroller/Hazards/Lava/LavaPool',
    }

    hazard_bp = hazard_blueprints.get(hazard_type, hazard_blueprints['spike'])
    platform_bp = '/Game/Sidescroller/Platforms/Ground/Platform'

    tile_size = 100
    hazards = []

    for i in range(length):
        x_pos = start_x + (i * tile_size)

        # Create pattern: hazard, platform, hazard, platform, etc.
        if i % 3 == 0:
            # Safe platform
            platform = WF.spawnBlueprintActor(
                platform_bp,
                unreal.Vector(x_pos, 0, 200),
                properties={'tags': ['Platform', 'Safe']}
            )
            hazards.append(platform)
        else:
            # Hazard on ground
            hazard = WF.spawnBlueprintActor(
                hazard_bp,
                unreal.Vector(x_pos, 0, 0),
                properties={'tags': ['Hazard', hazard_type]}
            )
            hazards.append(hazard)

    print(f"Created hazard gauntlet: {len(hazards)} objects")
    return hazards

# Create spike gauntlet
spike_section = create_hazard_gauntlet(
    start_x=8000,
    length=30,
    hazard_type='spike'
)
```

## Collectibles and Power-Ups

### 8. Coin Trail Generator

```python
def create_coin_trail(
    start_pos,
    end_pos,
    coin_spacing=100,
    pattern='straight'
):
    """Creates a trail of coins between two points"""

    coin_bp = '/Game/Sidescroller/Collectibles/Coins/Coin'

    distance = unreal.Vector.distance(start_pos, end_pos)
    num_coins = int(distance / coin_spacing)

    coins = []

    for i in range(num_coins + 1):
        t = i / float(num_coins) if num_coins > 0 else 0

        # Linear interpolation
        x = start_pos.x + (end_pos.x - start_pos.x) * t
        y = start_pos.y + (end_pos.y - start_pos.y) * t
        z = start_pos.z + (end_pos.z - start_pos.z) * t

        # Add pattern variation
        if pattern == 'wave':
            z += math.sin(t * math.pi * 4) * 100
        elif pattern == 'arc':
            z += math.sin(t * math.pi) * 200

        location = unreal.Vector(x, y, z)

        coin = WF.spawnBlueprintActor(
            coin_bp,
            location,
            properties={'tags': ['Coin', 'Trail', pattern]}
        )
        coins.append(coin)

    print(f"Created coin trail ({pattern}): {len(coins)} coins")
    return coins

# Create wave pattern coin trail
import math

coin_trail = create_coin_trail(
    unreal.Vector(2000, 0, 300),
    unreal.Vector(4000, 0, 500),
    coin_spacing=80,
    pattern='wave'
)
```

### 9. Power-Up Placement

```python
def place_powerups(level_bounds, powerup_types, total_count=10):
    """Places power-ups throughout the level"""

    min_x, max_x = level_bounds

    powerups = []

    for i in range(total_count):
        # Random position
        x = random.randint(min_x, max_x)
        z = random.randint(200, 600)  # Above ground

        # Select random power-up type
        powerup_type, blueprint = random.choice(powerup_types)

        powerup = WF.spawnBlueprintActor(
            blueprint,
            unreal.Vector(x, 0, z),
            properties={'tags': ['PowerUp', powerup_type, 'Collectible']}
        )
        powerups.append(powerup)

    print(f"Placed {len(powerups)} power-ups")
    return powerups

# Place various power-ups
powerup_types = [
    ('Speed', '/Game/Sidescroller/Collectibles/PowerUps/SpeedBoost'),
    ('Jump', '/Game/Sidescroller/Collectibles/PowerUps/DoubleJump'),
    ('Invincibility', '/Game/Sidescroller/Collectibles/PowerUps/StarPower'),
    ('Health', '/Game/Sidescroller/Collectibles/HealthPickups/HealthHeart'),
]

powerups = place_powerups(
    level_bounds=(0, 15000),
    powerup_types=powerup_types,
    total_count=20
)
```

## Boss Arena

### 10. Boss Fight Arena Generator

```python
def create_boss_arena(center_x, arena_width=20, arena_height=10):
    """Creates a boss fight arena"""

    tile_size = 100
    ground_tile_bp = '/Game/Sidescroller/Platforms/Ground/GroundTile'
    wall_bp = '/Game/Sidescroller/Props/Decorative/Wall'
    platform_bp = '/Game/Sidescroller/Platforms/Ground/Platform'
    boss_bp = '/Game/Sidescroller/Characters/Bosses/Boss1'

    arena_objects = []

    # 1. Create floor
    for x in range(arena_width):
        location = unreal.Vector(center_x + (x * tile_size), 0, 0)

        floor_tile = WF.spawnBlueprintActor(
            ground_tile_bp,
            location,
            properties={'tags': ['BossArena', 'Floor']}
        )
        arena_objects.append(floor_tile)

    # 2. Create walls on sides
    for z in range(arena_height):
        # Left wall
        left_wall = WF.spawnBlueprintActor(
            wall_bp,
            unreal.Vector(center_x, 0, z * tile_size),
            properties={'tags': ['BossArena', 'Wall', 'Left']}
        )
        arena_objects.append(left_wall)

        # Right wall
        right_wall = WF.spawnBlueprintActor(
            wall_bp,
            unreal.Vector(center_x + (arena_width * tile_size), 0, z * tile_size),
            properties={'tags': ['BossArena', 'Wall', 'Right']}
        )
        arena_objects.append(right_wall)

    # 3. Add platforms for player
    platform_configs = [
        (center_x + 300, 200),
        (center_x + arena_width * tile_size - 300, 200),
        (center_x + (arena_width * tile_size / 2), 400),
    ]

    for x, z in platform_configs:
        for i in range(3):  # 3 tiles wide
            platform = WF.spawnBlueprintActor(
                platform_bp,
                unreal.Vector(x + (i * tile_size), 0, z),
                properties={'tags': ['BossArena', 'Platform']}
            )
            arena_objects.append(platform)

    # 4. Spawn boss at center
    boss_x = center_x + (arena_width * tile_size / 2)
    boss = WF.spawnBlueprintActor(
        boss_bp,
        unreal.Vector(boss_x, 0, 150),
        properties={'tags': ['Boss', 'Enemy']}
    )
    arena_objects.append(boss)

    print(f"Boss arena created: {len(arena_objects)} objects")
    return arena_objects

# Create boss arena
boss_arena = create_boss_arena(center_x=20000, arena_width=25, arena_height=12)
```

## Camera Setup

### 11. Sidescroller Camera Configuration

```python
def setup_sidescroller_camera(level_start_x=0, level_height=1000):
    """Sets up optimal camera for 2D sidescroller"""

    # Position camera to the side for 2D view
    camera_x = level_start_x + 500
    camera_y = -2000  # Distance from gameplay plane
    camera_z = level_height / 2

    camera_location = unreal.Vector(camera_x, camera_y, camera_z)
    camera_rotation = unreal.Rotator(0, 90, 0)  # Looking at the side

    EF.setViewportLocationAndRotation(
        camera_location,
        camera_rotation,
        0
    )

    print(f"Camera positioned for sidescroller view")

setup_sidescroller_camera(level_start_x=0, level_height=800)
```

## Complete Workflows

### 12. Full Level Generator

```python
def create_complete_sidescroller_level(
    world_name="World1-1",
    difficulty='medium',
    length=200
):
    """Generates a complete sidescroller level"""

    print(f"Generating {world_name}...")

    # Setup project
    setup_sidescroller_project()

    # 1. Generate main platforming section
    print("Generating main level...")
    main_level = generate_advanced_level(
        level_length=length,
        difficulty=difficulty
    )

    # 2. Add climbing section midway
    print("Adding climbing challenge...")
    climbing = generate_climbing_section(
        start_x=length * 50,  # Halfway through
        start_z=0,
        height=1500,
        num_platforms=12
    )

    # 3. Add moving platforms
    print("Creating moving platforms...")
    moving_configs = [
        (length * 30, 0, 300, 400, 100),
        (length * 70, 0, 400, 500, 120),
    ]
    moving_platforms = create_moving_platforms(
        moving_configs,
        movement_pattern='horizontal'
    )

    # 4. Setup enemy patrols
    print("Placing enemies...")
    patrols = setup_enemy_patrols(
        level_bounds=(0, length * 100),
        enemy_type='basic',
        patrol_count=int(length * 0.1)  # 10% of level length
    )

    # 5. Add hazard sections
    print("Creating hazard gauntlets...")
    spike_section = create_hazard_gauntlet(
        start_x=length * 80,
        length=20,
        hazard_type='spike'
    )

    # 6. Place collectibles
    print("Placing coins...")
    # Coin trails over gaps
    create_coin_trail(
        unreal.Vector(length * 25, 0, 300),
        unreal.Vector(length * 35, 0, 400),
        coin_spacing=80,
        pattern='wave'
    )

    # 7. Place power-ups
    print("Placing power-ups...")
    powerup_types = [
        ('Speed', '/Game/Sidescroller/Collectibles/PowerUps/SpeedBoost'),
        ('Jump', '/Game/Sidescroller/Collectibles/PowerUps/DoubleJump'),
        ('Health', '/Game/Sidescroller/Collectibles/HealthPickups/HealthHeart'),
    ]

    place_powerups(
        level_bounds=(0, length * 100),
        powerup_types=powerup_types,
        total_count=15
    )

    # 8. Add boss arena at end
    print("Creating boss arena...")
    boss_arena = create_boss_arena(
        center_x=length * 95,
        arena_width=25,
        arena_height=12
    )

    # 9. Setup camera
    print("Configuring camera...")
    setup_sidescroller_camera(level_start_x=0, level_height=800)

    # 10. Save level
    print("Saving level...")
    AF.saveDirectory('/Game/Sidescroller', recursive=True)

    print(f"{world_name} generation complete!")

# Generate complete level
create_complete_sidescroller_level(
    world_name="World1-1",
    difficulty='medium',
    length=250
)
```

## Best Practices

### Organization Tips

1. **Grid-Based Positioning**: Always use multiples of tile_size for alignment

2. **Tag System**:
   - `['Platform', 'Ground']`
   - `['Platform', 'Moving', 'Horizontal']`
   - `['Enemy', 'Flying', 'Patrol_5']`

3. **Difficulty Scaling**: Use configuration dictionaries for easy tuning

4. **Modular Sections**: Build reusable challenge patterns

5. **Testing**: Create quick test levels with simplified geometry

## Advanced Features

### 13. Level Chunk System

```python
def create_level_chunk(chunk_type, start_x):
    """
    Creates predefined level chunks
    chunk_type: 'easy_gap', 'spike_corridor', 'enemy_wave', etc.
    """

    chunk_generators = {
        'easy_gap': lambda x: create_gap_with_coins(x, gap_size=2),
        'spike_corridor': lambda x: create_hazard_gauntlet(x, 15, 'spike'),
        'climbing_wall': lambda x: generate_climbing_section(x, 0, 1000, 8),
        'enemy_wave': lambda x: setup_enemy_patrols((x, x + 1000), 'basic', 5),
    }

    if chunk_type in chunk_generators:
        return chunk_generators[chunk_type](start_x)
    else:
        print(f"Unknown chunk type: {chunk_type}")
        return []

def create_gap_with_coins(start_x, gap_size):
    """Helper for gap chunk"""
    coins = []
    for i in range(gap_size):
        x = start_x + (i * 100) + 50
        coin = WF.spawnBlueprintActor(
            '/Game/Sidescroller/Collectibles/Coins/Coin',
            unreal.Vector(x, 0, 300),
            properties={'tags': ['Coin', 'Gap']}
        )
        coins.append(coin)
    return coins

# Build level from chunks
chunks = [
    'easy_gap',
    'spike_corridor',
    'climbing_wall',
    'enemy_wave',
    'easy_gap',
    'spike_corridor',
]

x_pos = 0
for chunk in chunks:
    create_level_chunk(chunk, x_pos)
    x_pos += 1500  # Move to next chunk position
```

## Next Steps

- Implement background parallax layers
- Create checkpoint system
- Build secret room generator
- Add destructible blocks
- Implement lives/game over system
- Create level transition logic
- Build time trial mode
- Add particle effects for actions

---

**See Also:**
- [Main Tour](../tour/README.md)
- [Core Modules Guide](../tour/03-core-modules.md)
- [Examples](../tour/06-examples.md)
