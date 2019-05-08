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

Inputs and outputs of the various phases in addition to the information already provided by the [state machine]((Concept)-State-Machines#single-game-state-machine) are as follows. This is from a business logic perspective. Only data provided for the next phases is listed; Temporary data provided to the UI during the phase is not included.

|      Phase    |  Input  |  Output  |  Methods to be called on `BinokelDeluxe.UI.IUserInterface`  |
| ------------- | --- | --- | --- |
| Dealing       | <ul><li>Position of dealer</li></ul> | <ul><li>Cards of each player</li><li>Cards in Dabb</li></ul> | <ul><li>PrepareTable</li><li>PlayDealingAnimation</li><li>UncoverCardsForUser</li></ul> |
| Bidding       | <ul><li>Position of dealer</li><li>Cards in Dabb</li></ul> | <ul><li>Amount of bids per player</li><li>Position of bid winner</li></ul> | <ul><li>LetUserPlaceFirstBidOrPass</li><li>DisplayAIBid</li><li>LetUserDoCounterBidOrPass</li><li>DisplayPlayerAsPassed</li></ul> |
| Dabb Exchange | | | <ul><li>UncoverDabb</li><li>LetUserExchangeCardsWithDabb</li></ul> |
| Going Out     | | | <ul><li>DisplayGoingOutScore</li></ul> |
| Melding       | | | <ul><li>DisplayMelds</li></ul> |
| Trick Taking  | | | <ul><li>PrepareTrickTaking</li><li>ActivatePlayer</li><li>LetUserSelectCard</li><li>HandleInvalidMove</li><li>RemoveValidityState</li><li>PlaceCardInMiddle</li><li>MoveCardsToTrickWinner</li></ul> |
| Score Display | | | <ul><li>DisplayGameScore</li></ul> |

## Decision
### Relevant [Quality Scenarios](Quality-Scenarios)
### Decision Criteria
#### Minimum Requirements
#### Additional Criteria
### Options
### Current Decision
## Status
## Consequences