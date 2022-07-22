# Functions

>:information_source:
There is only one major function in Pizazz.
Everything else will be done through pizazz methods

## Function List

### ```create_pizazz([PzParticle.p], [emit_default])```
---
| Argument           | Type | Description |
| --- | --- | --- |
| `[PzParticle.p]` | integer  | (optional) the `PzParticle` enumeration that references the desired particle |
| `[emit_default]` | real     | (optional) the default amount of particles the emitter should burst or stream |

Creates a new pizazz element struct. 

Optionally, you can provide the particle to be used for the first emitter (will not be created unless provided) and its burst and stream emit defaults (set to the `__pizazz_emit_default` macro in `pizazz_config` if not provided).

**Returns**: a pizazz element (struct, instance of `__pizazz_element`)

>### Example
>```gml
>pz_fire = create_pizazz(PzParticle.fire, 5);
>```
>The above example creates a new pizazz element, adds a new emitter with the `PzPzarticle.fire` particle, and gives it a emit default of 5, then stores the pizazz element in the `pz_fire` variable for future use.