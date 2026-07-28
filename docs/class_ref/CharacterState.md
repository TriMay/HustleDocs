# CharacterState
- class_name CharacterState
- extends ObjectState
- script "res://characters/states/CharState.gd"
- version 1.10.0





---
## Property Descriptions

### var _c_Menu
- export var _c_Menu : int = 0

{{ Missing Description }}



### var title
- export var title : String

The name of the state shown in game. If left blank it will default to the node name.



### var show_in_menu
- export var show_in_menu : bool = true

{{ Missing Description }}



### var type
- export var type : ActionType = null

{{ Missing Description }}



### var data_ui_scene
- export var data_ui_scene : PackedScene = null

{{ Missing Description }}



### var button_texture
- export var button_texture : Texture = null

{{ Missing Description }}



### var flip_icon
- export var flip_icon : bool = true

{{ Missing Description }}



### var flip_with_facing
- export var flip_with_facing : bool = false

{{ Missing Description }}



### var _c_Air_Data
- export var _c_Air_Data : int = 0

{{ Missing Description }}



### var air_type
- export var air_type : AirType = AirType.Grounded

{{ Missing Description }}



### var uses_air_movement
- export var uses_air_movement : bool = false

{{ Missing Description }}



### var ignore_air_option_use_in_combos
- export var ignore_air_option_use_in_combos : bool = false

{{ Missing Description }}



### var land_cancel
- export var land_cancel : bool = false

{{ Missing Description }}



### var landing_recovery
- export var landing_recovery : int = -1

{{ Missing Description }}



### var min_land_cancel_frame
- export var min_land_cancel_frame : int = -1

{{ Missing Description }}



### var land_cancel_state
- export var land_cancel_state : String = "Landing"

{{ Missing Description }}



### var _c_Interrupt_Data
- export var _c_Interrupt_Data : int = 0

{{ Missing Description }}



### var iasa_at
- export var iasa_at : int = -1

{{ Missing Description }}



### var iasa_on_hit
- export var iasa_on_hit : int = -1

{{ Missing Description }}



### var iasa_on_hit_on_block
- export var iasa_on_hit_on_block : bool = true

{{ Missing Description }}



### var interrupt_frames
- export var interrupt_frames : Array = []

{{ Missing Description }}



### var throw_techable
- export var throw_techable : bool = false

{{ Missing Description }}



### var interruptible_on_opponent_turn
- export var interruptible_on_opponent_turn : bool = false

{{ Missing Description }}



### var update_facing_on_exit
- export var update_facing_on_exit : bool = true

{{ Missing Description }}



### var dynamic_iasa
- export var dynamic_iasa : bool = true

{{ Missing Description }}



### var backdash_iasa
- export var backdash_iasa : bool = false

{{ Missing Description }}



### var allow_framecheat
- export var allow_framecheat : bool = false

{{ Missing Description }}



### var next_state_on_hold
- export var next_state_on_hold : bool = true

{{ Missing Description }}



### var next_state_on_hold_on_opponent_turn
- export var next_state_on_hold_on_opponent_turn : bool = false

{{ Missing Description }}



### var combo_only
- export var combo_only : bool = false

{{ Missing Description }}



### var neutral_only
- export var neutral_only : bool = false

{{ Missing Description }}



### var end_feint
- export var end_feint : bool = true

{{ Missing Description }}



### var usable_from_whiff_cancel_if_possible
- export var usable_from_whiff_cancel_if_possible : bool = true

{{ Missing Description }}



### var count_projectile_hits
- export var count_projectile_hits : bool = true

{{ Missing Description }}



### var hold_restart
- export var hold_restart : String = ""

{{ Missing Description }}



### var starting_iasa_at
- var starting_iasa_at : int = -1

{{ Missing Description }}



### var starting_interrupt_frames
- var starting_interrupt_frames : Array = []

{{ Missing Description }}



### var _c_Interrupt_Categories
- export var _c_Interrupt_Categories : int = 0

{{ Missing Description }}



### var busy_interrupt_type
- export var busy_interrupt_type : BusyInterrupt = BusyInterrupt.Normal

{{ Missing Description }}



### var burst_cancellable
- export var burst_cancellable : bool = true

{{ Missing Description }}



### var burstable
- export var burstable : bool = true

{{ Missing Description }}



### var self_hit_cancellable
- export var self_hit_cancellable : bool = true

{{ Missing Description }}



### var self_interruptable
- export var self_interruptable : bool = true

{{ Missing Description }}



### var reversible
- export var reversible : bool = true

{{ Missing Description }}



### var instant_cancellable
- export var instant_cancellable : bool = true

{{ Missing Description }}



### var force_feintable
- export var force_feintable : bool = false

{{ Missing Description }}



### var can_feint_if_possible
- export var can_feint_if_possible : bool = true

{{ Missing Description }}



### var selectable
- export var selectable : bool = true

{{ Missing Description }}



### var interrupt_from_string
- export var interrupt_from_string : String

{{ Missing Description }}



### var interrupt_into_string
- export var interrupt_into_string : String

{{ Missing Description }}



### var hit_cancel_into_string
- export var hit_cancel_into_string : String

{{ Missing Description }}



### var interrupt_exceptions_string
- export var interrupt_exceptions_string : String

{{ Missing Description }}



### var hit_cancel_exceptions_string
- export var hit_cancel_exceptions_string : String

{{ Missing Description }}



### var always_usable
- export var always_usable : bool = false

{{ Missing Description }}



### var _c_Stances
- export var _c_Stances : int = 0

{{ Missing Description }}



### var allowed_stances_string
- export var allowed_stances_string : String = "Normal"

{{ Missing Description }}



### var change_stance_to
- export var change_stance_to : String = ""

{{ Missing Description }}



### var _c_Misc
- export var _c_Misc : int = 0

{{ Missing Description }}



### var release_opponent_on_startup
- export var release_opponent_on_startup : bool = false

{{ Missing Description }}



### var release_opponent_on_exit
- export var release_opponent_on_exit : bool = false

{{ Missing Description }}



### var initiative_effect
- export var initiative_effect : bool = false

{{ Missing Description }}



### var initiative_startup_reduction_amount
- export var initiative_startup_reduction_amount : int = 0

{{ Missing Description }}



### var apply_pushback
- export var apply_pushback : bool = true

{{ Missing Description }}



### var beats_backdash
- export var beats_backdash : bool = false

{{ Missing Description }}



### var no_collision_start_frame
- export var no_collision_start_frame : int = -1

{{ Missing Description }}



### var no_collision_end_frame
- export var no_collision_end_frame : int = -1

{{ Missing Description }}



### var can_be_counterhit
- export var can_be_counterhit : bool = true

{{ Missing Description }}



### var tick_priority
- export var tick_priority : int = 0

{{ Missing Description }}



### var velocity_forward_meter_gain_multiplier
- export var velocity_forward_meter_gain_multiplier : fixed = "1.0"

{{ Missing Description }}



### var whiff_meter_gain_multiplier
- export var whiff_meter_gain_multiplier : fixed = "1.0"

{{ Missing Description }}



### var draw_cancel_on_block
- export var draw_cancel_on_block : bool = false

{{ Missing Description }}



### var draw_cancel_on_block_min_tick
- export var draw_cancel_on_block_min_tick : int = 0

{{ Missing Description }}



### var _c_Super
- export var _c_Super : int = 0

{{ Missing Description }}



### var super_level_
- export var super_level_ : int = 0

{{ Missing Description }}



### var supers_used_
- export var supers_used_ : int = -1

{{ Missing Description }}



### var super_freeze_ticks_
- export var super_freeze_ticks_ : int = 15

{{ Missing Description }}



### var super_effect_
- export var super_effect_ : bool = false

{{ Missing Description }}



### var scale_combo_meter_
- export var scale_combo_meter_ : bool = false

{{ Missing Description }}



### var force_super_effect
- export var force_super_effect : bool = false

{{ Missing Description }}



### var initiative_effect_spawned
- var initiative_effect_spawned : bool = false

{{ Missing Description }}



### var dash_iasa
- var dash_iasa : bool = false

{{ Missing Description }}



### var started_in_air
- var started_in_air : bool = false

{{ Missing Description }}



### var entered_in_air
- var entered_in_air : bool = false

{{ Missing Description }}



### var hit_yet
- var hit_yet : bool = false

{{ Missing Description }}



### var hit_anything
- var hit_anything : bool = false

{{ Missing Description }}



### var character_state_was_blocked
- var character_state_was_blocked : bool = false

{{ Missing Description }}



### var hit_cancelled
- var hit_cancelled : bool = false

{{ Missing Description }}



### var started_during_combo
- var started_during_combo : bool = false

{{ Missing Description }}



### var hit_hit_cancellable_projectile
- var hit_hit_cancellable_projectile : bool = false

{{ Missing Description }}



### var hit_fighter
- var hit_fighter : bool = false

{{ Missing Description }}



### var feinted_last
- var feinted_last : bool = false

{{ Missing Description }}



### var is_brace
- var is_brace : bool = false

{{ Missing Description }}



### var feinting
- var feinting : bool = false

{{ Missing Description }}



### var land_cancelled
- var land_cancelled : bool = false

{{ Missing Description }}



### var interrupt_into
- var interrupt_into : Array = []

{{ Missing Description }}



### var interrupt_from
- var interrupt_from : Array = []

{{ Missing Description }}



### var interrupt_exceptions
- var interrupt_exceptions : Array = []

{{ Missing Description }}



### var hit_cancel_into
- var hit_cancel_into : Array = []

{{ Missing Description }}



### var hit_cancel_exceptions
- var hit_cancel_exceptions : Array = []

{{ Missing Description }}



### var busy_interrupt_into
- var busy_interrupt_into : Array = []

{{ Missing Description }}



### var allowed_stances
- var allowed_stances : Array = []

{{ Missing Description }}



### var usable_requirement_nodes
- var usable_requirement_nodes : Array = []

{{ Missing Description }}



### var is_hurt_state
- var is_hurt_state : bool = false

{{ Missing Description }}



### var start_interruptible_on_opponent_turn
- var start_interruptible_on_opponent_turn : bool = false

{{ Missing Description }}



### var initiative_startup_reduction
- var initiative_startup_reduction : bool = false

{{ Missing Description }}




---
## Method Descriptions

### func _frame_0_shared
- func _frame_0_shared()

{{ Missing Description }}



### func get_interrupt_into
- func get_interrupt_into() -> Array

{{ Missing Description }}



### func get_interrupt_from
- func get_interrupt_from() -> Array

{{ Missing Description }}



### func get_interrupt_exceptions
- func get_interrupt_exceptions() -> Array

{{ Missing Description }}



### func get_hit_cancel_into
- func get_hit_cancel_into() -> Array

{{ Missing Description }}



### func get_hit_cancel_exceptions
- func get_hit_cancel_exceptions() -> Array

{{ Missing Description }}



### func get_busy_interrupt_into
- func get_busy_interrupt_into() -> Array

{{ Missing Description }}



### func get_allowed_stances
- func get_allowed_stances() -> Array

{{ Missing Description }}



### func init
- func init()

{{ Missing Description }}



### func get_hold_restart
- func get_hold_restart() -> String

{{ Missing Description }}



### func get_ui_category
- func get_ui_category() -> String

{{ Missing Description }}



### func is_usable_with_grounded_check
- func is_usable_with_grounded_check(force_aerial:bool=false, force_grounded:bool=false) -> bool

{{ Missing Description }}



### func is_usable
- func is_usable() -> bool

{{ Missing Description }}



### func get_velocity_forward_meter_gain_multiplier
- func get_velocity_forward_meter_gain_multiplier() -> fixed

{{ Missing Description }}



### func get_categories
- func get_categories(string:String) -> Array

{{ Missing Description }}



### func _enter_shared
- func _enter_shared()

{{ Missing Description }}



### func allowed_in_stance
- func allowed_in_stance() -> String

{{ Missing Description }}



### func enable_interrupt
- func enable_interrupt(check_opponent:bool=true, remove_hitlag:bool=false)

{{ Missing Description }}



### func enable_hit_cancel
- func enable_hit_cancel(projectile:bool=false)

{{ Missing Description }}



### func _on_hit_something
- func _on_hit_something(obj, hitbox)

{{ Missing Description }}



### func _can_hit_cancel
- func _can_hit_cancel(obj, hitbox) -> bool

{{ Missing Description }}



### func can_hit_cancel
- func can_hit_cancel() -> bool

{{ Missing Description }}



### func try_hit_cancel
- func try_hit_cancel(obj, hitbox)

{{ Missing Description }}



### func process_hitboxes
- func process_hitboxes() -> bool

{{ Missing Description }}



### func spawn_exported_projectile
- func spawn_exported_projectile()

{{ Missing Description }}



### func initiative_effect
- func initiative_effect()

{{ Missing Description }}



### func _tick_shared
- func _tick_shared() -> String

{{ Missing Description }}



### func can_land_cancel
- func can_land_cancel() -> bool

{{ Missing Description }}



### func _on_land_cancel
- func _on_land_cancel()

{{ Missing Description }}



### func get_last_action_text
- func get_last_action_text() -> String

{{ Missing Description }}



### func _tick_after
- func _tick_after()

{{ Missing Description }}



### func update_parameters
- func update_parameters()

{{ Missing Description }}



### func on_continue
- func on_continue()

{{ Missing Description }}



### func can_feint
- func can_feint() -> bool

{{ Missing Description }}



### func can_interrupt
- func can_interrupt() -> bool

{{ Missing Description }}



### func on_got_hit
- func on_got_hit()

{{ Missing Description }}



### func opponent_turn_interrupt
- func opponent_turn_interrupt()

{{ Missing Description }}



### func _exit_shared
- func _exit_shared()

{{ Missing Description }}



### func flip_allowed
- func flip_allowed() -> bool

{{ Missing Description }}



### func on_interrupt
- func on_interrupt()

{{ Missing Description }}



### func on_got_blocked
- func on_got_blocked()

{{ Missing Description }}



### func update_sprite_frame
- func update_sprite_frame()

{{ Missing Description }}




---
## Constant Descriptions

### const WHIFF_SUPER_GAIN
- const WHIFF_SUPER_GAIN : int = 10

{{ Missing Description }}




---
## Signal Descriptions

### signal state_interruptable
- signal state_interruptable()

{{ Missing Description }}



### signal state_hit_cancellable
- signal state_hit_cancellable()

{{ Missing Description }}




