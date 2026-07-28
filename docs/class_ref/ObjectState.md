# ObjectState
- class_name ObjectState
- extends StateInterface
- script "res://ObjectState.gd"
- version 1.10.0





---
## Property Descriptions

### var _c_Physics
- var _c_Physics : int = 0

{{ Missing Description }}



### var apply_forces
- var apply_forces : bool = false

{{ Missing Description }}



### var apply_fric
- var apply_fric : bool = false

While ``true``, the host objects [`ground_friction`](class_ref/BaseObj.md#var-ground_friction) or [`air_friction`](class_ref/BaseObj.md#var-air_friction) will take effect every tick.

Stacks with [`custom_x_fric`](#var-custom_x_fric) and [`custom_y_fric`](#var-custom_y_fric)



### var apply_grav
- var apply_grav : bool = false

{{ Missing Description }}



### var reset_momentum
- var reset_momentum : bool = false

{{ Missing Description }}



### var reset_x_momentum
- var reset_x_momentum : bool = false

{{ Missing Description }}



### var reset_y_momentum
- var reset_y_momentum : bool = false

{{ Missing Description }}



### var _c_Custom_Physics
- var _c_Custom_Physics : int = 0

{{ Missing Description }}



### var apply_custom_x_fric
- var apply_custom_x_fric : bool = false

{{ Missing Description }}



### var apply_custom_y_fric
- var apply_custom_y_fric : bool = false

{{ Missing Description }}



### var apply_custom_grav
- var apply_custom_grav : bool = false

{{ Missing Description }}



### var apply_forces_no_limit
- var apply_forces_no_limit : bool = false

{{ Missing Description }}



### var custom_x_fric
- var custom_x_fric : fixed = "0.0"

The percentage of current x velocity the host object will lose every tick. *(e.g. if set to 0.5, the object will lose half of it's current x velocity)*

Only takes effect if [`apply_custom_x_fric`](#var-apply_custom_x_fric) is on.



### var custom_y_fric
- var custom_y_fric : fixed = "0.0"

The percentage of current y velocity the host object will lose every tick. *(e.g. if set to 0.5, the object will lose half of it's current y velocity)*

Only takes effect if [`apply_custom_y_fric`](#var-apply_custom_y_fric) is on.



### var custom_grav
- var custom_grav : fixed = "0.0"

{{ Missing Description }}



### var custom_grav_max_fall_speed
- var custom_grav_max_fall_speed : fixed = "0.0"

{{ Missing Description }}



### var apply_custom_limits
- var apply_custom_limits : bool = false

{{ Missing Description }}



### var custom_max_air_speed
- var custom_max_air_speed : fixed = "15.0"

{{ Missing Description }}



### var custom_max_ground_speed
- var custom_max_ground_speed : fixed = "10.0"

{{ Missing Description }}



### var _c_Animation_and_Length
- var _c_Animation_and_Length : int = 0

{{ Missing Description }}



### var fallback_state
- var fallback_state : String = "Wait"

{{ Missing Description }}



### var sprite_animation
- var sprite_animation : String = ""

{{ Missing Description }}



### var anim_length
- var anim_length : int = 1

The duration of the state, in game ticks. Has no effect if [`endless`](#var-endless) is `true`.

*__TIP:__ When designing characters to be balanced against the vanilla cast, this should be at least 10 frames in most cases.*



### var sprite_anim_length
- var sprite_anim_length : int = -1

The number of sprite frames used for this state's animation. If left at -1, this value defaults to the number of frames that exist in the assigned animation, or [`anim_length`](#var-anim_length) if no animation is set at spawn time, but it can be set separately for certain use cases (e.g. shorter looping animations)



### var ticks_per_frame
- var ticks_per_frame : int = 1

How long, in game ticks, that each sprite frame will be displayed for. This is the inverse of FPS. 1 tick per frame will play at 60 FPS, 2 ticks per frame will play at 30 FPS, 4 ticks per frame will play at 15 FPS, etc.



### var loop_animation
- var loop_animation : bool = false

{{ Missing Description }}



### var animation_loop_start
- var animation_loop_start : int = 0

{{ Missing Description }}



### var absolute_loop
- var absolute_loop : bool = false

{{ Missing Description }}



### var refresh_loop
- var refresh_loop : bool = true

{{ Missing Description }}



### var endless
- var endless : bool = false

If `true`, the state will not end upon reaching the end of [`anim_length`](#var-anim_length), and must be interrupted by other means.

WARNING: if two players enter an endless animation with no means to cancel it, the game may soft-lock!

NOTE: Should generally always be used in BaseProjectile's, unless you otherwise want states to auto-transition into their [`fallback_state`](#var-fallback_state).



### var disable_at_end
- var disable_at_end : bool = false

{{ Missing Description }}



### var _c_Static_Force
- var _c_Static_Force : int = 0

{{ Missing Description }}



### var force_dir_x
- var force_dir_x : fixed = "0.0"

{{ Missing Description }}



### var force_dir_y
- var force_dir_y : fixed = "0.0"

{{ Missing Description }}



### var force_speed
- var force_speed : fixed = "0.0"

{{ Missing Description }}



### var force_tick
- var force_tick : int = 0

{{ Missing Description }}



### var _c_Enter_Static_Force
- var _c_Enter_Static_Force : int = 0

{{ Missing Description }}



### var enter_force_dir_x
- var enter_force_dir_x : fixed = "0.0"

{{ Missing Description }}



### var enter_force_dir_y
- var enter_force_dir_y : fixed = "0.0"

{{ Missing Description }}



### var enter_force_speed
- var enter_force_speed : fixed = "0.0"

{{ Missing Description }}



### var _c_Particles
- var _c_Particles : int = 0

{{ Missing Description }}



### var particle_scene
- var particle_scene : PackedScene = null

{{ Missing Description }}



### var particle_position
- var particle_position : Vector2 = Vector2()

{{ Missing Description }}



### var spawn_particle_on_enter
- var spawn_particle_on_enter : bool = false

{{ Missing Description }}



### var _c_Screenshake
- var _c_Screenshake : int = 0

{{ Missing Description }}



### var state_screenshake_tick
- var state_screenshake_tick : int = -1

{{ Missing Description }}



### var state_screenshake_dir
- var state_screenshake_dir : Vector2 = Vector2()

{{ Missing Description }}



### var state_screenshake_length
- var state_screenshake_length : float = 0.25

{{ Missing Description }}



### var state_screenshake_amount
- var state_screenshake_amount : int = 10

{{ Missing Description }}



### var _c_TimedParticles
- var _c_TimedParticles : int = 0

{{ Missing Description }}



### var timed_particle_scene
- var timed_particle_scene : PackedScene = null

{{ Missing Description }}



### var timed_particle_position
- var timed_particle_position : Vector2 = Vector2()

{{ Missing Description }}



### var timed_spawn_particle_tick
- var timed_spawn_particle_tick : int = 1

{{ Missing Description }}



### var _c_Sfx
- var _c_Sfx : int = 0

{{ Missing Description }}



### var enter_sfx
- var enter_sfx : AudioStream = null

{{ Missing Description }}



### var enter_sfx_volume
- var enter_sfx_volume : float = -15.0

{{ Missing Description }}



### var sfx
- var sfx : AudioStream = null

{{ Missing Description }}



### var sfx_tick
- var sfx_tick : int = 1

{{ Missing Description }}



### var sfx_volume
- var sfx_volume : float = -15.0

{{ Missing Description }}



### var sfx_pitch_variation
- var sfx_pitch_variation : float = 0.1

{{ Missing Description }}



### var override_same_sfx
- var override_same_sfx : bool = false

{{ Missing Description }}



### var override_same_wav
- var override_same_wav : bool = false

{{ Missing Description }}



### var _c_Projectiles
- var _c_Projectiles : int = 0

{{ Missing Description }}



### var projectile_scene
- var projectile_scene : PackedScene

{{ Missing Description }}



### var projectile_tick
- var projectile_tick : int = 1

{{ Missing Description }}



### var projectile_pos_x
- var projectile_pos_x : int = 0

{{ Missing Description }}



### var projectile_pos_y
- var projectile_pos_y : int = 0

{{ Missing Description }}



### var projectile_local_pos
- var projectile_local_pos : bool = true

{{ Missing Description }}



### var projectile_match_facing
- var projectile_match_facing : bool = false

{{ Missing Description }}



### var _c_Other
- var _c_Other : int = 0

{{ Missing Description }}



### var extra_parry_hitlag
- var extra_parry_hitlag : int = 0

{{ Missing Description }}



### var _c_Flip
- var _c_Flip : int = 0

{{ Missing Description }}



### var flip_frame
- var flip_frame : int = -1

{{ Missing Description }}



### var force_same_direction_as_previous_state
- var force_same_direction_as_previous_state : bool = false

{{ Missing Description }}



### var _c_Meta
- var _c_Meta : int = 0

{{ Missing Description }}



### var host_commands
- var host_commands : Dictionary = {

{{ Missing Description }}



### var earliest_hitbox
- var earliest_hitbox : int = 0

{{ Missing Description }}



### var earliest_hitbox_node
- var earliest_hitbox_node : Hitbox = null

{{ Missing Description }}



### var is_guard_break
- var is_guard_break : bool = false

{{ Missing Description }}



### var _c_Auto
- var _c_Auto : int = 0

{{ Missing Description }}



### var throw_positions
- var throw_positions : Dictionary = {}

{{ Missing Description }}



### var enter_sfx_player
- var enter_sfx_player : VariableSound2D

{{ Missing Description }}



### var sfx_player
- var sfx_player : VariableSound2D

{{ Missing Description }}



### var is_grab
- var is_grab : bool = false

{{ Missing Description }}



### var current_tick
- var current_tick : int = -1

{{ Missing Description }}



### var current_real_tick
- var current_real_tick : int = -1

{{ Missing Description }}



### var start_tick
- var start_tick : int = -1

{{ Missing Description }}



### var last_facing
- var last_facing : int = 1

{{ Missing Description }}



### var fixed
- var fixed : FixedMath

{{ Missing Description }}



### var was_blocked
- var was_blocked : bool = false

{{ Missing Description }}



### var number_of_hits_blocked
- var number_of_hits_blocked : int = 0

{{ Missing Description }}



### var native
- var native : NativeMethods

{{ Missing Description }}



### var anim_name
- var anim_name : String

{{ Missing Description }}



### var property_list
- var property_list : PoolStringArray

{{ Missing Description }}



### var has_hitboxes
- var has_hitboxes : bool = false

{{ Missing Description }}



### var current_hurtbox
- var current_hurtbox : UNKNOWN_TYPE = null

{{ Missing Description }}



### var same_as_last_state
- var same_as_last_state : bool = false

{{ Missing Description }}



### var host_command_nodes
- var host_command_nodes : Dictionary = {

{{ Missing Description }}



### var hitbox_start_frames
- var hitbox_start_frames : Dictionary = {

{{ Missing Description }}



### var hurtbox_state_change_frames
- var hurtbox_state_change_frames : Dictionary = {

{{ Missing Description }}



### var limb_hurtboxes
- var limb_hurtboxes : Array = []

{{ Missing Description }}



### var all_hitbox_nodes
- var all_hitbox_nodes : Array = []

{{ Missing Description }}



### var frame_methods
- var frame_methods : Array = []

{{ Missing Description }}



### var frame_methods_shared
- var frame_methods_shared : Array = []

{{ Missing Description }}



### var max_tick
- var max_tick : int = -1

{{ Missing Description }}



### var max_tick_shared
- var max_tick_shared : int = -1

{{ Missing Description }}



### var exit_tick
- var exit_tick : int = -1

{{ Missing Description }}




---
## Method Descriptions

### func apply_enter_force
- func apply_enter_force()

{{ Missing Description }}



### func apply_timed_force
- func apply_timed_force()

{{ Missing Description }}



### func _on_hit_something
- func _on_hit_something(obj, hitbox)

{{ Missing Description }}



### func get_projectile_pos
- func get_projectile_pos() -> Dictionary

{{ Missing Description }}



### func get_projectile_data
- func get_projectile_data() -> UNKNOWN_TYPE

{{ Missing Description }}



### func process_projectile
- func process_projectile(_projectile)

{{ Missing Description }}



### func get_active_hitboxes
- func get_active_hitboxes() -> Array

{{ Missing Description }}



### func get_active_hurtboxes
- func get_active_hurtboxes() -> UNKNOWN_TYPE

{{ Missing Description }}



### func is_hurtbox_active
- func is_hurtbox_active(hurtbox:LimbHurtbox) -> UNKNOWN_TYPE

{{ Missing Description }}



### func _tick_before
- func _tick_before()

{{ Missing Description }}



### func process_feint
- func process_feint() -> String

*Unused. Returns [`fallback_state`](#var-fallback_state).*



### func spawn_exported_projectile
- func spawn_exported_projectile()

{{ Missing Description }}



### func spawn_enter_particle
- func spawn_enter_particle()

{{ Missing Description }}



### func _tick_shared
- func _tick_shared() -> String

{{ Missing Description }}



### func process_hitboxes
- func process_hitboxes()

{{ Missing Description }}



### func process_hurtboxes
- func process_hurtboxes()

{{ Missing Description }}



### func copy_data
- func copy_data() -> Variant

{{ Missing Description }}



### func _copy_to
- func _copy_to(state:ObjectState)

{{ Missing Description }}



### func copy_to
- func copy_to(state:ObjectState)

{{ Missing Description }}



### func copy_hurtbox_states
- func copy_hurtbox_states(state:ObjectState)

{{ Missing Description }}



### func activate_hitbox
- func activate_hitbox(hitbox)

{{ Missing Description }}



### func terminate_hitboxes
- func terminate_hitboxes()

{{ Missing Description }}



### func deactivate_hitbox
- func deactivate_hitbox(hitbox)

{{ Missing Description }}



### func init
- func init()

{{ Missing Description }}



### func has_upcoming_host_command
- func has_upcoming_host_command(command_name, after_tick:int=-1) -> bool

{{ Missing Description }}



### func has_active_or_upcoming_hitbox
- func has_active_or_upcoming_hitbox(after_tick:int=-1) -> bool

{{ Missing Description }}



### func get_host_command
- func get_host_command(command_name) -> UNKNOWN_TYPE

{{ Missing Description }}



### func update_property_list
- func update_property_list()

{{ Missing Description }}



### func play_enter_sfx
- func play_enter_sfx()

{{ Missing Description }}



### func setup_audio
- func setup_audio()

{{ Missing Description }}



### func _make_sfx_player
- func _make_sfx_player(stream:AudioStream, volume:float) -> VariableSound2D

{{ Missing Description }}



### func setup_hitboxes
- func setup_hitboxes()

{{ Missing Description }}



### func setup_hurtboxes
- func setup_hurtboxes()

{{ Missing Description }}



### func __on_hit_something
- func __on_hit_something(obj, hitbox)

{{ Missing Description }}



### func on_got_perfect_parried
- func on_got_perfect_parried()

{{ Missing Description }}



### func on_got_blocked
- func on_got_blocked()

{{ Missing Description }}



### func on_got_blocked_by
- func on_got_blocked_by(who)

{{ Missing Description }}



### func on_got_perfect_parried_by
- func on_got_perfect_parried_by(who)

{{ Missing Description }}



### func __on_got_parried
- func __on_got_parried()

{{ Missing Description }}



### func _got_parried
- func _got_parried()

{{ Missing Description }}



### func detect
- func detect(obj)

{{ Missing Description }}



### func spawn_particle_relative
- func spawn_particle_relative(scene:PackedScene, pos:Vector2=Vector2(), dir:Vector2=Vector2.RIGHT) -> ParticleEffect

{{ Missing Description }}



### func _enter_shared
- func _enter_shared()

{{ Missing Description }}



### func _exit_shared
- func _exit_shared()

{{ Missing Description }}



### func xy_to_dir
- func xy_to_dir(x, y, mul:fixed="1.0", div:fixed="100.0") -> Dictionary

{{ Missing Description }}



### func update_sprite_frame
- func update_sprite_frame()

{{ Missing Description }}




---
## Signal Descriptions

### signal state_started
- signal state_started()

{{ Missing Description }}



### signal state_ended
- signal state_ended()

{{ Missing Description }}




