## Context
Game State should be decoupled from the rest of the game as much as possible for two major reasons:
* Mixing state and behavior increases complexity a lot (and thus makes the code harder to maintain, test, extend etc).
* Separating state and behavior allows saving the state persistently more easily.
## Decision
### Relevant [Quality Scenarios](Quality-Scenarios)
- 8: Continuing after closing the game
- 100: Effort required for adding multiplayer
- 102: Testability
- 103: Changing high level does not affect low level
- 109: Effort required for replacing the UI layer
### Decision Criteria
#### Minimum Requirements
- Possibility to save and continue at any given time.
#### Additional Criteria
### Options
### Current Decision
The game state should be managed in a single place which should only care about game state. Serialization, saving and loading that state should be separated. The UI layer should not read the state but rather react on state changes (and the initial load).
A state machine will be developed using the [Stateless library](https://github.com/dotnet-state-machine/stateless).
How the state machine can be saved is still TBD (e.g. by serializing it or by saving the triggers which occurred, then replaying them on a new state machine).
In preparation for multiplayer, the state machine shall not know the difference between human and AI players.
The state machine shall be controlled solely through events and shall control other things solely through events. This means no code should try to find out the current state, if possible. This keeps complexity at a lower amount in the whole application and reduces the chance of unhandled code paths greatly.
## Status
Almost Decided.
## Consequences
The state machine will reuse the same signal for transitions between different states. The UI must make sure the user cannot send the same signal twice by accident. For example, a button which sends an event should first make sure it can not be triggered again and then send the event (e.g. by disabling it before sending the event, and then enabling it again once the state machine switched to another relevant state).