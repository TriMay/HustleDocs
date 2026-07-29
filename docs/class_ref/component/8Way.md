# 8Way
- class_name 8Way
- extends Control
- script "res://ui/8Way/8Way.gd"
- scene "res://ui/8Way/8Way.tscn"
- version 1.10.0





---
## Property Descriptions

### var consider_facing
- export var consider_facing : bool = true

{{ Missing Description }}



### var force_neutral_when_invisible
- export var force_neutral_when_invisible : bool = true

{{ Missing Description }}



### var facing
- var facing : int = 1

{{ Missing Description }}



### var pressed_button
- var pressed_button : Node = null

{{ Missing Description }}



### var NW
- export var NW : bool = true

{{ Missing Description }}



### var N
- export var N : bool = true

{{ Missing Description }}



### var NE
- export var NE : bool = true

{{ Missing Description }}



### var W
- export var W : bool = true

{{ Missing Description }}



### var Neutral
- export var Neutral : bool = true

{{ Missing Description }}



### var E
- export var E : bool = true

{{ Missing Description }}



### var SW
- export var SW : bool = true

{{ Missing Description }}



### var S
- export var S : bool = true

{{ Missing Description }}



### var SE
- export var SE : bool = true

{{ Missing Description }}




---
## Method Descriptions

### func set_facing
- func set_facing(val)

{{ Missing Description }}



### func set_NW
- func set_NW(val)

{{ Missing Description }}



### func set_N
- func set_N(val)

{{ Missing Description }}



### func set_NE
- func set_NE(val)

{{ Missing Description }}



### func set_W
- func set_W(val)

{{ Missing Description }}



### func set_Neutral
- func set_Neutral(val)

{{ Missing Description }}



### func set_E
- func set_E(val)

{{ Missing Description }}



### func set_SW
- func set_SW(val)

{{ Missing Description }}



### func set_S
- func set_S(val)

{{ Missing Description }}



### func set_SE
- func set_SE(val)

{{ Missing Description }}



### func set_dir
- func set_dir(dir, force_absolute:bool=false)

{{ Missing Description }}



### func set_sensible_default
- func set_sensible_default(attempted_dir, emit_signal:bool=true)

{{ Missing Description }}



### func set_dir_from_data
- func set_dir_from_data(data)

{{ Missing Description }}



### func get_dir
- func get_dir() -> String

{{ Missing Description }}



### func get_dir_name
- func get_dir_name() -> String

{{ Missing Description }}



### func get_button
- func get_button(button_name) -> Node

{{ Missing Description }}



### func get_buttons
- func get_buttons() -> Array

{{ Missing Description }}



### func get_value
- func get_value(dir) -> get_vec_int

{{ Missing Description }}



### func get_data
- func get_data() -> String

{{ Missing Description }}



### func get_vec_int
- func get_vec_int(x:int, y:int) -> Dictionary

{{ Missing Description }}



### func try_hide_section
- func try_hide_section(section)

{{ Missing Description }}



### func reverse_dir
- func reverse_dir(dir) -> String

{{ Missing Description }}



### func dir_to_facing
- func dir_to_facing(dir) -> reverse_dir

{{ Missing Description }}



### func _on_button_pressed
- func _on_button_pressed(button)

{{ Missing Description }}



### func _on_button_pressed_no_signal
- func _on_button_pressed_no_signal(button)

{{ Missing Description }}



### func _ready
- func _ready()

{{ Missing Description }}



### func init
- func init()

{{ Missing Description }}



### func _prepare
- func _prepare()

{{ Missing Description }}



### func try_hide_sections
- func try_hide_sections()

{{ Missing Description }}




---
## Constant Descriptions

### const DIRS
- const DIRS : Array = ["Neutral", "E", "NE", "SE", "N", "S", "W", "NW", "SW"]

{{ Missing Description }}



### const DIRS_LEFT
- const DIRS_LEFT : Array = ["Neutral", "W", "NW", "SW", "N", "S", "E", "NE", "SE"]

{{ Missing Description }}




---
## Signal Descriptions

### signal data_changed
- signal data_changed()

{{ Missing Description }}




