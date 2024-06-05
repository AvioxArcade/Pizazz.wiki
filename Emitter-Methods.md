### <a id="top"></a>

# Emitter Methods

These methods can be used to modify emitter elements returned from the `.add_emitter()`, `.get_emitter_ind()`, and `.get_part_emitter()` Pizazz Methods.<br><br>
Ultimately, they work the same as the [Pizazz Methods](https://github.com/AvioxArcade/Pizazz/wiki/Pizazz-Methods) with the same name, but are intended to change just one emitter rather than the whole pizzaz element / all its emitters.


## Function List
- [.size(width, height, [ps_shape], [ps_distr])](#sizewidth-height-ps_shape-ps_distr)
- [.move(x, y, [z])](#movex-y-z)
- [.line(x1, y1, x2, y2, [ps_distr])](#linex1-y1-x2-y2-ps_distr)
- [.offsets(xOff, yOff)](#offsetsxOff-yOff)
- [.burst([amount])](#burstamount)
- [.stream([amount])](#streamamount)
- [.pause_resume()](#pause_resume)
- [.emit_defaults([burst_amount], [stream_amount])](#emit_defaultsburst_amount-stream_amount)
- [.emit_factor([amount])](#emit_factoramount)
- [.change_particle(particle_key)](#change_particleparticle_key)




<br>

---
<br>

## ```.size(width, height, [ps_shape], [ps_distr])```

| Argument           | Type | Description |
| --- | --- | --- |
| `width` | real  | the desired width of the emitter |
| `height` | real  | the desired width of the emitter |
| `[ps_shape]` | ps_shape_ const | (optional) the desired shape of the emitter |
| `[ps_distr]` | ps_distr_ const | (optional) the desired distribution of the emitter |

Resizes the current emitter to the given width and height.<br>
Will also set the emitter shape and distribution if provided. 

**NOTE** - if using the ps_shape_line shape, using method `.line()` is suggested, or your results my be inconsistent<br>
**WARNING** -  calling .size() from the pizzaz element can override changes set here on a per-emitter basis if `resize_emitters` is set to true(default)

**Returns**: emitter element (self)

>#### Example
>```gml
> pz_fire.add_emitter(PzParticle.ember).size(20,20,ps_shape_ellipse,ps_distr_linear)
>```
>The above example adds a new emitter to the existing `pz_fire` pizazz element (with the pizazz element's default emitter values for e.g. `size`, `location`, `shape`, and `distribution`). The new emitter is given the `PzParticle.ember` particle type, then sets the width, height, shape, and distribution of that new emitter to the given arguments, instead of using the pizazz element's default values.



[Return to Top](#top)
<br>

---
<br>

## ```.move(x, y, [z])```

| Argument           | Type | Description |
| --- | --- | --- |
| `x` | real  | the desired x (center) of the emitter |
| `y` | real  | the desired y (center) of the emitter |
| `[z]` | real | (optional) the desired z or height of the emitter |

Moves the emitter to the given x, y, [z]. <br>
The optional `z` value is subtracted from the `y` to e.g. mimic height in a top-down 2D game.

**NOTE** - calling `.move()` from the pizzaz element can override changes set on a per-emitter basis, including the system's depth value. to set a system depth with varied emitter locations, set the pizazz element location before changing individual emitters.

**Returns**: emitter element (self)

>#### Example
>```gml
> pz_fire.add_emitter(PzParticle.ember).move(x,y)
>```
>The above example adds a new emitter to the existing `pz_fire` pizazz element (with the pizazz element's default emitter values for e.g. `size`, `location`, `shape`, and `distribution`). The new emitter is given the `PzParticle.ember` particle type, then moves it to the x, y location of the calling instance, instead of using the pizazz element's default location.



[Return to Top](#top)
<br>

---
<br>

## ```.line(x1, y1, x2, y2, [ps_distr])```

| Argument           | Type | Description |
| --- | --- | --- |
x1 | Real | The x coordinate of the start of the line.
y1 | Real | The y coordinate of the start of the line.
x2 | Real | The x coordinate of the end of the line.
y2 | Real | The y coordinate of the end of the line.
| `[ps_distr]` | ps_distr_ constant | (optional) the distribution pattern of the emitter |

Set the current emitter shape to ps_shape_line with a line travelling from (x1,y1)
to (x2,y2). Replaces need for `.size()` and `.move()`, since `ps_shape_line` uses emitter 
regions differently.

**NOTE** - to later move the line, instead of using `.move()`, consider calling 
`.line()` again or using `.offsets()` to shift the line.

**WARNING** -  calling `.line()` from the pizzaz element can override changes set here on 
a per-emitter basis if `resize_emitters` is set to true(default)

**Returns**: emitter element (self)

>#### Example
>```gml
> pz_fire.add_emitter(PzParticle.fire).line(x,y,x+100,y+50)
>```
>The above example adds a new emitter to the existing `pz_fire` pizazz element (with the pizazz element's default emitter values for e.g. `size`, `location`, `shape`, and `distribution`). The new emitter is given the `PzParticle.fire` particle type, then sets the emitter to emit in a line with the given start and end coordinates, instead of using the pizazz element's default values.


[Return to Top](#top)
<br>

---
<br>

## ```.offsets(xOff, yOff)```

| Argument           | Type | Description |
| --- | --- | --- |
xOff | Real | The x offset to apply to the emitter.
yOff | Real | The y offset to apply to the emitter.

Sets the x offset and y offset of the emitter to the given values. <br>
If an argument is not provided, that offset is left unchanged.

Until/unless the offsets are changed, any time the pizazz element or this emitter is moved, the emitter will be automatically be offset by the given amounts.

To reset/remove an offset, set them to `0`.

**Returns**: emitter element (self)

>#### Example
>```gml
> pz_fire = create_pizazz(PzParticle.fire)
> pz_fire.add_emitter(PzParticle.embers).offsets(0,-10)
> pz_fire.move(x,y).stream(1);  //because of the offset, the `PzParticle.embers` emitter will move to (x, y-10)
>```
>The above example creates a pizazz element with a `PzParticle.fire` emitter (using the default values set in the `pizazz_config` script).<br>
>A new emitter is created (using the same default values) and is added to the pizazz element with the `PzParticle.embers` particle type, and sets that emitter's (x, y) offset to the given values.<br>
>It then moves the pizazz element (also moving both emitters) to the calling instance's location and begins streaming from both emitters at `1` particle per frame.<br>When the `pz_fire` pizazz element is moved, the `PzParticle.fire` emitter will move to `(x, y)` but the `PzParticle.embers` emitter will move to `(x, y-10)`




[Return to Top](#top)
<br>

---
<br>

## ```.burst([amount])```

| Argument  | Type | Description |
| --- | --- | --- |
[amount] | Real | (optional) The number of particles to burst from the emitter.

Bursts particles from the emitter.


If **no amount** is provided, the emitter will attempt to burst the amount of particles set by `.emit_defaults()` or during emitter creation.<br>
If an amount argument **is provided,** the `emit default` will be ignored and the emitter will burst the given amount, adjusted by the `emit factor` (if set)


If a real number between 0 and 1 is provided (or calculated from the `emit factor`), it will be converted to the appropriate negative number supported by particle systems, in which case the emitter will produce particles based on random chance. For example, if you have the amount set to .5, it will be converted to -2, which means there is a 1:2 chance that a particle will be produced.


**Returns**: emitter element (self)

>#### Example
>```gml
> pz_fire_embers = pz_fire.add_emitter(PzParticle.embers)
> pz_fire_embers.burst(10)
>```
>The above example adds a new emitter to an existing `pz_fire` pizazz element (with the pizazz element's default emitter values for e.g. `size`, `location`, `shape`, and `distribution`) and assigns a reference of that **emitter** element to `pz_fire_embers`. It then bursts `10` particles from that emitter only.





[Return to Top](#top)
<br>

---
<br>

## ```.stream([amount])```

| Argument  | Type | Description |
| --- | --- | --- |
[amount] | Real | (optional) The number of particles to stream from the emitter.

Streams the given number of particles from the emitter each frame until stopped, paused, or destroyed.


To stop streaming, call `.stream(0)`.<br>
To pause streaming, call `.pause_resume()`.<br>


If **no amount** is provided, the emitter will attempt to stream the amount of particles set by `.emit_defaults()` or during emitter creation.<br>
If an amount argument **is provided,** the `emit default` will be ignored and the emitter will stream the given amount, adjusted by the `emit factor` (if set)


If a real number between 0 and 1 is provided (or calculated from the `emit factor`), it will be converted to the appropriate negative number supported by particle systems, in which case the emitter will produce particles based on random chance. For example, if you have the amount set to .5, it will be converted to -2, which means there is a 1:2 chance that a particle will be produced each frame.


**Returns**: emitter element (self)

>#### Example
>```gml
> pz_fire.add_emitter(PzParticle.embers,10).stream();
>```
>The above example adds a new emitter to an existing `pz_fire` pizazz element (with the pizazz element's default emitter values for e.g. `size`, `location`, `shape`, and `distribution`). The new emitter is given `PzParticle.embers` particle type and has the `emit default` set to `10`, then starts streaming `10` particles per frame on that newly added emitter.





[Return to Top](#top)
<br>

---
<br>

## ```.pause_resume()```

If the emitter is streaming, it stops streaming when this is called. <br>
If the emitter was previously paused, it resumes streaming at the same amounts when this is called.

**NOTE** - pausing an emitter then calling stream() overrides any paused state.

**Returns**: emitter element (self)

>#### Example
>```gml
>///create event
> pz_rain_hail = pz_rain.add_emitter(PzParticle.hail,2).stream()
>```
>```gml
>///step event
>if keyboard_check_pressed(vk_space){
>    pz_rain_hail.pause_resume();
>}
>```
>The above example adds a new emitter to an existing `pz_rain` pizazz element (with the pizazz element's default emitter values for e.g. `size`, `location`, `shape`, and `distribution`). The new emitter is given the `PzParticle.hail` particle type and has the `emit default` set to `2`, then starts streaming `2` particles per frame. A reference to the new hail emitter is then stored in a `pz_rain_hail` variable.<br>
>In the step event, anytime the spacebar is pressed, it pauses or resumes the hail emitter.








[Return to Top](#top)
<br>

---
<br>

## ```.emit_defaults([burst_amount], [stream_amount])```
| Argument  | Type | Description |
| --- | --- | --- |
[burst_amount] | Real | (optional) The default amount of particles to burst when calling `.burst()`
[stream_amount] | Real | (optional) The default amount of particles to stream when calling `.stream()`

Sets a default amount of particles to be bursted/streamed from the emitter and removes any previously set emit factor. 

Using this method also allows for separate burst or stream emit defaults (rather than them being the same amount, as is done when providing an `emit_default` when creating an emitter) 

If a real number between 0 and 1 is provided for either argument, it will be converted to the appropriate negative number supported by particle systems, in which case the emitter will produce particles based on random chance. For example, if you have the `stream_amount` set to .5, it will be converted to -2, which means there is a 1:2 chance that a particle will be produced each frame.

If an argument is not provided, it will not be changed. 

NOTE - each emitter is designed to either use an `emit default` OR an `emit factor`,  not both. When calling this, any previously set `emit factor` will be overridden.

**Returns**: emitter element (self)

>#### Example
>```gml
>///create
> pz_rain = create_pizazz(PzParticle.rain,10);
> pz_rain_hail = pz_rain.add_emitter(PzParticle.hail).emit_defaults(5,2)
>
> ///elsewhere
> pz_rain.stream(); //this will stream 10 rain particles and 2 hail particles per frame
> pz_rain_hail.burst(); //this will burst 5 hail particles
> pz_rain_hail.stream(); //this will stream 2 hail particles per frame
>```
>The above example creates a new pizazz element with a `PzParticle.rain` emitter and sets the default burst and stream amounts to `10` (which is also applied to the `PzParticle.rain` emitter). The pizazz element is stored in `pz_rain`.<br>
>Then a new emitter is added to the pizazz element (with the pizazz element's default emitter values). The new emitter is given the `PzParticle.hail` particle type and has the `burst default` set to 5 and the `stream default` set to 2, instead of using the `10` set in the pizazz element previously.








[Return to Top](#top)
<br>

---
<br>

## ```.emit_factor([amount])```
| Argument  | Type | Description |
| --- | --- | --- |
[amount] | Real | (optional) The factor to multiply `.stream()`/`.burst()` calls by

Sets the emitter's `emit factor`, which scales its output amount by the given value.

`Emit Factors` are intended to be used when a pizazz element has multiple emitters, and you want one emitter to stream/burst fewer particles without separate `.stream()` or `.burst()` calls

If an argument is not provided, the emit factor will be reset/disabled. 

NOTE - each emitter is designed to either use an `emit default` OR an `emit factor`,  not both. When calling this, any previously set `emit defaults` will be overridden.

**Returns**: emitter element (self)

>#### Example
>```gml
>pz_fire = create_pizazz(PzParticle.fire)
>pz_fire.add_emitter(PzParticle.fire_ember).emit_factor(.5)
>pz_fire.stream(12);
>```
>The above example creates a pizazz element with two emitters: a `PzParticle.fire` emitter with the default `emit factor` of `1` and a `PzParticle.fire_ember` emitter with an `emit factor` of `0.5`.<br>
>Then, when streaming the pizazz element, `12` particles are streamed from the `PzParticle.fire` emitter and `6` particles (`12` * `0.5`) from the `PzParticle.fire_ember` emitter.










[Return to Top](#top)
<br>

---
<br>

## ```.change_particle(particle_key)```
| Argument  | Type | Description |
| --- | --- | --- |
particle_key | pizazz particle key (integer OR string) | the key to the new pizazz particle to be used.

Changes the particle type of the emitter. 

If the `particle_key` value cannot be found, no change will be made. (an error will be logged as a debug message)

**Returns**: emitter element (self)

>#### Example
>```gml
>pz_fire_emitter.change_particle(PzParticle.bluefire)
>```
>The above example changes the particle type of the `pz_fire_emitter` emitter element to `PzParticle.bluefire`




[Return to Top](#top)
<br>

---