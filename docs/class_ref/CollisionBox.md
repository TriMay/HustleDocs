# CollisionBox
- class_name CollisionBox
- extends Node2D
- script "res://addons/collision_box/CollisionBox.gd"
- version 1.10.0





---
## Property Descriptions

### var x
- export var x : int = 0

{{ Missing Description }}



### var y
- export var y : int = 0

{{ Missing Description }}



### var width
- export var width : int = 20

{{ Missing Description }}



### var height
- export var height : int = 20

{{ Missing Description }}



### var can_draw
- export var can_draw : bool = true

{{ Missing Description }}



### var editor_selected
- var editor_selected : bool = false

{{ Missing Description }}



### var pos_x
- var pos_x : int = 0

{{ Missing Description }}



### var pos_y
- var pos_y : int = 0

{{ Missing Description }}



### var facing
- var facing : String = "Right"

{{ Missing Description }}




---
## Method Descriptions

### func update_position
- func update_position(x:int, y:int)

{{ Missing Description }}



### func x_facing
- func x_facing() -> int

{{ Missing Description }}



### func get_absolute_position
- func get_absolute_position() -> Dictionary

{{ Missing Description }}



### func get_aabb
- func get_aabb() -> Dictionary

{{ Missing Description }}



### func copy_to
- func copy_to(box:CollisionBox)

{{ Missing Description }}



### func get_overlap
- func get_overlap(box:CollisionBox) -> Dictionary

{{ Missing Description }}



### func get_overlap_center
- func get_overlap_center(box:CollisionBox) -> Dictionary

{{ Missing Description }}



### func get_center
- func get_center() -> Dictionary

{{ Missing Description }}



### func get_center_float
- func get_center_float() -> Vector2

{{ Missing Description }}



### func get_overlap_center_float
- func get_overlap_center_float(box:CollisionBox) -> Vector2

{{ Missing Description }}



### func get_hit_particle_location
- func get_hit_particle_location(box:CollisionBox) -> Vector2

{{ Missing Description }}



### func overlaps
- func overlaps(box:CollisionBox) -> bool

{{ Missing Description }}



### func get_rect_float
- func get_rect_float() -> Rect2

{{ Missing Description }}



### func box_draw
- func box_draw()

{{ Missing Description }}



### func can_draw_box
- func can_draw_box() -> bool

{{ Missing Description }}



### func _ready
- func _ready()

{{ Missing Description }}



### func _process
- func _process(delta)

{{ Missing Description }}



### func _draw
- func _draw()

{{ Missing Description }}


