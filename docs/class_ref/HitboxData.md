# HitboxData
- class_name HitboxData
- extends Reference
- script "res://mechanics/HitboxData.gd"
- version 1.10.0





---
## Property Descriptions

### var id
- var id : int

{{ Missing Description }}



### var hit_height
- var hit_height : int

{{ Missing Description }}



### var hitstun_ticks
- var hitstun_ticks : int

{{ Missing Description }}



### var facing
- var facing : String

{{ Missing Description }}



### var facing_int
- var facing_int : int

{{ Missing Description }}



### var knockback
- var knockback : String

{{ Missing Description }}



### var dir_y
- var dir_y : String

{{ Missing Description }}



### var dir_x
- var dir_x : String

{{ Missing Description }}



### var pos_x
- var pos_x : int

{{ Missing Description }}



### var pos_y
- var pos_y : int

{{ Missing Description }}



### var counter_hit
- var counter_hit : bool = false

{{ Missing Description }}



### var knockdown
- var knockdown : bool

{{ Missing Description }}



### var hitlag_ticks
- var hitlag_ticks : int

{{ Missing Description }}



### var victim_hitlag
- var victim_hitlag : int

{{ Missing Description }}



### var disable_collision
- var disable_collision : bool

{{ Missing Description }}



### var aerial_hit_state
- var aerial_hit_state : String

{{ Missing Description }}



### var grounded_hit_state
- var grounded_hit_state : String

{{ Missing Description }}



### var ground_bounce
- var ground_bounce : bool

{{ Missing Description }}



### var air_ground_bounce
- var air_ground_bounce : bool

{{ Missing Description }}



### var hits_otg
- var hits_otg : bool

{{ Missing Description }}



### var damage
- var damage : int

{{ Missing Description }}



### var parriable
- var parriable : bool = true

{{ Missing Description }}



### var reversible
- var reversible : bool

{{ Missing Description }}



### var name
- var name : String

{{ Missing Description }}



### var throw
- var throw : bool

{{ Missing Description }}



### var combo_count
- var combo_count : int = 0

{{ Missing Description }}



### var knockdown_extends_hitstun
- var knockdown_extends_hitstun : bool = true

{{ Missing Description }}



### var rumble
- var rumble : bool

{{ Missing Description }}



### var host
- var host : String

The obj_name of the original Hitbox's `host`



### var screenshake_frames
- var screenshake_frames : int = 0

{{ Missing Description }}



### var screenshake_amount
- var screenshake_amount : int = 0

{{ Missing Description }}



### var minimum_damage
- var minimum_damage : int = 0

{{ Missing Description }}



### var sdi_modifier
- var sdi_modifier : fixed = "1.0"

{{ Missing Description }}



### var di_modifier
- var di_modifier : fixed = "1.0"

{{ Missing Description }}



### var meter_gain_modifier
- var meter_gain_modifier : fixed = "1.0"

{{ Missing Description }}



### var increment_combo
- var increment_combo : bool = false

{{ Missing Description }}



### var ignore_armor
- var ignore_armor : bool = false

{{ Missing Description }}



### var damage_proration
- var damage_proration : int = 0

{{ Missing Description }}



### var parry_meter_gain
- var parry_meter_gain : int = -1

{{ Missing Description }}



### var force_grounded
- var force_grounded : bool = false

{{ Missing Description }}



### var hitbox_type
- var hitbox_type : int = 0

{{ Missing Description }}



### var hard_knockdown
- var hard_knockdown : bool = false

{{ Missing Description }}



### var damage_in_combo
- var damage_in_combo : int = -1

{{ Missing Description }}



### var wall_slam
- var wall_slam : bool = false

{{ Missing Description }}



### var hits_vs_dizzy
- var hits_vs_dizzy : bool = true

{{ Missing Description }}



### var is_projectile
- var is_projectile : bool = false

{{ Missing Description }}



### var scale_combo
- var scale_combo : bool = true

{{ Missing Description }}



### var combo_scaling_amount
- var combo_scaling_amount : int = 1

{{ Missing Description }}



### var vacuum
- var vacuum : bool = false

{{ Missing Description }}



### var hits_vs_standing
- var hits_vs_standing : bool = true

{{ Missing Description }}



### var send_away_from_center
- var send_away_from_center : bool = false

{{ Missing Description }}



### var minimum_grounded_frames
- var minimum_grounded_frames : int = -1

{{ Missing Description }}



### var plus_frames
- var plus_frames : int = 0

{{ Missing Description }}



### var chip_damage_modifier
- var chip_damage_modifier : fixed = "1.0"

{{ Missing Description }}



### var block_pushback_modifier
- var block_pushback_modifier : fixed = "1.0"

{{ Missing Description }}



### var ground_bounce_knockback_modifier
- var ground_bounce_knockback_modifier : fixed = "1.0"

{{ Missing Description }}



### var hits_projectiles
- var hits_projectiles : bool = true

{{ Missing Description }}



### var cancellable
- var cancellable : bool = false

{{ Missing Description }}



### var followup_state
- var followup_state : String = ""

{{ Missing Description }}



### var guard_break
- var guard_break : bool = false

{{ Missing Description }}



### var block_punishable
- var block_punishable : bool = false

{{ Missing Description }}



### var guard_break_proration
- var guard_break_proration : int = 0

{{ Missing Description }}



### var ignore_projectile_armor
- var ignore_projectile_armor : bool = false

{{ Missing Description }}



### var looping
- var looping : bool = false

{{ Missing Description }}



### var block_cancel_allowed
- var block_cancel_allowed : bool = true

{{ Missing Description }}



### var allowed_to_hit_own_team
- var allowed_to_hit_own_team : bool = true

{{ Missing Description }}



### var block_pushback_reversible
- var block_pushback_reversible : bool = false

{{ Missing Description }}



### var block_reverse_pushback_modifier
- var block_reverse_pushback_modifier : fixed = "1.0"

{{ Missing Description }}



### var misc_data
- var misc_data : String = ""

{{ Missing Description }}




---
## Method Descriptions

### func get_damage
- func get_damage() -> int

{{ Missing Description }}



### func _init
- func _init(state)

{{ Missing Description }}



### func is_projectile
- func is_projectile() -> bool

{{ Missing Description }}




