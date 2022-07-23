# ✨ Pizazz ✨

## Quick Start

There are two scripts included in **Pizazz** that you can use for doing some setup. <br>
First is your actual particles. These are created the traditional way, and stored in an array. <br>
To get you started, Pizazz comes "out of the box" with two particles, in `pizazz_particles`

<img src="https://github.com/AvioxArcade/Pizazz/blob/main/pizzaz_particles_screenshot.png" width=400px>

Add your particles in that script, using the examples as a guide.

The following example will create a new effect with two different emitters/particles. The first
emitter will use `PzParticle.fire` and be given a default stream/burst amount of `3`. 

The second emitter will use `PzParticle.spark` and be given a default stream/burst amount of `-10` (1/10 chance per frame).
Then the whole sytem will then be moved to the given location and begin streaming from each emitter
at the provided emit defaults.
```gml
fire = create_pizazz(PzParticle.fire,3);
fire.add_emitter(PzParticle.fire_spark,-10);
fire.move(x,y).stream();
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