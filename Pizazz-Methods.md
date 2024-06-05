### <a id="top"></a>

# Pizazz Methods

>### Note from Dev
>Most of this page still needs to be formatted, but should be usable as-is.

The following methods can be called from the pizazz element. <br>
Methods that return the pizazz element or an emitter element can be chained together, as shown in the examples in the [Quick Start Guide](https://github.com/AvioxArcade/Pizazz/wiki/Quick-Start-Guide).

 - [.add_emitter(particle_key, [emit_default])](#[add_emitterparticle_keypemit_default](#add_emitterparticle_key-emit_default))
 - [.size(width, height, [ps_shape], [ps_distr], [resize_emitters])](https://github.com/AvioxArcade/Pizazz/wiki/Pizazz-Methods#sizewidthheightps_shapeps_distrresize_emitters)
 - [.move(x, y, [z], [update_emitters], [update_depth])](#movex-y-z-update_emitters-update_depth)
 - [.line(x1, y1, x2, y2, [ps_distr], [update_emitters])](#linex1-y1-x2-y2-ps_distr-update_emitters)
 - [.offsets(xOff, yOff, [update_emitters])](#offsetsxoff-yoff-update_emitters)

 - ... [the rest of the methods](#To-Be-Updated) (not yet formatted)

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
<br>

### ```.move(x, y, [z], [update_emitters], [update_depth])```

| Argument           | Type | Description |
| --- | --- | --- |
| `x` | real  | the desired x (center) of the system |
| `y` | real  | the desired y (center) of the system |
| `[z]` | real | (optional) the desired z or height of the system |
| `[update_emitters]` | boolean | (optional) if this call should also update the location of all system emitters (default = `true`) |
| `[update_depth]` | boolean | (optional) if this call should also update the depth of the particle system (default = `true`) |

Sets the particle system's default position to the given values. <br>
The optional `z` value is subtracted from the `y` to e.g. mimic height in a top-down 2D game.

If `update_emitters` is `true` (default) this will also update all emitters in the system to the given position. If it is `false`, it will not update any emitters and only set default values for any subsequent emitters added to this pizazz element.

If `update_depth` is `true` (default) this will also update the depth of the particle system based on the depth formula found in `pizazz_config`.

**Returns**: pizazz element (self) (struct, instance of `__pizazz_element`)

>#### Example
>```gml
>pz_fire1 = create_pizazz(PzParticle.fire,5).move(torch1.x,torch1.y).stream();
>```
>The above example creates a new pizazz element with an emitter that uses the `PzParticle.fire` particle and an `emit default` of `5`, then moves that effect to the position of a previously defined `torch1` location. The system then starts streaming particles at its stream default value of `5`.

<br>

[Return to Top](#top)
<br>

---
<br>

### ```.line(x1, y1, x2, y2, [ps_distr], [update_emitters])```

| Argument           | Type | Description |
| --- | --- | --- |
x1 | Real | The x coordinate of the start of the line.
y1 | Real | The y coordinate of the start of the line.
x2 | Real | The x coordinate of the end of the line.
y2 | Real | The y coordinate of the end of the line.
`[ps_distr]` | ps_distr_ constant | (optional) the distribution pattern of the emitter.
`[update_emitters]` | boolean | (optional) if this call should also update the size, shape, and location of all emitters in this system to this line (default = `true`) 

Set the system default shape to `ps_shape_line` with a line travelling from `(x1,y1)`
to `(x2,y2)`. Replaces need for `.size()` and `.move()`, since `ps_shape_line` uses emitter 
regions differently.

If `update_emitters` is `true` (default), this will also update all emitters in this pizazz element to a line. If it is `false`, it will not update any emitters and only set default values for any subsequent emitters added to this pizazz element.

**NOTE** - to later move the line, instead of using `.move()`, consider calling 
`.line()` again or using `.offsets()` to shift the line.

**Returns**: pizazz element (self) (struct, instance of `__pizazz_element`)

>#### Example
>```gml
>pz_fire = create_pizazz(PzParticle.fire,10).line(x,y,x+50,y).stream();
>```
>The above example creates a new pizazz element with an emitter that uses the `PzParticle.fire` particle and an `emit default` of `10`, then updates the emitter to be a line with a start point of `(x,y)` and an end point of `(x+50,y)` The system then starts streaming particles at its stream default value of `10`.

<br>

[Return to Top](#top)
<br>

---
<br>

### ```.offsets([xOff], [yOff], [update_emitters])```

| Argument           | Type | Description |
| --- | --- | --- |
xOff | Real | The x offset to apply to the pizazz element.
yOff | Real | The y offset to apply to the pizazz element.
`[update_emitters]` | boolean | (optional) if this call should also update the offsets of all emitters in this system. (default = `true`).

Sets the x offset and y offset of the emitter to the given values. <br>
If an argument is not provided, that offset is left unchanged.

If `update_emitters` is `true` (default), this will also update all emitters in this pizazz element to use the given offsets. If it is `false`, it will not update any emitters and only set default values for any subsequent emitters added to this pizazz element.


**Returns**: pizazz element (self) (struct, instance of `__pizazz_element`)

>#### Example
>```gml
>pz_smoke = create_pizazz(PzParticle.smoke).offsets(0,-10);
>```
>The above example creates a new pizazz element with an emitter that uses the `PzParticle.smoke` particle, then updates the emitter to have a y offset of -10. Until this offset is changed/removed, any time this system or its emitters are moved, it will subtract `10` from the provided y location.

<br>

[Return to Top](#top)
<br>

---

## To Be Updated...
The following is the rest of the available Pizazz Methods, but not yet formatted like the rest of this wiki. 
Hopefully it will be done before the Jam deadline, but it's perfectly usable as-is.

		
	
	.set_depth(depth, [auto_update])
		
		|	Sets the particle system depth to a specific value. Useful when you don't want depth to be 
		|	automatically updated by move() or based on y position (default behavior)
		|	with auto_update, you can optionally turn on(true) or off(false) auto depth updating. If not
		|	provided, it won't be changed.
		|
		|	RETURNS - pizazz element (self)
	
	.burst([amount])
	
		|	calls the burst() method of every emitter in this pizazz element.
		|	if a fraction between 0 and 1 is passed, it will automatically convert to a negative number
		|   (e.g. .5 => -2, .1 => -10,. etc)
		|		
		|	RETURNS - pizazz element (self)
			
	.stream([amount])
	
		|	calls the stream() method of every emitter in this pizazz element.
		|	if a fraction between 0 and 1 is passed, it will automatically convert to a negative number
		|   (e.g. .5 => -2, .1 => -10,. etc)
		|		
		|	RETURNS - pizazz element (self)

	.pause_resume()
	
		|	calls the pause_resume() method of every emitter in this pizazz element.
		|		
		|	RETURNS - pizazz element (self)

	.finish()
	
		|	stops all emitters and destroys the particle system once all 
		|	particles are gone.
		|	
		|	RETURNS - pizazz element (self)
		
	.destroy()
	
		|	instantly destroys the particle system
			
	.get_emitter_ind(ind)
	
		|	returns the given emitter struct, if it exists, based on creation order (emitter 
		|	0 would be the first one added to the struct). else returns keyword undefined.
		|
		|	RETURNS - emitter element OR undefined
			
	.get_part_emitter(PzParticle.p)
	
		|	returns the first emitter found with the given PzParticle.p, if it exists. 
		|	Otherwise, ruturns keyword undefined.
		|
		|	RETURNS - emitter element OR undefined
		
	.set_origin([x],[y])
		
		|	Sets the particle system orgin relative to the room, like the built in function 
		|   "part_system_position()"
		|
		|   This value is addative to any .move() calls, and may cause unexpected results.
		|	To reset the origin, call without any arguments.
		|
		|	DEV NOTE - This function primarily exists to support importing Particle System Assets, 
		|   and generally isn't recommended to be used. instead, consider using .offsets()
		|		
		|	RETURNS - pizazz element (self)




### Up Next: [Emitter Methods](https://github.com/AvioxArcade/Pizazz/wiki/Emitter-Methods)

[Return to Top](#top)