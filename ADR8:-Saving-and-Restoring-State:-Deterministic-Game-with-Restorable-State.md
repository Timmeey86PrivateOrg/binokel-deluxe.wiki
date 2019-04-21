## Context
Especially on mobile devices it is rather common to completely "kill" an app, either by rebooting the phone, swiping it away in the recent apps list or in case the memory manager decides the app needs to be gone. Also, things like changing the orientation of the phone may temporarily kill and restart your app (See [this site](https://medium.com/androiddevelopers/the-android-lifecycle-cheat-sheet-part-i-single-activities-e49fd3d202ab) for more info).

### Additional information:
* `MonoGame's` [Isolated Storage](http://what-when-how.com/xna-game-studio-4-0-programmingdeveloping-for-windows-phone-7-and-xbox-360/isolated-storage-xna-game-studio-4-0-programming/) can be used for cross-platform information storage. This means the actual save/load functionality should be done within `BinokelDeluxe.MonoGameShared` rather than one of the libraries which do not know `MonoGame`.
* A card game can easily be programmed in a deterministic way, allowing for [efficient state storage and replay capabilities](http://www.gamasutra.com/view/feature/2029/developing_your_own_replay_system.php). This fact could be used to create the game in a way which allows saving and restoring any state at any given time.


## Decision
### Relevant [Quality Scenarios](Quality-Scenarios)
* 8: Closing and reopening the game.
* 100: Potential multiplayer support
* 103: Dependency Inversion
* 109: Effort for exchanging the UI layer
* 110/111: Low coupling and high cohesion

### Options
* Deterministic Game, where an initial state is stored, and any changes to that are stored as delta.
* Central state object which stores the state of the whole application.

### Current Decision
* For an easily restorable game, deterministic and non-deterministic parts need to be separated:

| Deterministic | Non-Deterministic |
| --- | --- |
| Deterministic Random Number Generator(s) | Non-Deterministic Random Number Generator (might not be required) |
| Any [State Machines](State-Machines). They can be initialized with a different initial state, or the triggers which were applied could be recorded and applied again to the initial state. | Camera |
| Any human action which was performed. | Rendering |
| Any AI action which was performed, and the RNG seed to reproduce their random actions (if any). | Sound (if any). |
| Any card which was placed, and the RNG seed to reproduce that. | |

* Only deterministic data will be stored persistently. This will probably be a store which contains only one single game.
* Since the game does not have any strict requirements for memory size or similar, storing the deterministic information in a simple struct is efficient enough. Data should however be stored through a conversion interface (which does a 1:1 mapping by default), so this can be optimized separately as necessary.
* In order to maintain low coupling and high cohesion ([Quality Scenarios 110 and 111](Quality-Scenarios#quality-scenarios-for-developers)), data should be stored (in cache) in a struct or class which is only known to the `BinokelDeluxe.Core` module. The other modules should provide and receive only their relevant data, possibly through some kind of interface.
## Status
Decided
## Consequences
For any aspect of the game, a decision needs to be made whether this behavior shall be deterministic and thus restorable, or not.