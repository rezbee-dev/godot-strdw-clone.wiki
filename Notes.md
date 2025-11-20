# Notes

## Issue #3: Creating Player Character

### References
- [Godot Docs - 2D Movement Overview](https://docs.godotengine.org/en/stable/tutorials/2d/2d_movement.html)
- [Godot Docs - Animations](https://docs.godotengine.org/en/stable/tutorials/2d/2d_sprite_animation.html)
  - I used the code in the comments to setup player animation based on movement
- [GDQuest - Pixel Art](https://www.gdquest.com/library/pixel_art_setup_godot4/)
- [Godot Docs - Using Tilesets](https://docs.godotengine.org/en/stable/tutorials/2d/using_tilesets.html)

### Steps

Setup Scene
- Nodes
  - Root node: `CharacterBody2D`
  - Child Nodes: `AnimatedSprite2D` and `CollisionShape2D`
- Settings
  - Display (Project Settings - General Tab > Display > Window )
    - > Stretch > Mode: Viewport, Scale: 2.0, Scale Mode: integer
    - > Size > Viewport Width: 640, Viewport Height: 360
  - Blurry Sprites: Project Settings - General tab > Rendering > Texture Filter: "Nearest"
  - Input Map: Project Settings - Input Map > Set controls for UP, LEFT, RIGHT, DOWN, Left Mouse button & Right Mouse Button

Create Player
- Animation
  - Create "IDLE", "WALK", and "RUN" animations via importing sprite sheets into `SpriteFrames` in `AnimatedSprite2D`
- Code
  - Include code for movement + corresponding animations

Create Walls (for testing collision)
- Add `TileMapLayer` node
- In inspector, add new `TileSet`
  - Set size to 16x16
- On bottom, open `TileSet` panel and drag n drop spritesheet
- Click yes for `Auto Create Tiles...` popup
  - This will create tiles according to the tile size specified earlier
  - Parts of tilesheet that are full transparent will not have tiles generated
- Add collision
  - Select `TileMapLayer` node and go to Inspector
    - Add element to `Physics Layers`
    - This will include a "Physics" section in the tileset panel properties you can use to apply to tiles
  - In `TileSet` panel on the bottom, select the tiles (multiple) and apply physics to it
  - In the "physics" section, press "F" to automatically apply the polygon for collision
- Save `TileSet`
  - Click on dropdown menu in `TileSet` in the Inspector panel and save

## Issue #1: Tiling

### References
- [DevWorm/YT - In Depth Tilemap tutorial](https://www.youtube.com/watch?v=ZutpG0_CYrQ)

### Notes

Terrain
- Used to store the data that tells Godot which tiles connect to one another

### Steps

Autotiling
- Select `TileMapLayer`, Inspector > Terrain > Add Terrain
- Select TileSet panel on bottom, select "Terrain" property, and select the terrain that was created
- Select the tiles to be added to autotiling
- Paint the terrain data on the tiles
  - Avoid the edges
  - Select all matching "terrain" in spritesheet, or else autotiling won't work properly
- When using autotiling, select TileMap panel on the bottom and then click on terrain that you created and then click on "connect mode" and paint the tiles

Layering
- In order to be able to place other sprites and tiles on top of one another, create `TileMapLayer` nodes as children
  - The last child is displayed above the other `TileMapLayer` nodes

