# Hitbox
- class_name Hitbox
- extends CollisionBox
- script "res://mechanics/Hitbox.gd"
- version 1.10.0





---
## Property Descriptions

### var HIT_PARTICLE
- var HIT_PARTICLE : PackedScene = preload("res://fx/HitEffect1.tscn")

{{ Missing Description }}



### var activated
- var activated : bool = true

{{ Missing Description }}



### var _c_Damage
- var _c_Damage : int = 0

{{ Missing Description }}



### var damage
- var damage : int = 0

{{ Missing Description }}



### var damage_in_combo
- var damage_in_combo : int = -1

{{ Missing Description }}



### var minimum_damage
- var minimum_damage : int = 0

{{ Missing Description }}



### var chip_damage_modifier
- var chip_damage_modifier : fixed = "1.0"

{{ Missing Description }}



### var _c_Hit_Properties
- var _c_Hit_Properties : int = 0

{{ Missing Description }}



### var hitbox_type
- var hitbox_type : HitboxType = HitboxType.Normal

{{ Missing Description }}



### var hitstun_ticks
- var hitstun_ticks : int = 30

{{ Missing Description }}



### var combo_hitstun_ticks
- var combo_hitstun_ticks : int = -1

{{ Missing Description }}



### var hitlag_ticks
- var hitlag_ticks : int = 4

{{ Missing Description }}



### var victim_hitlag
- var victim_hitlag : int = -1

{{ Missing Description }}



### var combo_victim_hitlag
- var combo_victim_hitlag : int = -1

{{ Missing Description }}



### var damage_proration
- var damage_proration : int = 0

{{ Missing Description }}



### var scale_combo
- var scale_combo : bool = true

{{ Missing Description }}



### var combo_scaling_amount
- var combo_scaling_amount : int = 1

{{ Missing Description }}



### var cancellable
- var cancellable : bool = true

{{ Missing Description }}



### var increment_combo
- var increment_combo : bool = true

{{ Missing Description }}



### var hits_otg
- var hits_otg : bool = false

{{ Missing Description }}



### var hits_vs_standing
- var hits_vs_standing : bool = true

{{ Missing Description }}



### var hits_vs_grounded
- var hits_vs_grounded : bool = true

{{ Missing Description }}



### var hits_vs_aerial
- var hits_vs_aerial : bool = true

{{ Missing Description }}



### var can_counter_hit
- var can_counter_hit : bool = true

{{ Missing Description }}



### var di_modifier
- var di_modifier : fixed = "1.0"

{{ Missing Description }}



### var sdi_modifier
- var sdi_modifier : fixed = "1.0"

{{ Missing Description }}



### var meter_gain_modifier
- var meter_gain_modifier : fixed = "1.0"

{{ Missing Description }}



### var parry_meter_gain
- var parry_meter_gain : int = -1

{{ Missing Description }}



### var ignore_armor
- var ignore_armor : bool = false

{{ Missing Description }}



### var followup_state
- var followup_state : String = ""

{{ Missing Description }}



### var force_grounded
- var force_grounded : bool = false

{{ Missing Description }}



### var can_clash
- var can_clash : bool = true

{{ Missing Description }}



### var hits_vs_dizzy
- var hits_vs_dizzy : bool = true

{{ Missing Description }}



### var beats_grab
- var beats_grab : bool = true

{{ Missing Description }}



### var hits_projectiles
- var hits_projectiles : bool = true

{{ Missing Description }}



### var ignore_projectile_armor
- var ignore_projectile_armor : bool = false

{{ Missing Description }}



### var allowed_to_hit_own_team
- var allowed_to_hit_own_team : bool = true

{{ Missing Description }}



### var _c_Block_Properties
- var _c_Block_Properties : int = 0

{{ Missing Description }}



### var guard_break
- var guard_break : bool = false

If ``true``, this hitbox will bypass the opponents block unless they perfect parry.



### var guard_break_proration
- var guard_break_proration : int = 1

{{ Missing Description }}



### var block_punishable
- var block_punishable : bool = false

If ``false``, hitting the opponent while they are soft blocking (without a perfect parry) will cause the player to gain their next interrupt turn on their opponents next turn. This generally means that if ``true``, the player will not get a turn when hitting the opponents block.

Has no effect if [block_cancel_allowed](#prop_block_cancel_allowed) is ``false``, or if the parent CharacterState's [interruptible_on_opponent_turn](class_ref/CharacterState#var_interruptible_on_opponent_turn) is ``true``."



### var parriable
- var parriable : bool = true

{{ Missing Description }}



### var block_cancel_allowed
- var block_cancel_allowed : bool = true

If ``true``, hitting the opponent while they are blocking will grant them an interrupt turn. Note that if the opponent perfect parries, they will gain an interrupt turn regardless of what value this is set to.



### var plus_frames
- var plus_frames : int = 0

The amount of ticks the start of the opponents next state will be delayed for after hitting them while they are soft blocking (without a perfect parry). Negative values will cause the attacker to be delayed instead.

*__Tip:__ values should generally range from -1 to +4 depending on speed, size, and other aspects, while projectiles hitboxes should generally be +2. You can always check the base roster for \"balancing advice\"*



### var hit_height
- var hit_height : HitHeight = HitHeight.Mid

The height the opponent must select during for a block in order to Perfect Parry this hitbox. (*Note that the opponent must also select the tick they are getting hit in order to perfect parry*)

A height of Mid counts as height of High.



### var _c_Grouping
- var _c_Grouping : int = 0

{{ Missing Description }}



### var priority
- var priority : int = 0

{{ Missing Description }}



### var group
- var group : int = 0

{{ Missing Description }}



### var _c_Fx
- var _c_Fx : int = 0

{{ Missing Description }}



### var screenshake_amount
- var screenshake_amount : int = 4

{{ Missing Description }}



### var screenshake_frames
- var screenshake_frames : int = -1

{{ Missing Description }}



### var hit_particle
- var hit_particle : PackedScene

{{ Missing Description }}



### var replace_hit_particle
- var replace_hit_particle : bool = false

{{ Missing Description }}



### var camera_bump_dir
- var camera_bump_dir : Vector2 = Vector2()

{{ Missing Description }}



### var whiff_particle
- var whiff_particle : PackedScene = null

{{ Missing Description }}



### var bump_on_whiff
- var bump_on_whiff : bool = false

{{ Missing Description }}



### var rumble
- var rumble : bool = true

{{ Missing Description }}



### var _c_Sfx
- var _c_Sfx : int = 0

{{ Missing Description }}



### var whiff_sound
- var whiff_sound : AudioStream = preload("res://sound/common/whiff1.wav")

{{ Missing Description }}



### var hit_sound
- var hit_sound : AudioStream = preload("res://sound/common/hit1.wav")

{{ Missing Description }}



### var hit_bass_sound
- var hit_bass_sound : AudioStream = preload("res://sound/common/hit_bass.wav")

{{ Missing Description }}



### var whiff_sound_volume
- var whiff_sound_volume : float = -8.0

{{ Missing Description }}



### var hit_sound_volume
- var hit_sound_volume : float = -5.0

{{ Missing Description }}



### var bass_sound_volume
- var bass_sound_volume : float = -5.0

{{ Missing Description }}



### var bass_on_whiff
- var bass_on_whiff : bool = false

{{ Missing Description }}



### var override_same_sfx
- var override_same_sfx : bool = false

{{ Missing Description }}



### var override_same_wav
- var override_same_wav : bool = false

{{ Missing Description }}



### var sfx_pitch_variation
- var sfx_pitch_variation : float = 0.1

{{ Missing Description }}



### var _c_Knockback
- var _c_Knockback : int = 0

{{ Missing Description }}



### var dir_x
- var dir_x : String = "1.0"

{{ Missing Description }}



### var dir_y
- var dir_y : String = "-1.0"

{{ Missing Description }}



### var knockback
- var knockback : String = "10.0"

{{ Missing Description }}



### var launch_reversible
- var launch_reversible : bool = false

{{ Missing Description }}



### var vacuum
- var vacuum : bool = false

{{ Missing Description }}



### var send_away_from_center
- var send_away_from_center : bool = false

{{ Missing Description }}



### var block_pushback_modifier
- var block_pushback_modifier : String = "1.0"

{{ Missing Description }}



### var block_pushback_reversible
- var block_pushback_reversible : bool = false

{{ Missing Description }}



### var block_reverse_pushback_modifier
- var block_reverse_pushback_modifier : String = "1.0"

{{ Missing Description }}



### var pushback_x
- var pushback_x : String = "1.0"

{{ Missing Description }}



### var _c_Knockback_Type
- var _c_Knockback_Type : int = 0

{{ Missing Description }}



### var grounded_hit_state
- var grounded_hit_state : String = "HurtGrounded"

{{ Missing Description }}



### var aerial_hit_state
- var aerial_hit_state : String = "HurtAerial"

{{ Missing Description }}



### var minimum_grounded_frames
- var minimum_grounded_frames : int = -1

{{ Missing Description }}



### var knockdown
- var knockdown : bool = false

{{ Missing Description }}



### var knockdown_extends_hitstun
- var knockdown_extends_hitstun : bool = true

if true, aerial victim will stay in hitstun until hitting the ground



### var hard_knockdown
- var hard_knockdown : bool = false

{{ Missing Description }}



### var disable_collision
- var disable_collision : bool = true

{{ Missing Description }}



### var air_ground_bounce
- var air_ground_bounce : bool = false

{{ Missing Description }}



### var ground_bounce
- var ground_bounce : bool = true

{{ Missing Description }}



### var ground_bounce_knockback_modifier
- var ground_bounce_knockback_modifier : fixed = "1.0"

{{ Missing Description }}



### var wall_slam
- var wall_slam : bool = false

{{ Missing Description }}



### var _c_Frame_Data
- var _c_Frame_Data : int = 0

{{ Missing Description }}



### var start_tick
- var start_tick : int = 0

{{ Missing Description }}



### var active_ticks
- var active_ticks : int = 5

{{ Missing Description }}



### var always_on
- var always_on : bool = false

{{ Missing Description }}



### var _c_Loop_Data
- var _c_Loop_Data : int = 0

{{ Missing Description }}



### var looping
- var looping : bool = false

{{ Missing Description }}



### var loop_active_ticks
- var loop_active_ticks : int = 2

{{ Missing Description }}



### var loop_inactive_ticks
- var loop_inactive_ticks : int = 2

{{ Missing Description }}



### var _c_Misc
- var _c_Misc : int = 0

{{ Missing Description }}



### var misc_data
- var misc_data : String = ""

{{ Missing Description }}



### var tick
- var tick : int = 1

{{ Missing Description }}



### var host
- var host : BaseObj

{{ Missing Description }}



### var active
- var active : bool = false

{{ Missing Description }}



### var enabled
- var enabled : bool = false

{{ Missing Description }}



### var spawn_particle_effect
- var spawn_particle_effect : bool = true

{{ Missing Description }}



### var throw
- var throw : bool = false

{{ Missing Description }}



### var played_whiff_sound
- var played_whiff_sound : bool = false

{{ Missing Description }}



### var grouped_hitboxes
- var grouped_hitboxes : Array = []

{{ Missing Description }}



### var hit_objects
- var hit_objects : Array = []

{{ Missing Description }}



### var whiff_sound_player
- var whiff_sound_player : VariableSound2D

{{ Missing Description }}



### var hit_sound_player
- var hit_sound_player : VariableSound2D

{{ Missing Description }}



### var hit_bass_sound_player
- var hit_bass_sound_player : VariableSound2D

{{ Missing Description }}



### var native
- var native : NativeMethods = null

{{ Missing Description }}



### var property_list
- var property_list : PoolStringArray

{{ Missing Description }}




---
## Method Descriptions

### func copy_to
- func copy_to(hitbox:CollisionBox)

{{ Missing Description }}



### func is_projectile
- func is_projectile() -> bool

{{ Missing Description }}



### func setup_audio
- func setup_audio()

{{ Missing Description }}



### func _make_sfx_player
- func _make_sfx_player(stream:AudioStream, volume:float) -> VariableSound2D

{{ Missing Description }}



### func play_whiff_sound
- func play_whiff_sound()

{{ Missing Description }}



### func activate
- func activate()

{{ Missing Description }}



### func deactivate
- func deactivate()

{{ Missing Description }}



### func to_data
- func to_data() -> HitboxData

{{ Missing Description }}



### func is_counter_hit
- func is_counter_hit() -> bool

{{ Missing Description }}



### func spawn_whiff_particle
- func spawn_whiff_particle()

{{ Missing Description }}



### func spawn_particle
- func spawn_particle(particle, obj, dir)

{{ Missing Description }}



### func init
- func init()

{{ Missing Description }}



### func update_property_list
- func update_property_list()

{{ Missing Description }}



### func get_real_knockback
- func get_real_knockback() -> fixed

{{ Missing Description }}



### func get_real_hitstun
- func get_real_hitstun() -> int

{{ Missing Description }}



### func get_real_victim_hitlag
- func get_real_victim_hitlag() -> int

{{ Missing Description }}



### func otg_check
- func otg_check(obj) -> bool

{{ Missing Description }}



### func save_hit_object
- func save_hit_object(obj)

{{ Missing Description }}



### func already_hit_object
- func already_hit_object(obj) -> bool

{{ Missing Description }}



### func hit
- func hit(obj)

{{ Missing Description }}



### func get_facing_int
- func get_facing_int() -> int

{{ Missing Description }}



### func get_angle_float
- func get_angle_float(facing:bool=false) -> float

{{ Missing Description }}



### func get_dir_float
- func get_dir_float(facing:bool=false) -> Vector2

{{ Missing Description }}



### func can_draw_box
- func can_draw_box() -> bool

{{ Missing Description }}



### func add_hit_object
- func add_hit_object(obj_name)

{{ Missing Description }}



### func reset_hit_objects
- func reset_hit_objects()

{{ Missing Description }}



### func tick
- func tick()

{{ Missing Description }}



### func box_draw
- func box_draw()

{{ Missing Description }}



### func _draw_as_unparriable_projectile
- func _draw_as_unparriable_projectile() -> bool

{{ Missing Description }}




---
## Constant Descriptions

### const COMBO_PUSHBACK_COEFFICIENT
- const COMBO_PUSHBACK_COEFFICIENT : fixed = "0.4"

{{ Missing Description }}



### const COMBO_SAME_MOVE_KNOCKBACK_INCREASE_AMOUNT_GROUNDED
- const COMBO_SAME_MOVE_KNOCKBACK_INCREASE_AMOUNT_GROUNDED : fixed = "1.25"

{{ Missing Description }}



### const COMBO_SAME_MOVE_KNOCKBACK_INCREASE_AMOUNT_AERIAL
- const COMBO_SAME_MOVE_KNOCKBACK_INCREASE_AMOUNT_AERIAL : fixed = "1.05"

{{ Missing Description }}



### const COMBO_SAME_MOVE_HITSTUN_DECREASE_AMOUNT
- const COMBO_SAME_MOVE_HITSTUN_DECREASE_AMOUNT : int = 1

{{ Missing Description }}



### const PRORATION_HITSTUN_ADJUSTMENT_AMOUNT
- const PRORATION_HITSTUN_ADJUSTMENT_AMOUNT : int = 0

{{ Missing Description }}



### const DEFAULT_HIT_PARTICLE
- const DEFAULT_HIT_PARTICLE : PackedScene = preload("res://fx/HitEffect1.tscn")

{{ Missing Description }}



### const MAX_KNOCKBACK
- const MAX_KNOCKBACK : fixed = "30"

{{ Missing Description }}




---
## Signal Descriptions

### signal hit_something
- signal hit_something(obj, hitbox)

{{ Missing Description }}



### signal got_parried
- signal got_parried()

{{ Missing Description }}



### signal got_blocked
- signal got_blocked()

{{ Missing Description }}




