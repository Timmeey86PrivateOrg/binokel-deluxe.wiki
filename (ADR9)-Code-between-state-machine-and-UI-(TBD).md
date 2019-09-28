## Context
In the first attempt, there is a single interface for the state machines (designed as C# `events`), and a single interface for the user interface. No matter if these interfaces are being split or not, a single class which maps between those two components would simply be too complex. This is because the following things need to be handled at least:
* Keeping track of who's the dealer.
* Keeping track of whose turn it is.
* Keeping track of who placed which bid.
* Keeping track of who melded which cards.
* Keeping track of who won which trick.
* Checking the validity of a card to be played.
* Keeping track of special actions like Durch or Bettel.
* Keeping track of the game state.
* Controlling AI behavior (but not implementing it).

A solution is required which keeps complexity low and supports an exchange of the UI framework as good as possible. Since the layer is responsible for game critical decisions, it also requires a high degree of testability.
Within a proof of concept which was made for the UI, a single `GameController` was developed which covers the most important functionality. This can be analyzed to get a general idea, but the code is nowhere near testable and rather complex.
First ideas for splitting code would be through the list above, or by phases, i.e. define the inputs and outputs of each phase and use these data as interface between them, with a composition root connecting them.

Inputs and outputs of the various phases in addition to the information already provided by the [state machine]((Concept)-State-Machines#single-game-state-machine) are as follows. This is from a business logic perspective. Only data required for the next phase are listed; Temporary data provided to the UI during the phase are not included in the list.

|      Phase    |  Input  |  Output  |  Methods to be called on `UI.IUserInterface`  |
| ------------- | --- | --- | --- |
| Dealing       | <ul><li>Position of dealer</li></ul> | <ul><li>Cards of each player</li><li>Cards in Dabb</li></ul> | <ul><li>PrepareTable</li><li>PlayDealingAnimation</li><li>UncoverCardsForUser</li></ul> |
| Bidding       | <ul><li>Position of dealer</li><li>Cards of each player</li><li>Cards in Dabb</li><li>Initial bid amount</li><li>AI bidding implementation</li><li>Positions of AI players</li></ul> | <ul><li>Position of bid winner</li><li>Winning bid amount</li></ul> | <ul><li>LetUserPlaceFirstBidOrPass</li><li>DisplayAIBid</li><li>LetUserDoCounterBidOrPass</li><li>DisplayPlayerAsPassed</li></ul> |
| Dabb Exchange | <ul><li>Cards in Dabb</li><li>Position of bid winner</li><li>Highest bid from bidding phase.</li><li>AI Dabb exchange implementation</li></ul> | <ul><li>Player Choice (Play, Go Out (later Bettel, Durch))</li><li>Discarded cards</li><li>Trump suit</li></ul> | <ul><li>UncoverDabb</li><li>LetUserExchangeCardsWithDabb</li><li>RearrangeCardsForUser</li></ul> |
| Going Out     | <ul><li>Position of bid winner</li><li>Winning bid amount</li><li>Previous score per player</li></ul> | <ul><li>New Score per player</li></ul> | <ul><li>DisplayGoingOutScore</li></ul> |
| Melding       | <ul><li>Melds per player (cards and points)</li><li>Position of bid winner</li><li>Winning bid amount</li><li>Team composition</li></ul> | (none) | <ul><li>DisplayMelds</li></ul> |
| Trick Taking  | <ul><li>Position of dealer</li><li>Cards of each player</li><li>Card validator implementation</li><li>AI trick playing implementation</li><li>Team composition</li></ul> | <ul><li>Card score per player or team</li><li>Final (or first) trick winnner</li></ul> | <ul><li>PrepareTrickTaking</li><li>ActivatePlayer</li><li>LetUserSelectCard</li><li>HandleInvalidMove</li><li>RemoveValidityState</li><li>PlaceCardInMiddle</li><li>MoveCardsToTrickWinner</li></ul> |
| Score Display | <ul><li>Position of bid winner</li><li>Winning bid amount</li><li>Melds per player (points only)</li><li>Previous score per player</li></ul> | <ul><li>New Score per player</li></ul> | <ul><li>DisplayGameScore</li></ul> |

On a side note, this table shows that splitting the UI interface into several smaller classes should be easy and would be reasonable. Also, having several AI interfaces might prove beneficial.

In addition to any choice being made, the user interface requires another abstraction layer due to [the decision regarding saving and restoring state]((Concept)-Saving-and-Restoring-State) so actions can either be triggered through the UI or automatically through the state restoring mechanism.

## Decision
### Relevant [Quality Scenarios](Quality-Scenarios)
* 102: Testability
* 103/110/111: Dependency Inversion, Low coupling, High cohesion
* 104: Configuration Settings 
* 106: Decoupling of AI logic
* 109: Replacing the UI layer
### Decision Criteria
#### Minimum Requirements
#### Additional Criteria
### Options
* Idea 1:
  * Have one handler class for the logic in each phase plus one phase compositor which supplies data to and receives it from the different phase implementations.
  * Have one UI interface per game phase so that each phase handler will only see the relevant UI interface parts.
* Idea 2
### Current Decision
## Status
## Consequences