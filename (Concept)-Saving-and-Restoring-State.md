# Introduction
See [ADR8](ADR8%3A-Saving-and-Restoring-State%3A-Deterministic-Game-with-Restorable-State).

# Concept
For now, a revert will only be supported by replaying the whole game from the start to the previous state. This allows for storing only the triggers which caused a state change.
The general idea is to connect an event handler to each event of the `SingleGameStateMachine` which is able to either ask for user input or grab that input from a delta state. In case of AI players, this approach does not have to differ between playing normally and replaying - it will simply ask the relevant AI implementation for their next move. Since we are using a Pseudo-Random Number Generator and remember its seed, the AI will always do the same actions when replaying, as long as we make sure that access to the RNG always happens in the same deterministic order.
## Fixed State
The following things do not change during the course of a single game:
* The version of the state storage system being used. This is so older saves can be upgraded to new versions if ever necessary.
* The `GameLogic.RuleSettings` object which was used to create the game.
* The random seed which was used for the Random Number Generator (RNG).
* The types of the AI plugins which were used for each computer player position.
## Delta States 
Basically every action the human user can do during a single game:
* The trigger which was (indirectly) used by a human player to advance the state machine to the current state (optional).
* The card which was selected by a human player in this state (optional).
* The cards which were exchanged with the dabb (optional).
* The trump suit which was selected during the dabb exchange phase (optional).

## Things that can be derived from the fixed or delta states
The following things are not stored as part of the state since they can be derived from the fixed and delta states:
* The position of the first dealer (calculated based on the RNG).
* The numbers which were actually taken from the RNG.
* The initial cards of each player.
* The cards which were placed by computer players.
* The position of the player who initiated a state change.
