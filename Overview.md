While originally forked from PilzAdam's "Simple Mobs" mod several years ago, Mobs Lite has been effectively written from scratch. Most of the core architecture is derived from my Avatars mod, albeit a much leaner design (Avatars is over 2500 lines of code featuring a fully object-oriented framework, while Mobs Lite is a mere 1300 lines and consists of a single class prototype).

Mobs Lite has the discrete advantage that most of the gruntwork of movement and collision processing is handled in CPP. In contrast, other mob frameworks must hard-wire such motion mechanics entirely in Lua. This includes performing excessive cos, atan2, sin, length, and other trigonometry calculations in order to change heading, or continuous queries of `get_node()` and `get_objects_in_radius()` in order to perform collision checks with nodes and entities, or repeated calls to `get_velocity()` and `get_yaw()` followed by `set_velocity()` and `set_yaw()` in order to maintain a consistent speed.

None of these bottlenecks exist in Mobs Lite! That means that developers can focus on making cool and fun mobs for their games instead of pulling their hair out by implementing such low-level operations themselves.

Here are some of the other highlights of the Mobs Lite engine:

* Extremely lightweight design thanks to the new API (no more continuous collision checks and velocity resets).
* Realistic fluid mechanics such as density and viscosity so that creatures have varying buoyancy characteristics.
* Sophisticated sensory analysis with a custom view-cone and varying acuity based on changing awareness state.
* Sensitivity thresholds and certainty factors determine whether creatures "see" a player within their view cone.
* Animals will attempt to flee to safety when a player that previously attacked them returns to the field of view.
* Monsters no longer randomly attack but rather exhibit varying degrees of aggression via a Perlin noise function.
* Creatures avoid running into most obstacles by analyzing the surroundings and smoothly changing their course.
* Mobs can be randomly spawned in the vicinity of players, thus relieving the overhead of ABM-based spawners.
* Specialized Timekeeper class ensures efficient dispatching of mob-related callbacks during each globalstep cycle.
* And of course, much much more!

I also must give credit to Wuzzy, for encouraging me to release this mod. Even though it may be a proof of concept, I believe it could prove useful for server operators and players alike that want a straightforward, high-performance mob engine that can be easily configured, yet otherwise works directly out of the box!