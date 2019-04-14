These quality scenarios provide a more understandable way of the [Quality Goals](Introduction-and-Goals#quality-goals). They can be used more easily for decisions or discussions.
The list will be extended during the development of the app.

# Quality Scenarios

## Quality Scenarios for players

| ID | Scenario |
| --- | --- |
| 1 | A new player wants to learn the game within less than an hour in order to be able to play with his friends in real life. |
| 2 | A player already knows the rules for three players, but wants to learn how to play with four players. They start the tutorial for four players and learn the basic mechanics in a single game. |
| 3 | A player tries taking cards out of the tapp even though they did not win the bidding phase. The player is notified about the illegal action and the cards remain in the tapp. |
| 4 | A player needs to follow suit but tries playing a trump card instead. The player is notified about the illegal action and has their allowed cards highlighted. |
| 5 | A player tries playing a lower card than the highest card in the middle (of the same suit) despite having a card of the same suit which would win the trick (for now). The player is notified about the illegal move and has their allowed cards highlighted. | 
| 6 | A player wants to try different strategies in a special learning mode by undoing the last move and choosing another option. The last trick is being reverted to the state where it was the player's turn. |
| 7 | A player wants to evaluate a strategy by playing many games quickly after one another. They are able to start a new round after finishing the old round with at most one click. |
| 8 | A player closes the game and reopens it at a later time. They are able to continue their game with at most three clicks. |

## Quality Scenarios for developers

Since this game has a strong focus on Software Architecture, there are also many relevant scenarios specifically for developers.

| ID | Scenario |
| --- | --- |
| 100 | A developer uses the architecture documentation to estimate the effort required for adding multiplayer support. (This scenario will die once multiplayer is actually added). |
| 101 | A translator inspects the architecture documentation with trying to find out how to translate the game to a new language or dialect. (For example, there could be a need for different versions of Swabian since Swabian people can't even agree on their dialect). Once in the GitHub Wiki, they find the answers they were looking for with at most three clicks. |
| 102 | A developer wants to write tests for a yet untested class. They create a new test class and are able to construct the object to be tested without having to instantiate any other object it depends on (but a fake or mock for the same interface). |
| 103 | A developer changes a high level implementation detail. They are able to do so without having to adapt low level code*. |
| 104 | A developer adds an additional configuration option. They are able to do so by only modifying code related to that option. |
| 105 | A contributor needs to make an architectural decision for a new feature while the main developer is not available. They inspect the introduction, goals, context, constraints and quality scenarios and have all the information required to make a decision which supports the main developer in achieving the goals he defined for the app. |
| 106 | A developer implements a new computer player strategy and integrates it into the game. They are able to do so by adding a plugin, without modifying any existing code. |
| 107 | A developer wants to try out the effectiveness of a new strategy and simulates a number of games where a computer player with a new strategy plays against three other existing AIs. |
| 108 | A developer wants to support a new platform. They are able to do this by adding a new project for that platform, but without modifying existing code. |
| 109 | A developer needs to replace the whole UI layer, or reuse the code in an environment where another cross-platform UI framework shall be used. They are able to reuse large parts of the code without modification by either reusing it directly or replacing/writing adapters for the new UI/environment. |
| 110 | A developer analyzes the robustness of the code and finds that parts with different kinds of responsibilities are only loosely coupled with each other. |
| 111 | A developer analyzes the robustness of the code and finds that parts with the same kind of responsibilities reside in the same module (= high cohesion). |

_*) The terms "low level" and "high level" are used as in a scenario where the core is low level. Think of assembler being a low level language while C# is a high level language: The assembler language does not care about modifications in .NET_

## Quality Scenarios for other stakeholders

# Utility Tree 

This "tree" (soon to be an actual tree) defines the mapping between quality attributes and quality scenarios.

* Functional Correctness 3, 4, 5
* Learnability 1, 2, 6
* Testability 102, 107, 109
* Analysability 100, 101, 105
* Modifyability 103, 104, 106, 108, 109
* Usability 7