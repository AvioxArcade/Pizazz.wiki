### <a id="top"></a>

# Pizazz Methods

>### Note from Dev
>This part of the documentation isn't yet complete. I'm hoping to finish it before the GameMaker Kitchen jam deadline. For now, just know all the emitter methods also exist as pizazz methods, but apply to all emitters in the element.

The following methods can be called from the pizazz element. <br>
Methods that return the pizazz element or an emitter element can be chained together, as shown in the examples in the [Quick Start Guide](https://github.com/AvioxArcade/Pizazz/wiki/Quick-Start-Guide).

 - [.add_emitter(particle_key, [emit_default])](#[add_emitterparticle_keypemit_default](#add_emitterparticle_key-emit_default))
 - [.size(width, height, [ps_shape], [ps_distr], [resize_emitters])](https://github.com/AvioxArcade/Pizazz/wiki/Pizazz-Methods#sizewidthheightps_shapeps_distrresize_emitters)

<br>

---

<br>

### ```.add_emitter(particle_key, [emit_default])```

| Argument           | Type | Description |
| --- | --- | --- |
| `particle_key` | pizazz particle key (integer OR string)  | the Pizazz Particle key that references the desired particle type |
| `[emit_default]` | real     | (optional) the default amount of particles the emitter should burst or stream |

Adds an emitter to the pizazz element at the default values set in `pizazz_config`. <br>

The `particle_key` passed in should be the same key your provided when calling [`pizazz_add_particle()`](https://github.com/AvioxArcade/Pizazz/wiki/Functions#pizazz_add_particleparticle_id-key) when setting up pizazz particles.

Optionally, you can pass in a custom `emit default` which will set both the
burst default and stream default values for use with `.stream()` and `.burst()` without any arguments.
for separate burst and stream emit defaults, you can call `.emit_defaults()` from the the emitter element

**Returns**: new emitter element (struct, instance of `__emitter_element`)

>#### Example
>```gml
>pz_fire = create_pizazz();
>pz_fire.add_emitter(PzParticle.fire);
>```
>The above example creates a new pizazz element and stores it in `pz_fire`, then uses the `.add_emitter()` method to add a new emitter with the `PzPzarticle.fire` particle to the pizazz element.

<br>

[Return to Top](#top)
<br>

---

<br>

### ```.size(width, height, [ps_shape], [ps_distr], [resize_emitters])```

| Argument           | Type | Description |
| --- | --- | --- |
| `width` | integer  | the default width in pixels to apply to emitters in this pizazz element |
| `height` | integer     | the default height in pixels  to apply to emitters in this pizazz element |
| `[ps_shape]` | constant | (optional) the default `ps_shape_` constant shape type to apply to emitters in this pizazz element. Defaults to `__pizazz_default_em_shape` macro set in `pizazz_config`. |
| `[ps_distr]` | constant | (optional) the default `ps_distr_` constant distribution type to apply to emitters in this pizazz element. Defaults to `__pizazz_default_em_distr` macro set in `pizazz_config`. |
| `[resize_emitters]` | bool | (optional) if all existing emitters should be immediately resized (`true`) or if only default values should be set for future emitters (`false`). Defaults to `true`.|

Set the default emitter size and shape for this pizazz element. If `resize_emitters` is `true` (default), also resizes all existing emitters to the
given width and height, and shape and distribution if provided.

**Returns**: pizazz element (self) (struct, instance of `__pizazz_element`)

>#### Example
>```gml
>pz_fire = create_pizazz(PzParticle.fire).size(20, 10, ps_shape_ellipse, ps_distr_gaussian);
>```
>The above example creates a new pizazz element with an emitter that uses the `PzParticle.fire` particle, sets the size all element emitters to a width of `20`, a height of `10`, a emitter shape of `ps_shape_ellipse`, and emitter distribution of `ps_distr_gaussian` and stores a reference to the pizazz element in `pz_fire`.

<br>

[Return to Top](#top)
<br>

---

## To Be Continued...
This part of the documentation isn't yet complete. I'm hoping to finish it before the GameMaker Kitchen jam deadline. For now, just know all the emitter methods also exist as pizazz methods, but apply to all emitters in the element.
