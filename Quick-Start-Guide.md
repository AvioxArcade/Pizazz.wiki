### <a id="top"></a>

[Return to Wiki Homepage](https://github.com/AvioxArcade/Pizazz/wiki)

### Quick Start Guide Contents:
 - [Before you Start](#Before-you-Start)
 - [Setup](#Setup)
 - [Creating Your First Pizazz Element](#Creating-and-Using-Your-First-Pizazz-Element)
 - [Using Multiple Emitters](#Using-Multiple-Emitters)

## Before you Start
This Library is designed with the assumption you already understand and know how to use [Gamemaker's Particle Systems](https://manual.gamemaker.io/monthly/en/#t=The_Asset_Editors%2FParticle_Systems.htm).<br>
The documentation is intended to be as beginner-friendly as possible, but if certain aspects of the Library don't make sense, it my help to read the related [GameMaker Documentation](https://manual.gamemaker.io/monthly/en/#t=GameMaker_Language%2FGML_Reference%2FDrawing%2FParticles%2FParticle_Systems%2FParticle_Systems.htm).

Pizazz is built for **GameMaker Monthly** (2024.4.x and above) and will not work with **GameMaker LTS**

## Setup

First, [download the Pizazz .yymps file](https://github.com/AvioxArcade/Pizazz/releases) and import it into your project using the `Tools` | `Import Local Package` option from the toolbar.

There are two scripts included in **Pizazz** that you can use for doing some setup: 
 - `pizazz_config.gml` - stores configuration data you can tweak to your liking
 - `pizazz_particles.gml` - contains some optional example particles to get you started. (this script isn't required)

For the quickest setup (but less flexibility), Pizzazz can utilize particle system assets created with the built in [Particle System Editor](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Particle_Systems.htm).

For example, if you build a visual particle system asset called `ps_fire`, you can create a pizazz element from that asset:
> Example
>```gml
>///traditional method
>fire_effect = part_system_create(ps_fire)
>
>///with pizazz
>pz_fire = create_pizazz(ps_fire).stream()
>```
>The above code shows the traditional method for creating a particle system from a Particle System Asset, and how it would be done with Pizazz. Both of these calls would have the same result. When passing a Particle System Asset into `create_pizazz()`, all emitters and particle types are inherited from the asset.

To use the full power of Pizazz, you can optionally create individual particle types using the built-in `part_type_` functions, then store them in pizazz using `pizazz_add_particle()`:


> Example - creating and storing a particle type (as can be seen in `pizazz_particles`)
>```gml
>//add fire particle
>var p = part_type_create();
>	part_type_shape(	 p, pt_shape_smoke);
>	part_type_size(	 p, 0.1, 0.20, -0.01, 0);
>	part_type_scale(	 p, 1, 1);
>	part_type_orientation( p, 0, 360, 0, 0, 0);
>	part_type_color3(	 p, $000080, $0080ff, $00ffff);
>	part_type_alpha3(	 p, 1, 1, 0.10);
>	part_type_blend(	 p, 1);
>	part_type_life(	 p, 40, 50);
>	part_type_speed(	 p, 0.25, .4, -.01, 0);
>	part_type_direction(	 p, 90, 90, 0, 0);
>	part_type_gravity(	 p, 0.08, 90);
>
>pizazz_add_particle(p,PzParticle.fire);
>```
You can reference Pizazz particles using the included `PzParticle` **`enum`** found in `pizazz_config`, or use **`strings`** if preferred.


> ℹ️ NOTE - You can design particle types using the Particle System Editor and use the **`Copy GML to Clipboard`** button in the editor to generate particle type code. Just strip out the `part_type_` section of code and add it to Pizazz as shown above.

You are now ready to create a Pizazz element from the above particle type.

[Return to Top](https://github.com/AvioxArcade/Pizazz/wiki/Quick-Start-Guide/)<br><br>

## Creating and Using Your First Pizazz Element

Once you have some particles (or Particle System Assets) set up, a simple Pizazz element can be initiated and used:
> Example - My first Pizazz
>```gml
>//initiate
>pz_fire = create_pizazz(PzParticle.fire,3);
>
>//stream
>pz_fire.move(x,y);
>pz_fire.stream();
>
>//done with effect
>pz_fire.finish();
>pz_fire = undefined;
>```
> - First, the above create code will create a pizazz element, add an emitter to it that uses `PzParticle.fire` particle type defined in `pizazz_particles`, and set a default stream/burst amount of `3`. The emitter data (e.g. size, shape, position) will be set up with the default values found in `pizazz_config`.
> - Later, when calling `pz_fire.move(x,y)` and `pz_fire.stream()`, the particle system will be moved to the given location and begin streaming at the previously set default amount (`3`).
> - Finally, calling `pz_fire.finish()`, the system will stop streaming particles, and once all particles are gone, the particle system and pizazz element will be destroyed. The `pz_fire` variable is then cleared to prevent mis-referencing (not required).

You can also chain Pizazz methods together to create single-use, one-line effects that will queue to destroy on their own:
```gml
pizazz_create(PzParticle.fire).move(x,y).burst(20).finish();
```

For additional functionality with Pizazz elements, see [Pizazz Element Methods](https://github.com/AvioxArcade/Pizazz/wiki/Pizazz-Methods).<br><br>

[Return to Top](https://github.com/AvioxArcade/Pizazz/wiki/Quick-Start-Guide/)<br><br>

## Using Multiple Emitters

To create a particle system with multiple emitters, you will need to use `.add_emitter()` and [its methods](https://github.com/AvioxArcade/Pizazz/wiki/Emitter-Methods):

> Example - two emitters
>```gml
>pz_fire = create_pizazz(PzParticle.fire,3);
>pz_fire.add_emitter(PzParticle.fire_ember,-10);
>pz_fire.move(x,y).stream();
>```
>The above code creates a Pizazz element with two emitters: one that uses `PzParticle.fire`, and one that uses `PzParticle.fire_ember`.
They each have unique emit defaults, so when calling `.stream()`, they will emit their respective amounts of particles each frame.

When calling the `.add_emitter()` method, it returns the new emitter element (rather than the Pizazz element), so it's possible to set different stats for new emitters in one line:
```gml
pz_fire.add_emitter(PzParticle.fire_ember,-10).move(x,y,10);
```
The above code will move only the new emitter to `(x,y,10)`, rather than the whole system / pizazz element. 

> ℹ️ NOTE - calling `.move()` from a **pizazz element** can (and will, by default) move **all** emitters, while calling `.move()` from an **emitter element** will only move that one emitter. Be careful with order of operations when creating/manipulating complex systems, or you may get unexpected results.

### Emit Factors

Another option for multiple emitters is to set an "emit factor" for each emitter.
**Emit factors** alter the amount of particles that each emitter will stream or burst by a **factor**, allowing you to still call `.stream()` or `.burst()` from the pizazz element with varied particle amounts and the relative correct amount of each particle.

>Example - Emit Factors
>```gml
> fire_intensity = 1;
>
>pz_fire = create_pizazz(PzParticle.fire).emit_factor(1);
>pz_fire.add_emitter(PzParticle.fire_ember).emit_factor(.5);
>pz_fire.move(x,y).burst(fire_intensity*12);
>```
>The above code will create a similar setup as before, except the emit factors will be set to 1 and .5, and emit defaults will be left at their default value of 1 (as configured in `pizazz_config`).<br>
>The system will then be moved and burst `12` particles from the `PzParticle.fire` emitter and `6` particles from `PzParticle.fire_ember` emitter (because of the `.5` emit factor).

> ℹ️ NOTE - the emit factor of any emitter is `1` by default, so calling `.emit_factor(1)` as above is redundant, and is only shown here for demonstrative purposes.

To enhance usage of emit factors, when the emit amount is between 0 and 1, it is converted to a negative number to create a chance of spawning, just like the traditional system uses for stream and burst calls. For example, an emit amount of `.5` is converted to `-2` (1:2 chance), `.1` is converted to `-10` (1:10 chance), and so on.

This is true weather or not you are using emit defaults or emit factors, so an emitter with a emit factor of `1` that bursts .5 particles (e.g. `pz_fire.burst(.5)`) would have a 50% chance of spawning 1 particle, and would be the same as calling `pz_fire.burst(-2)`.

For additional functionality with Emitter elements, see [Emitter Methods](https://github.com/AvioxArcade/Pizazz/wiki/Emitter-Methods).
<br><br>

[Return to Top](#top)
### Up Next: [Functions](https://github.com/AvioxArcade/Pizazz/wiki/Functions)