# DOOM BFG engine notes

## Class hierarchy

The base object which can appear in game is `idEntity` in the game project. `idEntity` derives only from `idClass` which is a base class for everything in game I guess.

The system does not appear to be very component based, since there are things such as `int health` in the `idEntity` which means everything in game has health (which probably is not necessary). `idEntity` has also `entityFrags_s` which is wild variety of different things from whether the entity takes damage to whether it is synchronized over network.

Each entity can `Save()` and `Restore()` itself - one way to implement saving.

`Think()` = `update()` in other engines.

`idClass` and `idEntity` have many events. This seems to be the main communication mechanism between different objects/systems.

## Physics

Position and rotation of an `idEntity` is taken care of by physics. Each entity has `idPhysics_Static defaultPhysicsObj`  field which contains a field `staticPState_t current` which contains matrices and vectors corresponding to position and rotation. It seems that these may not be the position and rotation we use however, since we also have the `GetOrigin()` see below. There is **no scale** in the physics - the engine does not support scaling(?).
`Physics.h` contains explanation of how entities are manipulated, e.g., visual position and orientation is updated from `idPhysics` by `GetOrigin()` (position) and `GetAxis()` (rotation). All direct origin/axis manipulation should go through the `idPhysics` class. Each entity has a field pointer to `idPhysics`. The back reference from `idPhysics` to `idEntity` is set by calling `SetSelf(idEntity* e)` on `idPhysics`.

Physics is implemented in the game, which seems weird since it seems more like a system which should be part of the engine.

## Rendering



## Achievements

In game `Achievements.h` and `Achievements.cpp`. To handle achievements `idAchievementManager` is used. All achievements are defined in `achievement_t` enum and their requirements are defined in `achievementInfo` variable of type `achievementInfo_t` in the `cpp`. All achievements have the same simple requirement - count (how many times did the player do something) and boolean (whether the count is persistent).

The manager has a method `EventCompletesAchievement(achievement_t)` which when called increases the count for given achievement and checks if the requirements are met already. This is in a way reversed to what we would want because this way, the player has a method `GetAchievementManager()` and scattered throughout the code there are checks and calls to the manager when something happens. E.g., when ai is killed, check whether it was given boss and if true, call the achievement manager with appropriate achievement type (`AI.cpp` method `idAI::Killed()` line 3385). This problem is discussed in [game programming patterns](http://www.gameprogrammingpatterns.com/observer.html). Fortunately all achievement checks are implemented in the game code, this was probably a requirement or some events from the engine would have to be exposed so the engine would not be polluted by achievement calls.

## Game as a dll

Having a game as a dll and an engine as an exe which loads this dll is an interesting approach, which allows us to easily change the game. The game is just a mod in a way. This was done in previous versions of the idTech engine up until the Doom BFG, where the game builds to a `lib` instead of a `dll`, although the code for dll is there. See `Game.h` structs `gameImport_t` and `gameExport_t` and a function `gameExport_t` which would be loaded by the engine (exe) and the engine would fill in the `gameImport_t` which would be saved by the game for later use. To explore this technique I created a small test project [here](https://bitbucket.org/smejkapa/test-exe-objects-to-dll).

However, the need to pass pointers to systems and objects from the engine to the game is not the only limitation of this approach. Another limitation is in usage of common classes by the engine and the game. Let's say, we want to use a class for matrix both from the game and from the engine. Well it's simple to just create a library where classes for matrix, string etc. will be, the engine has it, it is the `idLib` project. However, in modern engines, the engine also contains classes for base of game objects, transforms, physics systems manipulating these objects etc. This would be very difficult to achieve with this approach, since we would need to have pretty much everything in a shared library which would be loaded by the engine and by the game as well. Which defeats the purpose and in case of dll is annoying to program in C++ and in case of static library would double the executable sizes (it would have to be included in both engine and game).

In idTech4 this is solved by having relatively small engine which provides necessary abstractions and rendering capabilities. The game is relatively large and implements whole class hierarchy beginning with `Entity` (which is nowadays usually in the engine) as well as the whole physical simulation in the `Physics` section.

In Doom 3, if there is need to use some class from the engine, the whole class is implemented in a header. In BFG this is not the case anymore and classes such as `idFileLocal` are used from the game but are implemented in the engine. This is possible since the whole thing compiles into a single `exe`.
