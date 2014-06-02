_**Step 1:**_ Turn on physics simulation to mesh and configure damping.

It's necessary, because without damping actors will be too jumpy.

![](http://ufna.ru/github/vaocean/physics_mesh_setup.jpg)

_**Step 2:**_ Add buoyancy component and configure tension dots for mesh.

![](http://ufna.ru/github/vaocean/physics_component_setup.jpg)

You should use at least 4 dots (as a cross) to make actor stable. Then you should tweak:

* Actor mass (check step 1 with auto-calculated value)
* Depth factor (if your actor is not floating enougth)

In result you'll get floating actor which depends on waves:

![](http://ufna.ru/github/vaocean/physics_example.jpg)