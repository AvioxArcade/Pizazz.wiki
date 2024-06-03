### <a id="top"></a>

# Emitter Methods

These methods can be used to modify emitter elements returned from `.add_emitter()`, `.get_emitter_ind()`, and `.get_part_emitter()`.<br>
Ultimately, they work the same as the [Pizazz Methods](https://github.com/AvioxArcade/Pizazz/wiki/Pizazz-Methods) with the same name, but are intended to change just one emitter rather than the whole pizzaz element / all its emitters.


## Function List
- [.size(width, height, [ps_shape], [ps_distr])](https://github.com/AvioxArcade/Pizazz/wiki/Emitter-Methods#sizew-h-shape-distribution)
- [.move(x,y,[z])]()
- [.line()]()
---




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
>The above example adds a new emitter to the existing `pz_fire` pizazz element with the `PzParticle.ember` particle type, then sets the width, height, shape, and distribution of that new emitter to the given arguments.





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
>The above example adds a new emitter to the existing `pz_fire` pizazz element with the `PzParticle.ember` particle type, then moves it to the x, y location of the calling instance.



[Return to Top](#top)