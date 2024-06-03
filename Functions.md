## Function List
- [pizazz_create()](https://github.com/AvioxArcade/Pizazz/wiki/Functions#pizazz_createpzparticlep-emit_default)

### ```pizazz_create([PzParticle_or_Asset], [emit_default])```
---
| Argument           | Type | Description |
| --- | --- | --- |
| `[PzParticle_or_Asset]` | pizazz particle key OR Asset  | (optional) the `pizazz_particles` **key** or **Particle System Asset** of the desired particle(s) |
| `[emit_default]` | real     | (optional) the default amount of particles the emitter should burst or stream |

Creates a new pizazz element struct. 

Optionally, you can provide the particle to be used for the first emitter (will not be created unless provided) and its burst and stream emit defaults (set to the `__pizazz_emit_default` macro in `pizazz_config` if not provided).

**NOTE** -- If a **Particle System Asset** is provided for the first argument, it will import the entire Particle System for immediate use (including all emitters & stream amounts).

**Returns**: a pizazz element (struct, instance of `__pizazz_element`)

>#### Example
>```gml
>pz_fire = create_pizazz(PzParticle.fire, 5);
>```
>The above example creates a new pizazz element, adds a new emitter with the `PzPzarticle.fire` particle, and gives it a emit default of 5, then stores the pizazz element in the `pz_fire` variable for future use.