## Context
Especially on mobile devices it is rather common to completely "kill" an app, either by rebooting the phone, swiping it away in the recent apps list or in case the memory manager decides the app needs to be gone. Also, things like changing the orientation of the phone may temporarily kill and restart your app (See [this site](https://medium.com/androiddevelopers/the-android-lifecycle-cheat-sheet-part-i-single-activities-e49fd3d202ab) for more info).

### Additional information:
* `MonoGame's` [Isolated Storage](http://what-when-how.com/xna-game-studio-4-0-programmingdeveloping-for-windows-phone-7-and-xbox-360/isolated-storage-xna-game-studio-4-0-programming/) can be used for cross-platform information storage. This means the actual save/load functionality should be done within `BinokelDeluxe.MonoGameShared` rather than one of the libraries which do not know `MonoGame`.
* A card game can easily be programmed in a deterministic way, allowing for [efficient state storage and replay capabilities](http://www.gamasutra.com/view/feature/2029/developing_your_own_replay_system.php). This fact could be used to create the game in a way which allows saving and restoring any state at any given time.


## Decision
### Relevant [Quality Scenarios](Quality-Scenarios)
* 6: Learning mode.
* 8: Closing and reopening the game.
* 100: Potential multiplayer support
* 103: Dependency Inversion
* 109: Effort for exchanging the UI layer
* 110/111: Low coupling and high cohesion

### Options
* Deterministic Game, where an initial state is stored, and any changes to that are stored as delta.
* Central state object which stores the state of the whole application.

### Current Decision
The following considerations were made for the decision:
* While a replay system is uncommon for a card game, it could come in handy for the learning mode. A previous state could either be restored by reverting the delta states between the current and the desired state, or by replaying all the deltas before that state to the initial state. For a revert system, the full state of the internal state machine needs to be stored, since it does not support reverting. Luckily, the current implementation supports choosing any state as initial state.
* The UI will have to be treated specially, since the user most likely does not want to re-watch all actions being made when restoring a game. This means the UI must support a mode where it keeps track of changes, but does not render anything (thus reaching the desired state almost instantly). Additionally, the UI must be able to receive inputs from multiple sources (user interaction or a restored delta state). On the upside, this mechanism can be used for simulating a game of four computer players, by not invoking the UI at all.
* Any deltas need to be stored in a serializable way. This means the state will have to store data rather than implementation interfaces like `System.Action`. There will have to be one or more places which know how to convert these data into executable code. On the upside, this can be used as a decoupling layer for the UI, where the UI will only forward and react to delta information.

## Status
Decided
## Consequences
* For an easily restorable game, deterministic and non-deterministic parts need to be separated:

| Deterministic | Non-Deterministic |
| --- | --- |
| Deterministic Random Number Generator(s) | Non-Deterministic Random Number Generator (might not be required) |
| Any [State Machines]((Concept)-State-Machines). They can be initialized with a different initial state, or the triggers which were applied could be recorded and applied again to the initial state. | Camera |
| Any human action which was performed. | Rendering |
| Any AI action which was performed, and the RNG seed to reproduce their random actions (if any). | Sound (if any). |
| Any card which was placed, and the RNG seed to reproduce that. | |

* Only deterministic data will be stored persistently. This will probably be a store which contains only one single game.
* Since the game does not have any strict requirements for memory size or similar, storing the deterministic information in a simple struct is efficient enough. Data should however be stored through a conversion interface (which does a 1:1 mapping by default), so this can be optimized separately as necessary.
* In order to maintain low coupling and high cohesion ([Quality Scenarios 110 and 111](Quality-Scenarios#quality-scenarios-for-developers)), data should be stored (in cache) in a struct or class which is only known to the `BinokelDeluxe.Core` module. The other modules should provide and receive only their relevant data, possibly through some kind of interface.