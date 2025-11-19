# Notes

## Creating Player Character

### References
- [Godot Docs - 2D Movement Overview](https://docs.godotengine.org/en/stable/tutorials/2d/2d_movement.html)
- [Godot Docs - Animations](https://docs.godotengine.org/en/stable/tutorials/2d/2d_sprite_animation.html)
  - I used the code in the comments to setup player animation based on movement
- [GDQuest - Pixel Art](https://www.gdquest.com/library/pixel_art_setup_godot4/)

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