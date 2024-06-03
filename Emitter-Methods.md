These methods can be used to modify emitter elements returned from `.add_emitter()`, `.get_emitter_ind()`, and `.get_part_emitter()`. By default, they work the same as the [Pizazz Methods](https://github.com/AvioxArcade/Pizazz/wiki/Pizazz-Methods) with the same name, but are intended to change just one emitter rather than the whole pizzaz element / all its emitters.


## Function List
- [.size()](https://github.com/AvioxArcade/Pizazz/wiki/Emitter-Methods#sizew-h-shape-distribution)
---
## ```.size(w, h, [shape], [distribution])```

| Argument           | Type | Description |
| --- | --- | --- |
| `w` | real  | the desired width of the emitter |
| `h` | real  | the desired width of the emitter |
| `[shape]` | ps_shape_ const | (optional) the desired shape of the emitter |
| `[distribution]` | ps_distr_ const | (optional) the desired distribution of the emitter |

Adds an emitter to the pizazz struct at the default values set in `pizazz_config`. 
Optionally, you can pass in a custom emit default which will set both the
burst default and stream default values for use with `.stream()` and `.burst()` without any arguments.
for separate burst and stream emit defaults, you can call `.emit_defaults()` from the emitter struct

**Returns**: a new emitter element (struct, instance of `__emitter_element`)
