### <a id="top"></a>

# Emitter Methods

These methods can be used to modify emitter elements returned from `.add_emitter()`, `.get_emitter_ind()`, and `.get_part_emitter()`.<br>
By default, they work the same as the [Pizazz Methods](https://github.com/AvioxArcade/Pizazz/wiki/Pizazz-Methods) with the same name, but are intended to change just one emitter rather than the whole pizzaz element / all its emitters.


## Function List
- [.size(width, height, [ps_shape], [ps_distr])](https://github.com/AvioxArcade/Pizazz/wiki/Emitter-Methods#sizew-h-shape-distribution)
- [.move()]()
- [.line()]()
---
## ```.size(width, height, [ps_shape], [ps_distr])```

| Argument           | Type | Description |
| --- | --- | --- |
| `width` | real  | the desired width of the emitter |
| `height` | real  | the desired width of the emitter |
| `[ps_shape]` | ps_shape_ const | (optional) the desired shape of the emitter |
| `[ps_distr]` | ps_distr_ const | (optional) the desired distribution of the emitter |

Resizes the current emitter to the given width and height.
Will also set the emitter shape and distribution if provided. 

**NOTE** - if using the ps_shape_line shape, using method `.line()` is suggested, or your results my be inconsistent<br>
**WARNING** -  calling .size() from the pizzaz element can override changes set here on a per-emitter basis if `resize_emitters` is set to true(default)

**Returns**: emitter element (self)

>#### Example
>```gml
> pz_fire.add_emitter(PzParticle.ember).size(20,20,ps_shape_ellipse,ps_distr_linear)
>```
>The above example adds a new emitter to the existing `pz_fire` pizazz element with the `PzParticle.ember` particle type, then sets the width, height, shape, and distribution of that new emitter to the given arguments.




[Return to Top](#top)