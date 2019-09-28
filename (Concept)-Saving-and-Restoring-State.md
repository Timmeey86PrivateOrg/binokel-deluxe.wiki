# Introduction
See [ADR8](ADR8%3A-Saving-and-Restoring-State%3A-Deterministic-Game-with-Restorable-State).

# Concept
For now, a revert will only be supported by replaying the whole game from the start to the previous state. This allows for storing only the triggers which caused a state change.
The general idea is to connect an event handler to each event of the `SingleGameStateMachine` which is able to either ask for user input or grab that input from a delta state. In case of AI players, this approach does not have to differ between playing normally and replaying - it will simply ask the relevant AI implementation for their next move. Since we are using a Pseudo-Random Number Generator and remember its seed, the AI will always do the same actions when replaying, as long as we make sure that access to the RNG always happens in the same deterministic order - when recording and when replaying.

The following UI methods provide information that needs to be stored in order to be able to restore the game:

| User Interface Method | Phase |
| ------------- | --- |
| LetUserPlaceFirstBidOrPass | Bidding |
| LetUserDoCounterBidOrPass | Bidding |
| LetUserExchangeCardsWithDabb | Dabb |
| LetUserSelectCard | Trick Taking |

From the point of view of the core code, the easiest solution is probably having one or more interfaces which provide these data. When restoring a game through stored state, data is provided through the same methods - i.e. the core code does not even know data is currently being restored.
The core code can then record what is being provided (from either the user or a previous recording) into a new data object - in case this needs to be restored later on again.
If state is stored to a persistent location instantly, this means the game can always be restored even if the process is being killed.

The more difficult question is how to implement these interfaces:
* Option 1: Each implementing class gets an optional state object which allows restoring state rather than asking the user directly. The UI could then skip animations while the state machine advances through the recorded information, making the state the user last saw appear almost instantly.
* Option 2: Two separate implementing classes for the default case and the restoring case.

Advantages/Disadvantages:

| Option | Advantages | Disadvantages |
| --- | --- | --- | 
| 1 (One class per interface) | <ul><li>Less classes</li></ul> | <ul><li>Default UI code is mixed with state restoring code</li></ul> |
| 2 (Two classes per interface) | <ul><li>High Cohesion</li></ul> | <ul><li>Producing the same UI result in both cases is probably difficult</li></ul> |

As a first attempt, option 1 was chosen, since it appears less bug prone, with only a minor impact on cohesion.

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
