# XYPlot
- class_name XYPlot
- extends Container
- script "res://ui/8Way/XYPlot.gd"
- scene "res://ui/8Way/XYPlot.tscn"
- version 1.10.0





---
## Property Descriptions

### var panel
- var panel : Node = $PlotPanel

{{ Missing Description }}



### var nub
- var nub : Node = $PlotPanelNub

{{ Missing Description }}



### var x_label
- var x_label : Node = $XLabel

{{ Missing Description }}



### var y_label
- var y_label : Node = $YLabel

{{ Missing Description }}



### var update_timer
- var update_timer : Node = $"%UpdateTimer"

{{ Missing Description }}



### var panel_type
- var panel_type : PanelType = PanelType.Full

{{ Missing Description }}



### var always_max
- var always_max : bool = false

{{ Missing Description }}



### var snap
- var snap : bool = true

{{ Missing Description }}



### var limit_angle
- var limit_angle : bool = false

{{ Missing Description }}



### var normalize_display
- var normalize_display : bool = true

{{ Missing Description }}



### var left_quarter
- var left_quarter : bool = false

{{ Missing Description }}



### var bottom_half
- var bottom_half : bool = false

{{ Missing Description }}



### var min_length
- var min_length : float = 0.0

{{ Missing Description }}



### var limit_range_degrees
- var limit_range_degrees : float = 90.0

{{ Missing Description }}



### var limit_center_degrees
- var limit_center_degrees : float = 0.0

{{ Missing Description }}



### var limit_symmetrical
- var limit_symmetrical : bool = false

{{ Missing Description }}



### var snap_angles
- var snap_angles : int = 8

{{ Missing Description }}



### var snap_align_to_limit_center
- var snap_align_to_limit_center : bool = true

{{ Missing Description }}



### var snap_radius
- var snap_radius : float = 0.0

{{ Missing Description }}



### var default_value
- var default_value : Vector2 = Vector2(0, 0)

{{ Missing Description }}



### var plot_panel_size
- var plot_panel_size : Vector2 = Vector2(50, 50)

{{ Missing Description }}



### var plot_panel_padding
- var plot_panel_padding : Vector2 = Vector2(0, 0)

{{ Missing Description }}



### var mouse_over
- var mouse_over : bool = false

{{ Missing Description }}



### var mouse_clicked
- var mouse_clicked : bool = false

{{ Missing Description }}



### var buffer_changed
- var buffer_changed : bool = false

{{ Missing Description }}



### var buffer_update
- var buffer_update : bool = false

{{ Missing Description }}



### var was_game_paused
- var was_game_paused : bool = false

{{ Missing Description }}



### var value_float
- var value_float : Vector2 = Vector2()

{{ Missing Description }}



### var last_di_pos
- var last_di_pos : Vector2 = null

{{ Missing Description }}



### var panel_radius
- var panel_radius : float = plot_panel_size.x

{{ Missing Description }}



### var facing
- var facing : int = 1

{{ Missing Description }}




---
## Method Descriptions

### func set_panel_type
- func set_panel_type(val)

{{ Missing Description }}



### func set_always_max
- func set_always_max(val)

{{ Missing Description }}



### func set_snap
- func set_snap(val)

{{ Missing Description }}



### func set_limit_angle
- func set_limit_angle(val)

{{ Missing Description }}



### func set_normalize_display
- func set_normalize_display(val)

{{ Missing Description }}



### func set_left_quarter
- func set_left_quarter(val)

{{ Missing Description }}



### func set_bottom_half
- func set_bottom_half(val)

{{ Missing Description }}



### func set_min_length
- func set_min_length(val)

{{ Missing Description }}



### func set_limit_range_degrees
- func set_limit_range_degrees(val)

{{ Missing Description }}



### func set_limit_center_degrees
- func set_limit_center_degrees(val)

{{ Missing Description }}



### func set_limit_symmetrical
- func set_limit_symmetrical(val)

{{ Missing Description }}



### func set_snap_angles
- func set_snap_angles(val)

{{ Missing Description }}



### func set_snap_align_to_limit_center
- func set_snap_align_to_limit_center(val)

{{ Missing Description }}



### func set_snap_radius
- func set_snap_radius(val)

{{ Missing Description }}



### func set_default_value
- func set_default_value(val)

{{ Missing Description }}



### func _ready
- func _ready()

{{ Missing Description }}



### func _process
- func _process(_delta)

{{ Missing Description }}



### func update
- func update()

{{ Missing Description }}



### func _rect_for
- func _rect_for(child) -> Rect2

{{ Missing Description }}



### func _notification
- func _notification(what)

{{ Missing Description }}



### func _on_update_timer_timeout
- func _on_update_timer_timeout()

{{ Missing Description }}



### func _on_plot_mouse_entered
- func _on_plot_mouse_entered()

{{ Missing Description }}



### func _on_plot_mouse_exited
- func _on_plot_mouse_exited()

{{ Missing Description }}



### func get_update_speed
- func get_update_speed() -> float

{{ Missing Description }}



### func _on_plot_mouse_input_event
- func _on_plot_mouse_input_event(event:InputEventMouseButton)

{{ Missing Description }}



### func midpoint
- func midpoint() -> Vector2

{{ Missing Description }}



### func update_value
- func update_value(p=null, set_buffer_update:bool=true, ignore_snap:bool=false)

{{ Missing Description }}



### func get_panel_size
- func get_panel_size() -> Vector2

{{ Missing Description }}



### func get_panel_padding
- func get_panel_padding() -> Vector2

{{ Missing Description }}



### func set_flash
- func set_flash(on)

{{ Missing Description }}



### func reset
- func reset()

{{ Missing Description }}



### func set_facing
- func set_facing(val)

{{ Missing Description }}



### func set_label
- func set_label(text)

{{ Missing Description }}



### func get_limit_vec
- func get_limit_vec() -> Vector2

{{ Missing Description }}



### func get_limit_center
- func get_limit_center() -> Vector2

{{ Missing Description }}



### func get_limit_range
- func get_limit_range() -> float

{{ Missing Description }}



### func get_default_value
- func get_default_value() -> Vector2

{{ Missing Description }}



### func get_data
- func get_data() -> Dictionary

{{ Missing Description }}



### func set_value_float
- func set_value_float(value)

{{ Missing Description }}



### func as_percentage_int_vec
- func as_percentage_int_vec(vec2:Vector2) -> Dictionary

{{ Missing Description }}



### func get_value_float
- func get_value_float() -> Vector2

{{ Missing Description }}



### func set_last_di
- func set_last_di(di)

{{ Missing Description }}




---
## Constant Descriptions

### const PROPERTY_DEFAULTS
- const PROPERTY_DEFAULTS : Dictionary = {

{{ Missing Description }}



### const TOP_LABEL_SIZE
- const TOP_LABEL_SIZE : int = 11

{{ Missing Description }}



### const BOTTOM_LABEL_SIZE
- const BOTTOM_LABEL_SIZE : int = 11

{{ Missing Description }}



### const LABEL_NEGATIVE_PADDING
- const LABEL_NEGATIVE_PADDING : int = 3

{{ Missing Description }}



### const PLOT_PANEL_BASE_PADDING
- const PLOT_PANEL_BASE_PADDING : Vector2 = Vector2(10, TOP_LABEL_SIZE+BOTTOM_LABEL_SIZE-(LABEL_NEGATIVE_PADDING*2))

{{ Missing Description }}



### const FULL_CIRCLE_SIZE
- const FULL_CIRCLE_SIZE : Vector2 = Vector2(50, 50)

{{ Missing Description }}



### const HALF_CIRCLE_SIZE
- const HALF_CIRCLE_SIZE : Vector2 = Vector2(80, 40)

{{ Missing Description }}



### const QUARTER_CIRCLE_SIZE
- const QUARTER_CIRCLE_SIZE : Vector2 = Vector2(45, 45)

{{ Missing Description }}



### const FULL_CIRCLE_PADDING
- const FULL_CIRCLE_PADDING : Vector2 = Vector2(0, 0)

{{ Missing Description }}



### const HALF_CIRCLE_PADDING
- const HALF_CIRCLE_PADDING : Vector2 = Vector2(0, 5)

{{ Missing Description }}



### const QUARTER_CIRCLE_PADDING
- const QUARTER_CIRCLE_PADDING : Vector2 = Vector2(2.5, 2.5)

{{ Missing Description }}



### const PERCENT_MAX
- const PERCENT_MAX : int = 100

{{ Missing Description }}



### const SNAP_AMOUNT
- const SNAP_AMOUNT : float = 0.1

{{ Missing Description }}




---
## Signal Descriptions

### signal data_changed
- signal data_changed()

{{ Missing Description }}



### signal pos_data_changed
- signal pos_data_changed(pos, change)

{{ Missing Description }}




