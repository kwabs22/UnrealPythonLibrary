# Chess Game Implementation Guide

This guide demonstrates how to use UnrealPythonLibrary to create a 3D chess game with board generation, piece placement, and game state management.

## Project Setup

### 1. Create Project Structure

```python
import unreal
from PythonLibraries import AssetFunctions as AF
from PythonLibraries import WorldFunctions as WF
from PythonLibraries import EditorFunctions as EF
from PythonLibraries import SequencerFunctions as SF

def setup_chess_project():
    """Creates organized folder structure for a chess game"""

    folders = [
        # Pieces
        '/Game/Chess/Pieces/White',
        '/Game/Chess/Pieces/Black',
        '/Game/Chess/Pieces/Materials',

        # Board
        '/Game/Chess/Board/Tiles',
        '/Game/Chess/Board/Materials',
        '/Game/Chess/Board/Borders',

        # UI
        '/Game/Chess/UI/HUD',
        '/Game/Chess/UI/Menus',
        '/Game/Chess/UI/MoveHistory',
        '/Game/Chess/UI/Timer',

        # VFX
        '/Game/Chess/VFX/Selection',
        '/Game/Chess/VFX/ValidMove',
        '/Game/Chess/VFX/Capture',
        '/Game/Chess/VFX/Check',

        # Audio
        '/Game/Chess/Audio/PieceMove',
        '/Game/Chess/Audio/Capture',
        '/Game/Chess/Audio/Check',
        '/Game/Chess/Audio/Ambient',

        # Blueprints
        '/Game/Chess/Blueprints/GameLogic',
        '/Game/Chess/Blueprints/AI',
        '/Game/Chess/Blueprints/Multiplayer',

        # Animations
        '/Game/Chess/Animations/Pieces',
        '/Game/Chess/Animations/Cameras',

        # Data
        '/Game/Chess/Data/Openings',
        '/Game/Chess/Data/Positions',
        '/Game/Chess/Data/Puzzles',
    ]

    for folder in folders:
        AF.createDirectory(folder)

    # Color-code folders
    AF.setDirectoryColor('/Game/Chess/Pieces', unreal.LinearColor(0.8, 0.8, 0.8, 1))    # White
    AF.setDirectoryColor('/Game/Chess/Board', unreal.LinearColor(0.6, 0.4, 0.2, 1))     # Brown
    AF.setDirectoryColor('/Game/Chess/UI', unreal.LinearColor(0, 0.5, 1, 1))            # Blue
    AF.setDirectoryColor('/Game/Chess/VFX', unreal.LinearColor(1, 1, 0, 1))             # Yellow

    print("Chess project structure created!")

setup_chess_project()
```

## Board Generation

### 2. Generate Chess Board

```python
def generate_chess_board(
    square_size=100,
    board_height=10,
    center_location=None
):
    """
    Generates a standard 8x8 chess board
    square_size: Size of each square in Unreal units
    board_height: Height/thickness of the board
    """

    if center_location is None:
        center_location = unreal.Vector(0, 0, 0)

    white_tile_bp = '/Game/Chess/Board/Tiles/WhiteTile'
    black_tile_bp = '/Game/Chess/Board/Tiles/BlackTile'

    board_tiles = []

    # Generate 8x8 grid
    for row in range(8):
        for col in range(8):
            # Calculate position (centered)
            x = center_location.x + (col - 3.5) * square_size
            y = center_location.y + (row - 3.5) * square_size
            z = center_location.z

            location = unreal.Vector(x, y, z)

            # Determine tile color (checkerboard pattern)
            is_white = (row + col) % 2 == 0
            tile_bp = white_tile_bp if is_white else black_tile_bp

            # Chess notation for this square
            file_letter = chr(ord('a') + col)
            rank_number = 8 - row
            square_name = f"{file_letter}{rank_number}"

            # Spawn tile
            tile = WF.spawnBlueprintActor(
                tile_bp,
                location,
                unreal.Rotator(0, 0, 0),
                unreal.Vector(square_size/100, square_size/100, board_height/100),
                properties={
                    'tags': ['ChessBoard', 'Tile', square_name, 'White' if is_white else 'Black'],
                    'square_notation': square_name,
                    'row': row,
                    'col': col,
                }
            )
            board_tiles.append(tile)

    print(f"Chess board generated: 64 tiles")
    return board_tiles

# Generate board
board = generate_chess_board(square_size=100, board_height=10)
```

### 3. Add Board Borders and Labels

```python
def add_board_decorations(
    square_size=100,
    center_location=None
):
    """Adds rank/file labels and decorative border"""

    if center_location is None:
        center_location = unreal.Vector(0, 0, 0)

    border_bp = '/Game/Chess/Board/Borders/BorderPiece'
    label_bp = '/Game/Chess/Board/Borders/Label'

    decorations = []

    board_size = square_size * 8
    border_width = 20

    # Add borders around the board (4 sides)
    border_configs = [
        # (x_offset, y_offset, rotation, x_scale, y_scale) relative to center
        (0, -board_size/2 - border_width/2, 0, board_size/100, border_width/100),      # Bottom
        (0, board_size/2 + border_width/2, 0, board_size/100, border_width/100),       # Top
        (-board_size/2 - border_width/2, 0, 90, board_size/100, border_width/100),     # Left
        (board_size/2 + border_width/2, 0, 90, board_size/100, border_width/100),      # Right
    ]

    for x_off, y_off, rot, x_scale, y_scale in border_configs:
        location = unreal.Vector(
            center_location.x + x_off,
            center_location.y + y_off,
            center_location.z + 5
        )

        border = WF.spawnBlueprintActor(
            border_bp,
            location,
            unreal.Rotator(0, rot, 0),
            unreal.Vector(x_scale, y_scale, 1),
            properties={'tags': ['ChessBoard', 'Border']}
        )
        decorations.append(border)

    # Add file labels (a-h) at bottom
    for col in range(8):
        x = center_location.x + (col - 3.5) * square_size
        y = center_location.y - board_size/2 - border_width - 30
        z = center_location.z + 5

        file_letter = chr(ord('a') + col)

        label = WF.spawnBlueprintActor(
            label_bp,
            unreal.Vector(x, y, z),
            properties={
                'tags': ['ChessBoard', 'Label', 'File'],
                'text': file_letter
            }
        )
        decorations.append(label)

    # Add rank labels (1-8) at left side
    for row in range(8):
        x = center_location.x - board_size/2 - border_width - 30
        y = center_location.y + (row - 3.5) * square_size
        z = center_location.z + 5

        rank_number = str(8 - row)

        label = WF.spawnBlueprintActor(
            label_bp,
            unreal.Vector(x, y, z),
            properties={
                'tags': ['ChessBoard', 'Label', 'Rank'],
                'text': rank_number
            }
        )
        decorations.append(label)

    print(f"Added board decorations: {len(decorations)} objects")
    return decorations

# Add decorations
decorations = add_board_decorations(square_size=100)
```

## Piece Management

### 4. Piece Setup System

```python
def setup_chess_pieces(
    square_size=100,
    center_location=None,
    starting_position='standard'
):
    """
    Places all chess pieces in starting position
    starting_position: 'standard', 'custom', or FEN string
    """

    if center_location is None:
        center_location = unreal.Vector(0, 0, 0)

    # Define piece blueprints
    piece_blueprints = {
        'white': {
            'king': '/Game/Chess/Pieces/White/King',
            'queen': '/Game/Chess/Pieces/White/Queen',
            'rook': '/Game/Chess/Pieces/White/Rook',
            'bishop': '/Game/Chess/Pieces/White/Bishop',
            'knight': '/Game/Chess/Pieces/White/Knight',
            'pawn': '/Game/Chess/Pieces/White/Pawn',
        },
        'black': {
            'king': '/Game/Chess/Pieces/Black/King',
            'queen': '/Game/Chess/Pieces/Black/Queen',
            'rook': '/Game/Chess/Pieces/Black/Rook',
            'bishop': '/Game/Chess/Pieces/Black/Bishop',
            'knight': '/Game/Chess/Pieces/Black/Knight',
            'pawn': '/Game/Chess/Pieces/Black/Pawn',
        }
    }

    # Standard starting position
    if starting_position == 'standard':
        piece_setup = {
            # White pieces (rank 1 and 2)
            'a1': ('white', 'rook'),
            'b1': ('white', 'knight'),
            'c1': ('white', 'bishop'),
            'd1': ('white', 'queen'),
            'e1': ('white', 'king'),
            'f1': ('white', 'bishop'),
            'g1': ('white', 'knight'),
            'h1': ('white', 'rook'),

            # White pawns
            'a2': ('white', 'pawn'),
            'b2': ('white', 'pawn'),
            'c2': ('white', 'pawn'),
            'd2': ('white', 'pawn'),
            'e2': ('white', 'pawn'),
            'f2': ('white', 'pawn'),
            'g2': ('white', 'pawn'),
            'h2': ('white', 'pawn'),

            # Black pawns
            'a7': ('black', 'pawn'),
            'b7': ('black', 'pawn'),
            'c7': ('black', 'pawn'),
            'd7': ('black', 'pawn'),
            'e7': ('black', 'pawn'),
            'f7': ('black', 'pawn'),
            'g7': ('black', 'pawn'),
            'h7': ('black', 'pawn'),

            # Black pieces (rank 8)
            'a8': ('black', 'rook'),
            'b8': ('black', 'knight'),
            'c8': ('black', 'bishop'),
            'd8': ('black', 'queen'),
            'e8': ('black', 'king'),
            'f8': ('black', 'bishop'),
            'g8': ('black', 'knight'),
            'h8': ('black', 'rook'),
        }

    pieces = []

    for square, (color, piece_type) in piece_setup.items():
        # Parse square notation (e.g., 'e4')
        file_letter = square[0]
        rank_number = int(square[1])

        # Convert to grid coordinates
        col = ord(file_letter) - ord('a')
        row = 8 - rank_number

        # Calculate world position
        x = center_location.x + (col - 3.5) * square_size
        y = center_location.y + (row - 3.5) * square_size
        z = center_location.z + 20  # Slightly above board

        location = unreal.Vector(x, y, z)

        # Get appropriate blueprint
        blueprint = piece_blueprints[color][piece_type]

        # Spawn piece
        piece = WF.spawnBlueprintActor(
            blueprint,
            location,
            unreal.Rotator(0, 0 if color == 'white' else 180, 0),
            properties={
                'tags': ['ChessPiece', color, piece_type, square],
                'color': color,
                'piece_type': piece_type,
                'square': square,
                'has_moved': False,
            }
        )
        pieces.append(piece)

    print(f"Placed {len(pieces)} chess pieces")
    return pieces

# Setup starting position
pieces = setup_chess_pieces(square_size=100)
```

### 5. Custom Position Setup

```python
def setup_custom_position(position_dict, square_size=100, center_location=None):
    """
    Sets up a custom chess position
    position_dict: {'e4': ('white', 'king'), 'd5': ('black', 'queen'), ...}
    """

    if center_location is None:
        center_location = unreal.Vector(0, 0, 0)

    piece_blueprints = {
        'white': {
            'king': '/Game/Chess/Pieces/White/King',
            'queen': '/Game/Chess/Pieces/White/Queen',
            'rook': '/Game/Chess/Pieces/White/Rook',
            'bishop': '/Game/Chess/Pieces/White/Bishop',
            'knight': '/Game/Chess/Pieces/White/Knight',
            'pawn': '/Game/Chess/Pieces/White/Pawn',
        },
        'black': {
            'king': '/Game/Chess/Pieces/Black/King',
            'queen': '/Game/Chess/Pieces/Black/Queen',
            'rook': '/Game/Chess/Pieces/Black/Rook',
            'bishop': '/Game/Chess/Pieces/Black/Bishop',
            'knight': '/Game/Chess/Pieces/Black/Knight',
            'pawn': '/Game/Chess/Pieces/Black/Pawn',
        }
    }

    pieces = []

    for square, (color, piece_type) in position_dict.items():
        file_letter = square[0]
        rank_number = int(square[1])

        col = ord(file_letter) - ord('a')
        row = 8 - rank_number

        x = center_location.x + (col - 3.5) * square_size
        y = center_location.y + (row - 3.5) * square_size
        z = center_location.z + 20

        location = unreal.Vector(x, y, z)
        blueprint = piece_blueprints[color][piece_type]

        piece = WF.spawnBlueprintActor(
            blueprint,
            location,
            unreal.Rotator(0, 0 if color == 'white' else 180, 0),
            properties={
                'tags': ['ChessPiece', color, piece_type, square],
                'color': color,
                'piece_type': piece_type,
                'square': square,
            }
        )
        pieces.append(piece)

    print(f"Custom position: {len(pieces)} pieces")
    return pieces

# Example: Scholar's Mate position
scholars_mate = {
    # White
    'e1': ('white', 'king'),
    'f3': ('white', 'knight'),
    'c4': ('white', 'bishop'),
    'h5': ('white', 'queen'),

    # Black
    'e8': ('black', 'king'),
    'e5': ('black', 'pawn'),
    'c6': ('black', 'pawn'),
}

# Clear board first, then setup
# pieces = setup_custom_position(scholars_mate)
```

### 6. Move Highlighting System

```python
def highlight_valid_moves(piece_square, valid_squares, square_size=100, center_location=None):
    """Highlights squares where a piece can move"""

    if center_location is None:
        center_location = unreal.Vector(0, 0, 0)

    highlight_bp = '/Game/Chess/VFX/ValidMove/MoveHighlight'

    highlights = []

    for square in valid_squares:
        file_letter = square[0]
        rank_number = int(square[1])

        col = ord(file_letter) - ord('a')
        row = 8 - rank_number

        x = center_location.x + (col - 3.5) * square_size
        y = center_location.y + (row - 3.5) * square_size
        z = center_location.z + 15  # Just above board

        location = unreal.Vector(x, y, z)

        highlight = WF.spawnBlueprintActor(
            highlight_bp,
            location,
            properties={
                'tags': ['MoveHighlight', 'Temporary', square],
                'source_square': piece_square,
            }
        )
        highlights.append(highlight)

    print(f"Highlighted {len(highlights)} valid moves for {piece_square}")
    return highlights

# Example: Highlight knight moves
knight_moves = ['c3', 'f3', 'd2', 'h2']  # Valid moves for knight on e4
# highlights = highlight_valid_moves('e4', knight_moves)
```

## Camera System

### 7. Chess Camera Setup

```python
def setup_chess_cameras(square_size=100, center_location=None):
    """Creates multiple camera angles for chess"""

    if center_location is None:
        center_location = unreal.Vector(0, 0, 0)

    camera_bp = '/Game/Chess/Blueprints/ChessCamera'

    board_size = square_size * 8

    cameras = [
        # (name, location_offset, rotation, description)
        (
            'White_Player',
            unreal.Vector(0, -board_size * 1.5, board_size * 0.8),
            unreal.Rotator(-30, 90, 0),
            'White player view'
        ),
        (
            'Black_Player',
            unreal.Vector(0, board_size * 1.5, board_size * 0.8),
            unreal.Rotator(-30, 270, 0),
            'Black player view'
        ),
        (
            'Top_Down',
            unreal.Vector(0, 0, board_size * 2),
            unreal.Rotator(-90, 90, 0),
            'Top-down tactical view'
        ),
        (
            'Cinematic_Side',
            unreal.Vector(board_size * 1.2, -board_size * 0.5, board_size * 0.5),
            unreal.Rotator(-15, 135, 0),
            'Cinematic angle'
        ),
        (
            'Isometric',
            unreal.Vector(board_size, -board_size, board_size * 1.2),
            unreal.Rotator(-40, 135, 0),
            'Classic isometric view'
        ),
    ]

    camera_actors = []

    for name, offset, rotation, description in cameras:
        location = center_location + offset

        camera = WF.spawnBlueprintActor(
            camera_bp,
            location,
            rotation,
            properties={
                'tags': ['Camera', 'Chess', name],
                'camera_name': name,
                'description': description,
            }
        )
        camera_actors.append(camera)

    print(f"Created {len(camera_actors)} chess cameras")
    return camera_actors

# Setup cameras
cameras = setup_chess_cameras(square_size=100)

# Set active camera to white player view
EF.setViewportLocationAndRotation(
    unreal.Vector(0, -1200, 640),
    unreal.Rotator(-30, 90, 0),
    0
)
```

## Animation and Presentation

### 8. Animated Move Sequence

```python
def create_move_animation(
    from_square,
    to_square,
    square_size=100,
    center_location=None,
    sequence_name='ChessMove'
):
    """Creates a Level Sequence for animating a chess move"""

    if center_location is None:
        center_location = unreal.Vector(0, 0, 0)

    # Create Level Sequence
    sequence_path = f'/Game/Chess/Animations/Moves/{sequence_name}'
    sequence = AF.createGenericAsset(sequence_path, unreal.LevelSequence)

    # Get the piece on from_square
    pieces = WF.getAllActors(actor_tag=from_square)
    if not pieces:
        print(f"No piece found on {from_square}")
        return None

    piece = pieces[0]

    # Add piece to sequence
    possessable = SF.getOrAddPossessableInSequenceAsset(sequence, piece)

    # Calculate start and end positions
    def square_to_position(square):
        file_letter = square[0]
        rank_number = int(square[1])
        col = ord(file_letter) - ord('a')
        row = 8 - rank_number
        x = center_location.x + (col - 3.5) * square_size
        y = center_location.y + (row - 3.5) * square_size
        z = center_location.z + 20
        return unreal.Vector(x, y, z)

    start_pos = square_to_position(from_square)
    end_pos = square_to_position(to_square)

    print(f"Created move animation: {from_square} to {to_square}")
    return sequence

# Example: Animate e2 to e4
# move_sequence = create_move_animation('e2', 'e4', sequence_name='OpeningMove_e4')
```

## Puzzle and Training Mode

### 9. Chess Puzzle Generator

```python
def create_chess_puzzle(
    puzzle_name,
    position,
    solution_moves,
    theme='tactics'
):
    """
    Creates a chess puzzle setup
    position: dict of piece positions
    solution_moves: list of move pairs [('e2', 'e4'), ('e7', 'e5'), ...]
    theme: 'tactics', 'endgame', 'checkmate', etc.
    """

    # Clear existing pieces
    all_pieces = WF.getAllActors(actor_tag='ChessPiece')
    for piece in all_pieces:
        piece.destroy_actor()

    # Setup puzzle position
    puzzle_pieces = setup_custom_position(position)

    # Create visual indicators for puzzle
    indicator_bp = '/Game/Chess/VFX/PuzzleIndicator'

    # Highlight the piece to move first
    first_move_from = solution_moves[0][0]

    file_letter = first_move_from[0]
    rank_number = int(first_move_from[1])
    col = ord(file_letter) - ord('a')
    row = 8 - rank_number

    x = (col - 3.5) * 100
    y = (row - 3.5) * 100
    z = 25

    indicator = WF.spawnBlueprintActor(
        indicator_bp,
        unreal.Vector(x, y, z),
        properties={
            'tags': ['PuzzleIndicator', theme],
            'puzzle_name': puzzle_name,
            'theme': theme,
        }
    )

    print(f"Puzzle '{puzzle_name}' created ({theme})")
    print(f"Solution: {len(solution_moves)} moves")

    return {
        'pieces': puzzle_pieces,
        'indicator': indicator,
        'solution': solution_moves,
    }

# Example: Back rank mate puzzle
back_rank_mate_position = {
    # White
    'g1': ('white', 'king'),
    'f2': ('white', 'pawn'),
    'g2': ('white', 'pawn'),
    'h2': ('white', 'pawn'),

    # Black
    'c1': ('black', 'rook'),
    'e8': ('black', 'king'),
}

solution = [
    ('c1', 'c8'),  # Rook delivers checkmate
]

# puzzle = create_chess_puzzle(
#     'Back_Rank_Mate_1',
#     back_rank_mate_position,
#     solution,
#     theme='checkmate'
# )
```

## Custom Editor Tool

### 10. Chess Board Editor

```python
# Save as: Content/Python/QtWindows/ChessEditor.py

import unreal
from PySide import QtGui, QtCore
from PythonLibraries import WorldFunctions as WF

class ChessEditor(QtGui.QWidget):
    def __init__(self, parent=None):
        super(ChessEditor, self).__init__(parent)
        self.aboutToClose = None
        self.setWindowTitle("Chess Board Editor")
        self.setGeometry(100, 100, 600, 700)

        layout = QtGui.QVBoxLayout()

        # Title
        title = QtGui.QLabel("Chess Position Editor")
        title.setStyleSheet("font-size: 16px; font-weight: bold;")
        layout.addWidget(title)

        # Board setup options
        layout.addWidget(QtGui.QLabel("Setup Type:"))
        self.setup_combo = QtGui.QComboBox()
        self.setup_combo.addItems([
            'Standard Starting Position',
            'Empty Board',
            'Custom Position',
            'Famous Game - Immortal Game',
            'Famous Game - Opera Game',
            'Puzzle - Back Rank Mate',
            'Endgame - K+Q vs K',
        ])
        layout.addWidget(self.setup_combo)

        # Camera view
        layout.addWidget(QtGui.QLabel("Camera View:"))
        self.camera_combo = QtGui.QComboBox()
        self.camera_combo.addItems([
            'White Player',
            'Black Player',
            'Top Down',
            'Isometric',
            'Cinematic',
        ])
        layout.addWidget(self.camera_combo)

        # Square size
        layout.addWidget(QtGui.QLabel("Square Size:"))
        self.size_spin = QtGui.QSpinBox()
        self.size_spin.setRange(50, 200)
        self.size_spin.setValue(100)
        layout.addWidget(self.size_spin)

        # Features
        layout.addWidget(QtGui.QLabel("Display Options:"))
        self.check_coordinates = QtGui.QCheckBox("Show Coordinates")
        self.check_coordinates.setChecked(True)
        layout.addWidget(self.check_coordinates)

        self.check_highlights = QtGui.QCheckBox("Show Move Highlights")
        self.check_highlights.setChecked(False)
        layout.addWidget(self.check_highlights)

        # Move input
        layout.addWidget(QtGui.QLabel("Make Move:"))
        move_layout = QtGui.QHBoxLayout()

        self.move_from = QtGui.QLineEdit()
        self.move_from.setPlaceholderText("From (e.g., e2)")
        self.move_from.setMaxLength(2)
        move_layout.addWidget(self.move_from)

        move_layout.addWidget(QtGui.QLabel("→"))

        self.move_to = QtGui.QLineEdit()
        self.move_to.setPlaceholderText("To (e.g., e4)")
        self.move_to.setMaxLength(2)
        move_layout.addWidget(self.move_to)

        self.btn_move = QtGui.QPushButton("Execute")
        self.btn_move.clicked.connect(self.executeMove)
        move_layout.addWidget(self.btn_move)

        layout.addLayout(move_layout)

        # Buttons
        btn_layout = QtGui.QHBoxLayout()

        self.btn_setup = QtGui.QPushButton("Setup Board")
        self.btn_setup.clicked.connect(self.setupBoard)
        btn_layout.addWidget(self.btn_setup)

        self.btn_clear = QtGui.QPushButton("Clear Board")
        self.btn_clear.clicked.connect(self.clearBoard)
        btn_layout.addWidget(self.btn_clear)

        layout.addLayout(btn_layout)

        # Move history
        layout.addWidget(QtGui.QLabel("Move History:"))
        self.move_history = QtGui.QListWidget()
        layout.addWidget(self.move_history)

        # Status
        self.status_label = QtGui.QLabel("Ready")
        layout.addWidget(self.status_label)

        self.setLayout(layout)

    def setupBoard(self):
        setup_type = self.setup_combo.currentText()
        square_size = self.size_spin.value()

        self.clearBoard()

        # Import our functions
        # from game_guides import generate_chess_board, setup_chess_pieces

        # In actual implementation, call the functions
        # generate_chess_board(square_size=square_size)

        if 'Standard' in setup_type:
            # setup_chess_pieces(square_size=square_size)
            self.status_label.setText("Standard position set up")
        elif 'Empty' in setup_type:
            self.status_label.setText("Empty board created")
        else:
            self.status_label.setText(f"Setup: {setup_type}")

        self.updateCamera()

    def clearBoard(self):
        # Clear all chess pieces
        pieces = WF.getAllActors(actor_tag='ChessPiece')
        for piece in pieces:
            piece.destroy_actor()

        # Clear board tiles
        tiles = WF.getAllActors(actor_tag='ChessBoard')
        for tile in tiles:
            tile.destroy_actor()

        self.move_history.clear()
        self.status_label.setText("Board cleared")

    def executeMove(self):
        from_square = self.move_from.text().lower()
        to_square = self.move_to.text().lower()

        if len(from_square) != 2 or len(to_square) != 2:
            self.status_label.setText("Invalid move format")
            return

        # Add to history
        move_text = f"{from_square} → {to_square}"
        self.move_history.addItem(move_text)

        # In actual implementation, execute the move
        self.status_label.setText(f"Moved: {move_text}")

        # Clear inputs
        self.move_from.clear()
        self.move_to.clear()

    def updateCamera(self):
        camera_view = self.camera_combo.currentText()

        from PythonLibraries import EditorFunctions as EF

        camera_configs = {
            'White Player': (unreal.Vector(0, -1200, 640), unreal.Rotator(-30, 90, 0)),
            'Black Player': (unreal.Vector(0, 1200, 640), unreal.Rotator(-30, 270, 0)),
            'Top Down': (unreal.Vector(0, 0, 1600), unreal.Rotator(-90, 90, 0)),
            'Isometric': (unreal.Vector(800, -800, 960), unreal.Rotator(-40, 135, 0)),
            'Cinematic': (unreal.Vector(960, -400, 400), unreal.Rotator(-15, 135, 0)),
        }

        if camera_view in camera_configs:
            loc, rot = camera_configs[camera_view]
            EF.setViewportLocationAndRotation(loc, rot, 0)

    def closeEvent(self, event):
        if self.aboutToClose:
            self.aboutToClose(self)
        event.accept()
```

## Complete Workflows

### 11. Full Chess Game Setup

```python
def create_complete_chess_game():
    """Sets up a complete chess game with all features"""

    print("Setting up complete chess game...")

    # 1. Setup project structure
    setup_chess_project()

    # 2. Generate board
    print("Generating chess board...")
    board = generate_chess_board(square_size=100)

    # 3. Add board decorations
    print("Adding board labels...")
    decorations = add_board_decorations(square_size=100)

    # 4. Place pieces in starting position
    print("Placing chess pieces...")
    pieces = setup_chess_pieces(square_size=100)

    # 5. Setup cameras
    print("Setting up cameras...")
    cameras = setup_chess_cameras(square_size=100)

    # 6. Set initial camera view
    print("Configuring viewport...")
    EF.setViewportLocationAndRotation(
        unreal.Vector(0, -1200, 640),
        unreal.Rotator(-30, 90, 0),
        0
    )

    # 7. Save everything
    print("Saving chess game...")
    AF.saveDirectory('/Game/Chess', recursive=True)

    print("Chess game setup complete!")
    print(f"- Board: 64 tiles")
    print(f"- Pieces: 32 pieces")
    print(f"- Cameras: 5 views")

create_complete_chess_game()
```

## Best Practices

### Organization Tips

1. **Use Chess Notation**: Always tag squares with algebraic notation (e.g., 'e4', 'd5')

2. **Color Coding**: Distinguish white and black pieces clearly

3. **Modular Setup**: Separate board generation from piece placement

4. **Camera Presets**: Provide multiple viewing angles

5. **Move Validation**: Store move history and game state

## Advanced Features

### 12. FEN (Forsyth–Edwards Notation) Parser

```python
def setup_from_fen(fen_string, square_size=100):
    """
    Sets up position from FEN notation
    Example: "rnbqkbnr/pppppppp/8/8/8/8/PPPPPPPP/RNBQKBNR w KQkq - 0 1"
    """

    # Parse FEN (simplified - full implementation would be more complex)
    position_part = fen_string.split()[0]
    ranks = position_part.split('/')

    piece_map = {
        'K': ('white', 'king'), 'Q': ('white', 'queen'), 'R': ('white', 'rook'),
        'B': ('white', 'bishop'), 'N': ('white', 'knight'), 'P': ('white', 'pawn'),
        'k': ('black', 'king'), 'q': ('black', 'queen'), 'r': ('black', 'rook'),
        'b': ('black', 'bishop'), 'n': ('black', 'knight'), 'p': ('black', 'pawn'),
    }

    position_dict = {}

    for rank_idx, rank in enumerate(ranks):
        col_idx = 0
        for char in rank:
            if char.isdigit():
                col_idx += int(char)  # Skip empty squares
            else:
                file_letter = chr(ord('a') + col_idx)
                rank_number = 8 - rank_idx
                square = f"{file_letter}{rank_number}"

                if char in piece_map:
                    position_dict[square] = piece_map[char]

                col_idx += 1

    return setup_custom_position(position_dict, square_size)

# Example: Starting position via FEN
# pieces = setup_from_fen("rnbqkbnr/pppppppp/8/8/8/8/PPPPPPPP/RNBQKBNR w KQkq - 0 1")
```

## Next Steps

- Implement move validation logic
- Create AI opponent using minimax
- Build multiplayer system
- Add timer/clock system
- Implement en passant and castling
- Create opening book database
- Add analysis mode with evaluation
- Build replay system
- Create tournament bracket system

---

**See Also:**
- [Main Tour](../tour/README.md)
- [Core Modules Guide](../tour/03-core-modules.md)
- [UI Integration](../tour/05-ui-integration.md)
