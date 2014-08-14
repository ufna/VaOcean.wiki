Here's how to quickly add an ocean into your scene!

### 1. Ocean state actor

_Step 1:_ Inside of the UE4 editor, in your modes section, under the place tab (shift+1), in the 'Search Classes' search box, search for 'Va Ocean State Actor Simple', click and drag it to your scene.

![](http://ufna.ru/github/vaocean/state_actor.jpg)

_Step 2:_ Configure normal map which will be used a source for buoyancy physics (if you need it). Default ocean params are okay for FPS game, you can tweak them any time later.

![](http://ufna.ru/github/vaocean/state_actor_config.jpg)

_Step 3:_ Now you should sync level time with internal ocean state time. Multiplayer config requires some trick (and will be described later), the common way is to apply world seconds to ocean state actor directly in **level blueprint**:

![](http://ufna.ru/github/vaocean/level_panner.jpg)

Step 4: ????????? Please give more instructions on how to add the ocean to the scene

### 2. Ocean surface blueprint

Plugin includes blueprints that configured to use ocean state actor as source for parameter values. Just put them on scene with **Z location to 0** for near lod and (for exmaple) Z=-100 for the far lod surface (which has **_Flat** postfix).

If you're working on something like ship simulator you can snap near surface lod to camera:

![](http://ufna.ru/github/vaocean/ocean_snap.jpg)

That's all.
