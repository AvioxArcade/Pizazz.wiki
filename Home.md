# ✨ Pizazz ✨

Welcome to Pizazz! I hope you find this library easy to learn and implement into your projects, and more importantly, takes some of the headaches of particle systems out of your workflow and keeps progress moving forward!

### Contents:

 - [Quick Start Guide](##Quick-Start) (below)
 - [Pizazz Functions](https://github.com/AvioxArcade/Pizazz/wiki/Functions)
 - [Pizazz Methods](https://github.com/AvioxArcade/Pizazz/wiki/Pizazz-Element-Methods)
 - [Pizazz Emitter Methods](https://github.com/AvioxArcade/Pizazz/wiki/Pizazz-Emitter-Methods)


[qs]: /url "hi"
## Quick Start

### Setup
There are two scripts included in **Pizazz** that you can use for doing some setup: 
 - `pizazz_config.gml` - stores configuration data you can tweak to your liking
 - `pizazz_particles.gml` - contains some optional example particles to get you started. (this script isn't required)

Particles are created the traditional way, then stored using `pizazz_add_particle()`.
Here's an example of creating and storing a typical particle (as can be seen in `pizazz_particles`):

```gml
//add fire particle
var p = part_type_create();
	part_type_shape(	p, pt_shape_smoke);
	part_type_size(		p, 0.1, 0.20, -0.01, 0);
	part_type_scale(	p, 1, 1);
	part_type_orientation(	p, 0, 360, 0, 0, 0);
	part_type_color3(	p, $000080, $0080ff, $00ffff);
	part_type_alpha3(	p, 1, 1, 0.10);
	part_type_blend(	p, 1);
	part_type_life(		p, 40, 50);
	part_type_speed(	p, 0.25, .4, -.01, 0);
	part_type_direction(	p, 90, 90, 0, 0);
	part_type_gravity(	p, 0.08, 90);

pizazz_add_particle(p,PzParticle.fire);
```

You can reference pizazz particles using the included `PZParticle` enum found in `pizazz_config`, or use strings if preferred. <br><br>


### Creating and Using Your First Pizazz Element

Once you have some particles set up, a simple Pizazz element can be initiated and used like so:
```gml
//initiate
pz_fire = pizazz_create(PzParticle.fire,3);

//stream
pz_fire.move(x,y);
pz_fire.stream();

//done with effect
pz_fire.finish();
```
 - First, the above initiation code will create a pizazz element, add an emitter to it that uses `PzParticle.fire`, and set a default stream/burst amount of `3`.
 - Later, when calling `pz_fire.move(x,y)` and `pz_fire.stream()`, it will be moved to the given location and begin streaming at the previously set default amount (`3`)
 - Finally, calling `pz_fire.finish()`, the system will stop streaming particles, and once all particles are gone, the particle system and pizazz element will be destroyed.

You can also chain Pizazz methods together to create single-use, one-line effects that will queue to destroy on their own.
```gml
pizazz_create(PzParticle.fire).move(x,y).burst(20).finish()
```

For additional functionality with Pizazz elements, see [Pizazz Element Methods](https://github.com/AvioxArcade/Pizazz/wiki/Pizazz-Element-Methods).

## Using Multiple Emitters

To create a particle system with multiple emitters, you will need to use `.add_emitter()` and [its methods](https://github.com/AvioxArcade/Pizazz/wiki/Pizazz-Emitter-Methods).

```gml
pz_fire = create_pizazz(PzParticle.fire,3);
pz_fire.add_emitter(PzParticle.fire_ember,-10);
pz_fire.move(x,y).stream();
```
When using multiple emitters, another option instead of using emit defaults is to set an "emit factor" 
for each emitter.
The following code will create a similar setup as above, except the emit factors will be set to 1 and .5, 
which will override any set emit defaults.
the third line of code will then move the emitters, burst 12 particles from the `PzParticle.fire` 
emitter and 6 particles from `PzParticle.spark` emitter (because of the `.5` emit factor), then queue
the system to be automatically destroyed after all particles are gone.
```gml
fire = create_pizazz(PzParticle.fire).emit_factor(1)
fire.add_emitter(PzParticle.spark).emit_factor(.5)
fire.move(x,y).burst(12).finish();
```

WARNING - if chaining methods together on the create_pizzaz() function, be careful with adding or getting 
any emitters, as they will return the emitter struct instead of the pizazz struct. For exmaple, the
following code will store the second emitter in the "fire" variable, instead of the pizazz system.
```gml	
//DO NOT do this. 
//It will return the emitter element to the "fire" variable instead of the pizazz element:
fire = create_pizazz(PzParticle.fire).add_emitter(PzParticle.spark)
```