## Context
How/Where shall configuration settings be stored and distributed in code?
## Decision
### Relevant [Quality Scenarios](Quality-Scenarios)
- 100: Effort required for adding multiplayer.
- 102: Effort required for writing tests.
- 103: Being able to change details without adapting high-level code.
- 104: Adding an additional configuration option.
- 106: Adding a new AI through a plugin.
- 110: Low Coupling
- 111: High Cohesion
### Decision Criteria
#### Minimum Requirements
- Possibility to save and restore separately for different users on the same device (mainly affects Desktop).
#### Additional Criteria
- Amount of dependencies produced
- Adherence to the Interface Segregation Principle
- Initial Effort
- Effort for adding settings
- Effort for changing settings (data types etc)
- Ability to add missing default settings in the configuration file/store
- Chance of breaking tests
- Coupling
- Cohesion
### Options
All options fulfill the minimum requirements equally.
1. Storing them in a single class with global access.
2. Storing them in a single class, but distribute them indirectly through a one-or-more-layer composition root
3. Storing them in a single location, but managing them in multiple clusters, where each submodule (e.g. "UI" or "Game Logic") will receive only the relevant settings cluster. One module will probably have to know all clusters. The other modules will have a central place for their settings.
4. Storing them in a dynamic settings class which does not know any settings itself. The key of each configuration option will only be known in the perimeter where it is used. This also means that no class will know all settings. 

For an example of an efficient C# implementation (applicable in parts to each of the options) see [this link](https://www.codemag.com/article/0407081/Building-a-Better-Configuration-Settings-Class). However, a similar solution with containment rather than inheritance would be preferred here.

See also [Service Locator Pattern](http://gameprogrammingpatterns.com/service-locator.html).
The settings itself should not be behind a Service Locator, but loading and saving should be.
#### Decision Matrix
| Feature | Option1: Global singleton | Option2: Settings injection | Option3: Multiple clusters | Option4: Dynamic settings |
|--| --- | --- | --- | --- |
| # of dependencies | + Only one dependency wherever settings are required. | ++ No class dependency; Settings (or lambdas) injected at construction time. | + Only one dependency wherever settings are required. | + Only one dependency wherever settings are required. |
| ISP adherence | -- Every setting is known to every class. Core modules might depend on UI settings unknowingly. | ++ Only relevant settings are known to each class. | + Only relevant settings are known to each module.<br />- All module settings are known to each class. | ++ Only relevant settings are known to each class. |
| Initial Effort | ++ No additional setup required. | - A concept must be created for distributing settings. | + One class for each module, but no additional setup. | - A concept must be created for creating/maintaining default configuration files.<br />- The dynamic settings class must be developped. |
| Adding settings | ++ No additional changes required. | -- Setting must be added to an injection chain which might affect several classes. | ++ No additional changes required. | ++ No code changes at all, new setting can simply be asked.<br /> - Configuration file may have to be manually adapted.<br /> - Chance of double default values. |
| Changing settings | ++ Only relevant code needs to be updated. | - Relevant code and possibly injection chains need to be adapted. | ++ Only relevant code needs to be updated. | ++ Only relevant code needs to be updated. |
| Defaults in File | ++ Default settings can be stored in code and written to file if missing. | ++ Default settings can be stored in code and written to file if missing. | ++ Default settings can be stored in code and written to file if missing. | -- Default Configuration file needs to be adapted manually. |
| Coupling | -- Every class coupled to all settings. | ++ Classes are only coupled to parameters, not settings classes | + Every class coupled to its modules' settings. | + All classes coupled to the same generic interface. |
| Cohesion | -- All unrelated settings in the same place. | -- All unrelated settings in the same place.<br />+ This place is visible to only a small part of the code. | ++ Related settings are clustered (on a module level; deeper clusters possible).<br />- One module will still contain all the settings, but clustered. | ++ No class knows about unrelated settings. |

### Current Decision
The decision was made for option 3 since it only has two minor drawbacks, but no major ones (unlike the other three).

## Status
Decided

## Consequences
A concept should be documented for this to keep dependencies low.