## Context
How/Where shall configuration settings be stored and distributed in code?
## Decision
### Relevant [Quality Scenarios](Quality-Scenarios)
- 100: Effort required for adding multiplayer.
- 102: Effort required for writing tests.
- 103: Being able to change details without adapting high-level code.
- 104: Adding an additional configuration option.
- 106: Adding a new AI through a plugin.
### Decision Criteria
#### Minimum Requirements
- Possibility to save and restore separately for different users on the same device (mainly affects Desktop).
- Possibility to extend code with a very low chance to break existing code.
#### Additional Criteria
### Options
1. Storing them in a single class with global access.
2. Storing them in a single class, but distribute them through a single composition root.
3. Storing them in different classes, with each class being visible to at most the target module and the "distribution" module (which is not defined yet, but could be a game logic module, for example).

See [this link](https://www.codemag.com/article/0407081/Building-a-Better-Configuration-Settings-Class)
### Current Decision
## Status
## Consequences