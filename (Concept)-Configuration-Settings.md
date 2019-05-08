# Introduction
See [ADR6](ADR6%3A-Distribution-of-Configuration-Settings%3A-Settings-Clusters).
Settings are stored in one or more settings classes per module. Each settings class is just a class with public properties which implements an empty interface. The core module will use Reflections to find classes which implement this interface and will automatically fill them from a configuration file.
# Required Settings
The settings are distributed across several modules. Here is a list of settings that will be required:
## Game Logic
* Number of players (3 or 4. 4 players will be treated as cross-binokel).
* Inclusion or exclusion of sevens.
* Card values (10/10/10/0/0(/0) or 11/10/4/3/2(/0)).
* Rounding of card points in the tricks.
* Amount of extra points for other players when one player goes out (0 or 10 per player).
* Extra points for last or first trick.
* Extra points for 7 of trumps or not.
* Possibility to discard 7 of trumps despite melding it (yes/no).
* Necessity to play a higher trump when e.g. player 1 plays hearts, player 2 plays a trump since he's out of hearts, and player 3 has the choice between a higher and lower trump while also being out of hearts.
* Allowing bettels or not.