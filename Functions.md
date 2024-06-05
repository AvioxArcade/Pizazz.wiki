### <a id="top"></a>

# Pizazz Functions

These functions can be used globally to set up and create Pizazz Elements.


## Function List
- [pizazz_create([PzParticle_or_Asset], [emit_default])](https://github.com/AvioxArcade/Pizazz/wiki/Functions#pizazz_createpzparticlep-emit_default)
- [pizazz_exists(pizazz_element)](https://github.com/AvioxArcade/Pizazz/wiki/Functions#pizazz_existspizazz_element)
- [pizazz_add_particle(particle_id, key)](https://github.com/AvioxArcade/Pizazz/wiki/Functions#pizazz_add_particleparticle_id-key)
---
## ```pizazz_create([PzParticle_or_Asset], [emit_default])```

| Argument           | Type | Description |
| --- | --- | --- |
| `[PzParticle_or_Asset]` | pizazz particle key OR Asset  | (optional) the `pizazz_particles` **key** or **Particle System Asset** of the desired particle(s) |
| `[emit_default]` | real     | (optional) the default amount of particles the emitter should burst or stream |

Creates a new pizazz element struct. 

Optionally, you can provide the pizazz particle key to be used for the first emitter (will not be created unless provided) and its burst and stream emit defaults (set to the `__pizazz_emit_default` macro in `pizazz_config` if not provided).

**NOTE** -- If a **Particle System Asset** is provided for the first argument, it will import the entire Particle System for immediate use (**including** all emitters & stream amounts, and the system x and y origin).

**Returns**: a pizazz element (struct, instance of `__pizazz_element`)

>#### Example 1 (Pizazz Particle Key)
>```gml
>pz_fire = create_pizazz(PzParticle.fire, 5);
>```
>The above example creates a new pizazz element, adds a new emitter with the `PzPzarticle.fire` particle, and gives it a emit default of 5, then stores the pizazz element in the `pz_fire` variable for future use.

>#### Example 2 (Particle System Asset)
>```gml
>pz_fire = create_pizazz(ps_fire).move(x,y).stream();
>```
>The above example creates a new pizazz element, imports all emitters and stream amounts from the `ps_fire` Particle System Asset, moves it to the calling instance's location, starts streaming at the default amounts in the Asset, then stores the pizazz element in the `pz_fire` variable for future reference.
---
## ```pizazz_exists(pizazz_element)```

| Argument           | Type | Description |
| --- | --- | --- |
| `pizazz_element` | pizazz element | the desired pizazz element to check |

Used to check if the given pizazz element exists.

**Returns**: Boolean

>#### Example
>```gml
>if pizazz_exists(pz_fire) {
>    pz_fire.destroy();
>    pz_fire = undefined;
>}
>```
>The above example checks to verify the given pizazz element exists, and if so, destroys it and resets the reference to it to prevent mis-referencing it later.

---
## ```pizazz_add_particle(particle_id, key)```

| Argument           | Type | Description |
| --- | --- | --- |
| `particle_id` | Particle Type ID | the Particle Type ID returned when calling `part_type_create()` |
| `key` | integer OR string | the key to reference this particle type elsewhere in pizazz |

Adds a particle type to the pizazz system that can be referenced by the provided key (integer or string).

The included (optional) `pizazz_particles` script is set up to use the enum `PzParticle` for pizazz particle keys, but strings may be used instead if preferred.

**Returns**: N/A

>#### Example
>```gml
>var p = part_type_create();
>part_type_shape(p, pt_shape_smoke);
>part_type_size(p, 0.1, 0.20, -0.01, 0);
>part_type_scale(p, 1, 1);
>part_type_orientation(p, 0, 360, 0, 0, 0);
>part_type_color3(p, $000080, $0080ff, $00ffff);
>part_type_alpha3(p, 1, 1, 0.10);
>part_type_blend(p, 1);
>part_type_life(p, 40, 50);
>part_type_speed(p, 0.25, .4, -.01, 0);
>part_type_direction(p, 90, 90, 0, 0);
>part_type_gravity(p, 0.08, 90);
>
>pizazz_add_particle(p, PzParticle.fire);
>```
>The above example creates a particle type with the given parameters, then stores a reference to it in the pizazz system with the given key `PzParticle.fire`







### Up Next: [Pizazz Methods](https://github.com/AvioxArcade/Pizazz/wiki/Pizazz-Methods)

[Return to Top](#top)