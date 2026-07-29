# BaseProjectile
- class_name BaseProjectile
- extends BaseObj
- script "res://projectile/BaseProjectile.gd"
- scene "res://projectile/BaseProjectile.tscn"
- version 1.10.0

Class for any game object that is not a [``Fighter``](class_ref/Fighter).

_**Note:** Despite its name, objects extending BaseProjectile do not have to be standard projectiles.  BaseProjectile is flexible enough and meant to be used for ANY non-Fighter game object._



---
## Property Descriptions

### var immunity_susceptible
- export var immunity_susceptible : bool = true

If true, entities with projectile immunity cannot be affected by this entity's hitboxes.



### var roll_immunity_susceptible
- export var roll_immunity_susceptible : bool = true

{{ Missing Description }}



### var deletes_other_projectiles
- export var deletes_other_projectiles : bool = true

{{ Missing Description }}



### var fizzle_on_ceiling
- export var fizzle_on_ceiling : bool = false

{{ Missing Description }}



### var movable
- export var movable : bool = true

{{ Missing Description }}



### var can_be_hit_by_melee
- export var can_be_hit_by_melee : bool = false

{{ Missing Description }}



### var hit_by_self_projectiles
- export var hit_by_self_projectiles : bool = false

{{ Missing Description }}



### var hit_cancel_on_hit
- export var hit_cancel_on_hit : bool = false

{{ Missing Description }}



### var free_cancel_on_hit
- export var free_cancel_on_hit : bool = false

{{ Missing Description }}



### var apply_hitlag_when_hit_by_melee
- export var apply_hitlag_when_hit_by_melee : bool = true

{{ Missing Description }}



### var projectile_immune
- export var projectile_immune : bool = false

{{ Missing Description }}



### var hitlag_modifier
- export var hitlag_modifier : fixed = "1.0"

{{ Missing Description }}



### var hookable
- export var hookable : bool = true

{{ Missing Description }}



### var got_parried
- var got_parried : bool = false

{{ Missing Description }}



### var stopped
- var stopped : bool = false

{{ Missing Description }}



### var disabled_linger
- var disabled_linger : int = 0

{{ Missing Description }}




---
## Method Descriptions

### func _ready
- func _ready()

{{ Missing Description }}



### func get_opponent
- func get_opponent() -> CALLS:get_p2

{{ Missing Description }}



### func get_fighter
- func get_fighter() -> CALLS:get_p1

{{ Missing Description }}



### func disable
- func disable()

{{ Missing Description }}



### func on_got_parried
- func on_got_parried()

{{ Missing Description }}



### func is_playing_sounds
- func is_playing_sounds() -> bool

{{ Missing Description }}



### func _process
- func _process(delta)

{{ Missing Description }}



### func on_hit_ceiling
- func on_hit_ceiling()

{{ Missing Description }}



### func can_hit_cancel
- func can_hit_cancel(_fighter) -> UNKNOWN_TYPE

{{ Missing Description }}



### func hit_by
- func hit_by(hitbox)

{{ Missing Description }}




---
## Signal Descriptions

### signal got_parried
- signal got_parried()

{{ Missing Description }}




