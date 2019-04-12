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
#### Additional Criteria
- Amount of dependencies produced.
- Adherence to the Interface Segregation Principle.
- Initial Effort.
- Effort for adding settings.
- Effort for changing settings (data types etc).
- Ability to add missing default settings in the configuration file/store.
### Options
All options fulfill the minimum requirements equally.
1. Storing them in a single class with global access.
2. Storing them in a single class, but distribute them indirectly through a one-or-more-layer composition root, and 
3. Storing them in a single location, but managing them in multiple clusters, where each submodule (e.g. "UI" or "Game Logic") will receive only the relevant settings cluster. One module will probably have to know all clusters.
4. Storing them in a dynamic settings class which does not know any settings itself. The key of each configuration option will only be known in the perimeter where it is used. This also means that no class will know all settings. 

For an example of an efficient C# implementation (applicable in parts to each of the options) see [this link](https://www.codemag.com/article/0407081/Building-a-Better-Configuration-Settings-Class). However, a similar solution with containment rather than inheritance would be preferred here.

#### Decision Matrix
| Feature | Option1: Global singleton | Option2: Settings injection | Option3: Multiple clusters | Option4: Dynamic settings |
|--| --- | --- | --- | --- |
| # of dependencies | + Only one dependency wherever settings are required. | ++ No class dependency; Settings (or lambdas) injected at construction time. | + Only one dependency wherever settings are required. | + Only one dependency wherever settings are required. |
| ISP adherence | | | | |
| Initial Effort | | | | |
| Changing settings | | | | |
| Defaults in File | | | | |

### Current Decision
## Status
## Consequences