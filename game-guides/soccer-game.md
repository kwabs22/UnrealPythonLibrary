# Soccer Game Implementation Guide

This guide demonstrates how to use UnrealPythonLibrary to set up and automate a soccer/football game with fields, players, and game mechanics.

## Project Setup

### 1. Create Project Structure

```python
import unreal
from PythonLibraries import AssetFunctions as AF
from PythonLibraries import WorldFunctions as WF
from PythonLibraries import EditorFunctions as EF
import math

def setup_soccer_project():
    """Creates organized folder structure for a soccer game"""

    folders = [
        # Players and Teams
        '/Game/Soccer/Characters/Players',
        '/Game/Soccer/Characters/Players/Animations',
        '/Game/Soccer/Characters/Players/Materials',
        '/Game/Soccer/Characters/Goalkeepers',
        '/Game/Soccer/Characters/Referee',

        # Field and Stadium
        '/Game/Soccer/Stadiums/Fields',
        '/Game/Soccer/Stadiums/Stands',
        '/Game/Soccer/Stadiums/Lights',
        '/Game/Soccer/Stadiums/Props',

        # Ball and Equipment
        '/Game/Soccer/Equipment/Balls',
        '/Game/Soccer/Equipment/Goals',
        '/Game/Soccer/Equipment/Flags',
        '/Game/Soccer/Equipment/Nets',

        # Effects
        '/Game/Soccer/VFX/BallTrails',
        '/Game/Soccer/VFX/GoalCelebration',
        '/Game/Soccer/VFX/Impact',

        # UI
        '/Game/Soccer/UI/HUD',
        '/Game/Soccer/UI/Scoreboard',
        '/Game/Soccer/UI/Replay',
        '/Game/Soccer/UI/TeamSelection',

        # Audio
        '/Game/Soccer/Audio/Crowd',
        '/Game/Soccer/Audio/Whistle',
        '/Game/Soccer/Audio/BallKicks',
        '/Game/Soccer/Audio/Commentary',

        # Blueprints
        '/Game/Soccer/Blueprints/GameModes',
        '/Game/Soccer/Blueprints/AI',
        '/Game/Soccer/Blueprints/Ball',
        '/Game/Soccer/Blueprints/Formations',

        # Data
        '/Game/Soccer/Data/Teams',
        '/Game/Soccer/Data/Players',
        '/Game/Soccer/Data/Tactics',
    ]

    for folder in folders:
        AF.createDirectory(folder)

    # Color-code folders
    AF.setDirectoryColor('/Game/Soccer/Characters', unreal.LinearColor(0, 1, 0, 1))      # Green
    AF.setDirectoryColor('/Game/Soccer/Stadiums', unreal.LinearColor(0, 0.5, 1, 1))      # Blue
    AF.setDirectoryColor('/Game/Soccer/Equipment', unreal.LinearColor(1, 0.5, 0, 1))     # Orange
    AF.setDirectoryColor('/Game/Soccer/UI', unreal.LinearColor(0.5, 0, 1, 1))            # Purple
    AF.setDirectoryColor('/Game/Soccer/Audio', unreal.LinearColor(1, 1, 0, 1))           # Yellow

    print("Soccer project structure created!")

setup_soccer_project()
```

## Field Generation

### 2. Generate Soccer Field with Markings

```python
def generate_soccer_field(field_length=105, field_width=68):
    """
    Generates a regulation soccer field with all markings
    Dimensions in meters (default: FIFA regulation 105m x 68m)
    """

    # Convert meters to Unreal units (1m = 100 units)
    length = field_length * 100
    width = field_width * 100

    field_blueprint = '/Game/Soccer/Blueprints/FieldPlane'
    line_blueprint = '/Game/Soccer/Blueprints/FieldLine'

    # 1. Spawn main field plane
    field = WF.spawnBlueprintActor(
        field_blueprint,
        unreal.Vector(0, 0, 0),
        unreal.Rotator(0, 0, 0),
        unreal.Vector(length/100, width/100, 1),
        properties={'tags': ['Field', 'Ground']}
    )

    # 2. Center line
    center_line = WF.spawnBlueprintActor(
        line_blueprint,
        unreal.Vector(0, 0, 1),
        unreal.Rotator(0, 0, 0),
        unreal.Vector(0.1, width/100, 1),
        properties={'tags': ['FieldMarking', 'CenterLine']}
    )

    # 3. Touchlines (sidelines)
    touchline_1 = WF.spawnBlueprintActor(
        line_blueprint,
        unreal.Vector(0, width/2, 1),
        unreal.Rotator(0, 90, 0),
        unreal.Vector(0.1, length/100, 1),
        properties={'tags': ['FieldMarking', 'Touchline']}
    )

    touchline_2 = WF.spawnBlueprintActor(
        line_blueprint,
        unreal.Vector(0, -width/2, 1),
        unreal.Rotator(0, 90, 0),
        unreal.Vector(0.1, length/100, 1),
        properties={'tags': ['FieldMarking', 'Touchline']}
    )

    # 4. Goal lines (endlines)
    goal_line_1 = WF.spawnBlueprintActor(
        line_blueprint,
        unreal.Vector(length/2, 0, 1),
        unreal.Rotator(0, 0, 0),
        unreal.Vector(0.1, width/100, 1),
        properties={'tags': ['FieldMarking', 'GoalLine']}
    )

    goal_line_2 = WF.spawnBlueprintActor(
        line_blueprint,
        unreal.Vector(-length/2, 0, 1),
        unreal.Rotator(0, 0, 0),
        unreal.Vector(0.1, width/100, 1),
        properties={'tags': ['FieldMarking', 'GoalLine']}
    )

    # 5. Center circle (radius: 9.15m)
    center_circle = WF.spawnBlueprintActor(
        '/Game/Soccer/Blueprints/CenterCircle',
        unreal.Vector(0, 0, 1),
        unreal.Rotator(0, 0, 0),
        unreal.Vector(9.15, 9.15, 1),
        properties={'tags': ['FieldMarking', 'CenterCircle']}
    )

    # 6. Penalty areas (16.5m x 40.3m)
    penalty_area_blueprint = '/Game/Soccer/Blueprints/PenaltyBox'

    penalty_area_1 = WF.spawnBlueprintActor(
        penalty_area_blueprint,
        unreal.Vector(length/2 - 16.5*100/2, 0, 1),
        properties={'tags': ['FieldMarking', 'PenaltyArea']}
    )

    penalty_area_2 = WF.spawnBlueprintActor(
        penalty_area_blueprint,
        unreal.Vector(-length/2 + 16.5*100/2, 0, 1),
        unreal.Rotator(0, 180, 0),
        properties={'tags': ['FieldMarking', 'PenaltyArea']}
    )

    # 7. Goal areas (5.5m x 18.32m)
    goal_area_blueprint = '/Game/Soccer/Blueprints/GoalBox'

    goal_area_1 = WF.spawnBlueprintActor(
        goal_area_blueprint,
        unreal.Vector(length/2 - 5.5*100/2, 0, 1),
        properties={'tags': ['FieldMarking', 'GoalArea']}
    )

    goal_area_2 = WF.spawnBlueprintActor(
        goal_area_blueprint,
        unreal.Vector(-length/2 + 5.5*100/2, 0, 1),
        unreal.Rotator(0, 180, 0),
        properties={'tags': ['FieldMarking', 'GoalArea']}
    )

    # 8. Corner arcs
    corner_blueprint = '/Game/Soccer/Blueprints/CornerArc'
    corner_positions = [
        (length/2, width/2),
        (length/2, -width/2),
        (-length/2, width/2),
        (-length/2, -width/2),
    ]

    for i, (x, y) in enumerate(corner_positions):
        WF.spawnBlueprintActor(
            corner_blueprint,
            unreal.Vector(x, y, 1),
            properties={'tags': ['FieldMarking', 'Corner', f'Corner_{i+1}']}
        )

    print(f"Generated {field_length}m x {field_width}m soccer field")

generate_soccer_field()
```

### 3. Add Goals

```python
def place_goals(field_length=105):
    """Places regulation soccer goals at each end"""

    length = field_length * 100
    goal_blueprint = '/Game/Soccer/Equipment/Goals/SoccerGoal'

    # Goal dimensions: 7.32m wide x 2.44m high
    goal_1 = WF.spawnBlueprintActor(
        goal_blueprint,
        unreal.Vector(length/2, 0, 0),
        unreal.Rotator(0, 180, 0),
        properties={'tags': ['Goal', 'Team1Goal']}
    )

    goal_2 = WF.spawnBlueprintActor(
        goal_blueprint,
        unreal.Vector(-length/2, 0, 0),
        unreal.Rotator(0, 0, 0),
        properties={'tags': ['Goal', 'Team2Goal']}
    )

    print("Goals placed")
    return [goal_1, goal_2]

place_goals()
```

## Player Management

### 4. Import Soccer Player with Animations

```python
def import_soccer_player(player_name, fbx_folder):
    """Imports soccer player with sport-specific animations"""

    base_path = f'/Game/Soccer/Characters/Players/{player_name}'

    # 1. Import skeletal mesh
    skeletal_options = AF.buildSkeletalMeshImportOptions()
    skeletal_options.import_mesh = True
    skeletal_options.import_animations = False

    character_task = AF.buildImportTask(
        f'{fbx_folder}/{player_name}.fbx',
        base_path,
        skeletal_options
    )
    AF.executeImportTasks([character_task])

    skeleton_path = f'{base_path}/{player_name}_Skeleton'

    # 2. Import soccer-specific animations
    animations = {
        'Idle': 'Standing_Idle',
        'Walk': 'Walk',
        'Jog': 'Jog',
        'Run': 'Run_Fast',
        'Sprint': 'Sprint',

        # Ball control
        'Dribble': 'Dribble',
        'Kick_Pass': 'Kick_Pass',
        'Kick_Shot': 'Kick_Shot_Power',
        'Kick_Lob': 'Kick_Lob',

        # Advanced moves
        'Header': 'Header',
        'Slide_Tackle': 'Slide_Tackle',
        'Trap_Ball': 'Trap_Ball_Chest',
        'Throw_In': 'Throw_In',

        # Goalkeeper
        'GK_Ready': 'GK_Ready_Stance',
        'GK_Dive_Left': 'GK_Dive_Left',
        'GK_Dive_Right': 'GK_Dive_Right',
        'GK_Catch': 'GK_Catch_High',
        'GK_Punt': 'GK_Punt',

        # Celebrations
        'Celebrate_1': 'Celebration_Arms_Up',
        'Celebrate_2': 'Celebration_Slide',
        'Celebrate_3': 'Celebration_Team',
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

    print(f"Imported {player_name} with {len(animations)} animations")

import_soccer_player('SoccerPlayer', 'C:/GameAssets/SoccerPlayer')
```

### 5. Team Formation System

```python
def create_formation(formation_name, positions, team_side='home'):
    """
    Creates a team formation on the field
    formation_name: e.g., '4-4-2', '4-3-3'
    positions: list of (x, y) positions relative to team's half
    team_side: 'home' or 'away'
    """

    player_blueprint = '/Game/Soccer/Blueprints/SoccerPlayer'
    field_length = 105 * 100  # meters to units

    # Determine which half of field
    x_offset = -field_length/4 if team_side == 'home' else field_length/4

    players = []

    for i, (rel_x, rel_y) in enumerate(positions):
        # Convert relative position to world position
        location = unreal.Vector(
            x_offset + (rel_x * 100),  # Convert meters to units
            rel_y * 100,
            0
        )

        player = WF.spawnBlueprintActor(
            player_blueprint,
            location,
            properties={
                'tags': ['Player', team_side, formation_name, f'Position_{i+1}']
            }
        )
        players.append(player)

    print(f"Created {formation_name} formation for {team_side} team: {len(players)} players")
    return players

# Example: Create 4-4-2 formation
# Positions relative to center of team's half (x: forward/back, y: left/right)
formation_442 = [
    # Goalkeeper
    (-40, 0),

    # Defenders (4)
    (-25, -15), (-25, -5), (-25, 5), (-25, 15),

    # Midfielders (4)
    (-10, -15), (-10, -5), (-10, 5), (-10, 15),

    # Forwards (2)
    (5, -7), (5, 7),
]

home_team = create_formation('4-4-2', formation_442, 'home')

# Create away team (mirrored)
away_team = create_formation('4-4-2', formation_442, 'away')
```

### 6. Dynamic Formation Manager

```python
# Save as: Content/Python/QtWindows/FormationEditor.py

import unreal
from PySide import QtGui
from PythonLibraries import WorldFunctions as WF

class FormationEditor(QtGui.QWidget):
    def __init__(self, parent=None):
        super(FormationEditor, self).__init__(parent)
        self.aboutToClose = None
        self.setWindowTitle("Formation Editor")
        self.setGeometry(100, 100, 600, 700)

        layout = QtGui.QVBoxLayout()

        # Formation selector
        layout.addWidget(QtGui.QLabel("Select Formation:"))
        self.formation_combo = QtGui.QComboBox()
        self.formation_combo.addItems(['4-4-2', '4-3-3', '3-5-2', '4-2-3-1', '5-3-2'])
        layout.addWidget(self.formation_combo)

        # Team selector
        layout.addWidget(QtGui.QLabel("Team:"))
        self.team_combo = QtGui.QComboBox()
        self.team_combo.addItems(['Home', 'Away'])
        layout.addWidget(self.team_combo)

        # Formation diagram (simplified)
        self.formation_display = QtGui.QTextEdit()
        self.formation_display.setReadOnly(True)
        layout.addWidget(self.formation_display)

        # Buttons
        btn_layout = QtGui.QHBoxLayout()

        self.btn_apply = QtGui.QPushButton("Apply Formation")
        self.btn_apply.clicked.connect(self.applyFormation)
        btn_layout.addWidget(self.btn_apply)

        self.btn_clear = QtGui.QPushButton("Clear Players")
        self.btn_clear.clicked.connect(self.clearPlayers)
        btn_layout.addWidget(self.btn_clear)

        layout.addLayout(btn_layout)

        self.status_label = QtGui.QLabel("Ready")
        layout.addWidget(self.status_label)

        self.setLayout(layout)

        # Update display
        self.formation_combo.currentIndexChanged.connect(self.updateDisplay)
        self.updateDisplay()

    def updateDisplay(self):
        formation = self.formation_combo.currentText()
        display_text = f"Formation: {formation}\n\n"

        formations = {
            '4-4-2': "    ST  ST\n\nLM  CM  CM  RM\n\nLB  CB  CB  RB\n\n     GK",
            '4-3-3': "LW   ST   RW\n\nCM  CM  CM\n\nLB  CB  CB  RB\n\n     GK",
            '3-5-2': "    ST  ST\n\nLM  CM  CM  CM  RM\n\n  CB  CB  CB\n\n     GK",
            '4-2-3-1': "      ST\n\nLW  CAM  RW\n\n  CDM  CDM\n\nLB  CB  CB  RB\n\n     GK",
            '5-3-2': "    ST  ST\n\n  CM  CM  CM\n\nLWB CB CB CB RWB\n\n     GK",
        }

        display_text += formations.get(formation, "Formation not found")
        self.formation_display.setText(display_text)

    def applyFormation(self):
        formation = self.formation_combo.currentText()
        team = self.team_combo.currentText().lower()

        # Define formation positions
        formations_data = {
            '4-4-2': [
                (-40, 0),  # GK
                (-25, -20), (-25, -7), (-25, 7), (-25, 20),  # Defenders
                (-10, -20), (-10, -7), (-10, 7), (-10, 20),  # Midfielders
                (5, -10), (5, 10),  # Forwards
            ],
            '4-3-3': [
                (-40, 0),  # GK
                (-25, -20), (-25, -7), (-25, 7), (-25, 20),  # Defenders
                (-10, -10), (-10, 0), (-10, 10),  # Midfielders
                (5, -15), (5, 0), (5, 15),  # Forwards
            ],
            # Add other formations...
        }

        if formation in formations_data:
            # Clear existing players first
            self.clearPlayers()

            # Create new formation
            positions = formations_data[formation]
            from game_guides import create_formation  # Import our function
            players = create_formation(formation, positions, team)

            self.status_label.setText(f"Applied {formation} for {team} team")
        else:
            self.status_label.setText("Formation not implemented yet")

    def clearPlayers(self):
        # Get all player actors
        all_players = WF.getAllActors(actor_tag='Player')

        for player in all_players:
            player.destroy_actor()

        self.status_label.setText(f"Cleared {len(all_players)} players")

    def closeEvent(self, event):
        if self.aboutToClose:
            self.aboutToClose(self)
        event.accept()
```

## Ball Physics and Mechanics

### 7. Ball Spawning and Control

```python
def spawn_soccer_ball(location=None):
    """Spawns a soccer ball with physics enabled"""

    if location is None:
        location = unreal.Vector(0, 0, 50)  # Center of field, slightly elevated

    ball_blueprint = '/Game/Soccer/Blueprints/Ball/SoccerBall'

    ball = WF.spawnBlueprintActor(
        ball_blueprint,
        location,
        properties={'tags': ['Ball', 'Physics']}
    )

    print(f"Ball spawned at {location}")
    return ball

# Spawn ball at kickoff position
spawn_soccer_ball(unreal.Vector(0, 0, 50))
```

### 8. Ball Trajectory Visualizer

```python
def visualize_shot_trajectory(start_pos, end_pos, power=1000, arc_height=500):
    """Spawns markers showing ball trajectory for a shot"""

    marker_blueprint = '/Game/Soccer/Blueprints/TrajectoryMarker'

    # Calculate trajectory points (parabolic arc)
    num_points = 20
    markers = []

    for i in range(num_points + 1):
        t = i / float(num_points)

        # Linear interpolation for X and Y
        x = start_pos.x + (end_pos.x - start_pos.x) * t
        y = start_pos.y + (end_pos.y - start_pos.y) * t

        # Parabolic arc for Z
        z = start_pos.z + arc_height * (4 * t * (1 - t))

        location = unreal.Vector(x, y, z)

        marker = WF.spawnBlueprintActor(
            marker_blueprint,
            location,
            unreal.Rotator(0, 0, 0),
            unreal.Vector(0.5, 0.5, 0.5),
            properties={'tags': ['TrajectoryMarker', 'Temporary']}
        )
        markers.append(marker)

    print(f"Created trajectory with {len(markers)} markers")
    return markers

# Example: Visualize a shot from center to goal
start = unreal.Vector(0, 0, 50)
goal = unreal.Vector(5250, 0, 150)  # Half field length
visualize_shot_trajectory(start, goal, arc_height=300)
```

## Stadium and Environment

### 9. Generate Stadium Seating

```python
def generate_stadium_stands(field_length=105, field_width=68, rows=20, seats_per_row=50):
    """Generates stadium seating around the field"""

    seat_blueprint = '/Game/Soccer/Stadiums/Props/StadiumSeat'

    length = field_length * 100
    width = field_width * 100

    # Distance from field edge to first row
    stand_offset = 500  # 5 meters

    all_seats = []

    # Generate 4 stands (North, South, East, West)
    stands_config = [
        # (start_x, start_y, orientation, length_along)
        ('North', length/2 + stand_offset, -width/2, 0, width),           # Behind goal 1
        ('South', -length/2 - stand_offset, -width/2, 0, width),          # Behind goal 2
        ('East', -length/2, width/2 + stand_offset, 90, length),          # Sideline 1
        ('West', -length/2, -width/2 - stand_offset, 90, length),         # Sideline 2
    ]

    with unreal.ScopedSlowTask(len(stands_config) * rows * seats_per_row, "Generating stadium...") as task:
        task.make_dialog(True)

        for stand_name, base_x, base_y, rotation, stand_length in stands_config:
            for row in range(rows):
                for seat in range(seats_per_row):
                    if task.should_cancel():
                        return all_seats

                    task.enter_progress_frame(1)

                    # Calculate seat position
                    seat_spacing = stand_length / seats_per_row

                    if rotation == 0:  # North/South stands
                        x = base_x + (row * 100)  # Row depth
                        y = base_y + (seat * seat_spacing)
                    else:  # East/West stands
                        x = base_x + (seat * seat_spacing)
                        y = base_y + (row * 100 * (-1 if stand_name == 'East' else 1))

                    z = row * 50  # Elevation per row

                    location = unreal.Vector(x, y, z)

                    seat_actor = WF.spawnBlueprintActor(
                        seat_blueprint,
                        location,
                        unreal.Rotator(0, rotation + (180 if stand_name in ['South', 'West'] else 0), 0),
                        unreal.Vector(1, 1, 1),
                        properties={'tags': ['StadiumSeat', stand_name, f'Row_{row}']}
                    )
                    all_seats.append(seat_actor)

    print(f"Generated stadium with {len(all_seats)} seats")
    return all_seats

# Generate smaller stadium for testing
generate_stadium_stands(field_length=105, field_width=68, rows=10, seats_per_row=30)
```

### 10. Stadium Lighting System

```python
def create_stadium_lights(field_length=105, field_width=68):
    """Creates floodlight towers around the stadium"""

    light_tower_blueprint = '/Game/Soccer/Stadiums/Lights/FloodlightTower'

    length = field_length * 100
    width = field_width * 100

    # Place light towers at corners
    tower_distance = 1500  # 15 meters from corner
    tower_positions = [
        (length/2 + tower_distance, width/2 + tower_distance),
        (length/2 + tower_distance, -width/2 - tower_distance),
        (-length/2 - tower_distance, width/2 + tower_distance),
        (-length/2 - tower_distance, -width/2 - tower_distance),
    ]

    towers = []
    for i, (x, y) in enumerate(tower_positions):
        tower = WF.spawnBlueprintActor(
            light_tower_blueprint,
            unreal.Vector(x, y, 0),
            properties={'tags': ['StadiumLight', f'Tower_{i+1}']}
        )
        towers.append(tower)

    print(f"Created {len(towers)} light towers")
    return towers

create_stadium_lights()
```

## Game Management

### 11. Match Setup System

```python
def setup_complete_match(formation_home='4-4-2', formation_away='4-4-2'):
    """Complete match setup with field, teams, ball, and stadium"""

    print("Setting up complete soccer match...")

    # 1. Generate field
    print("Generating field...")
    generate_soccer_field(105, 68)

    # 2. Place goals
    print("Placing goals...")
    place_goals(105)

    # 3. Spawn ball at center
    print("Spawning ball...")
    spawn_soccer_ball(unreal.Vector(0, 0, 50))

    # 4. Create teams with formations
    print(f"Creating home team ({formation_home})...")
    # Use appropriate formation data
    formation_442 = [
        (-40, 0),
        (-25, -20), (-25, -7), (-25, 7), (-25, 20),
        (-10, -20), (-10, -7), (-10, 7), (-10, 20),
        (5, -10), (5, 10),
    ]

    home_team = create_formation(formation_home, formation_442, 'home')

    print(f"Creating away team ({formation_away})...")
    away_team = create_formation(formation_away, formation_442, 'away')

    # 5. Add stadium elements
    print("Creating stadium lights...")
    create_stadium_lights()

    # 6. Position camera for overview
    print("Setting up camera...")
    EF.setViewportLocationAndRotation(
        unreal.Vector(0, -8000, 4000),
        unreal.Rotator(-30, 90, 0),
        0
    )

    print("Match setup complete!")
    print(f"- Home team: {len(home_team)} players ({formation_home})")
    print(f"- Away team: {len(away_team)} players ({formation_away})")

setup_complete_match('4-4-2', '4-3-3')
```

### 12. Replay Camera System

```python
def create_replay_cameras(field_length=105, field_width=68):
    """Creates multiple camera positions for replays and broadcasts"""

    camera_blueprint = '/Game/Soccer/Blueprints/BroadcastCamera'

    length = field_length * 100
    width = field_width * 100

    camera_positions = [
        # (name, location, rotation)
        ('Main_Midfield', unreal.Vector(0, -width - 1000, 1500), unreal.Rotator(-20, 90, 0)),
        ('Main_Reverse', unreal.Vector(0, width + 1000, 1500), unreal.Rotator(-20, 270, 0)),

        ('Goal_1_Behind', unreal.Vector(length/2 + 1000, 0, 500), unreal.Rotator(-15, 180, 0)),
        ('Goal_2_Behind', unreal.Vector(-length/2 - 1000, 0, 500), unreal.Rotator(-15, 0, 0)),

        ('Corner_1', unreal.Vector(length/2, width/2, 800), unreal.Rotator(-30, 225, 0)),
        ('Corner_2', unreal.Vector(length/2, -width/2, 800), unreal.Rotator(-30, 135, 0)),
        ('Corner_3', unreal.Vector(-length/2, width/2, 800), unreal.Rotator(-30, 315, 0)),
        ('Corner_4', unreal.Vector(-length/2, -width/2, 800), unreal.Rotator(-30, 45, 0)),

        ('Aerial', unreal.Vector(0, 0, 5000), unreal.Rotator(-90, 0, 0)),
        ('Tactical', unreal.Vector(0, 0, 8000), unreal.Rotator(-60, 90, 0)),
    ]

    cameras = []
    for name, location, rotation in camera_positions:
        camera = WF.spawnBlueprintActor(
            camera_blueprint,
            location,
            rotation,
            properties={'tags': ['Camera', 'Replay', name]}
        )
        cameras.append(camera)

    print(f"Created {len(cameras)} replay cameras")
    return cameras

create_replay_cameras()
```

## Complete Workflow

### 13. Full Stadium Generation

```python
def create_full_stadium(
    stadium_name="MainStadium",
    capacity_rows=15,
    include_roof=False
):
    """Generates a complete stadium with all elements"""

    print(f"Creating {stadium_name}...")

    # Setup project structure
    setup_soccer_project()

    # Generate field with markings
    generate_soccer_field(105, 68)
    place_goals(105)

    # Stadium infrastructure
    generate_stadium_stands(105, 68, rows=capacity_rows, seats_per_row=40)
    create_stadium_lights()

    # Spawn ball
    spawn_soccer_ball()

    # Create camera system
    create_replay_cameras()

    # Setup match
    setup_complete_match('4-4-2', '4-3-3')

    # Save everything
    AF.saveDirectory('/Game/Soccer', recursive=True)

    print(f"{stadium_name} generation complete!")

create_full_stadium("Arena_Stadium", capacity_rows=12)
```

## Best Practices

### Organization Tips

1. **Use Tags for Querying**:
   - `['Player', 'Home', 'Forward']`
   - `['Player', 'Away', 'Midfielder']`
   - `['FieldMarking', 'PenaltyArea']`

2. **Naming Conventions**:
   - Players: `PLAYER_TeamName_Position`
   - Field elements: `FIELD_ElementName`
   - Stadium: `STADIUM_ElementType`

3. **Formation Data**: Store in Data Tables for easy modification

4. **Team Colors**: Use material instances for easy jersey color changes

## Next Steps

- Implement AI player behavior trees
- Create ball physics blueprint
- Build match timer and scoring system
- Implement referee logic
- Create replay system with camera sequencer
- Build team selection UI
- Add crowd animation and audio systems

---

**See Also:**
- [Main Tour](../tour/README.md)
- [Core Modules Guide](../tour/03-core-modules.md)
- [UI Integration](../tour/05-ui-integration.md)
