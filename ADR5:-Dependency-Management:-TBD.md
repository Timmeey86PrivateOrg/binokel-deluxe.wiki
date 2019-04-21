## Context
How shall build dependencies be handled?
Note that this decision does not affect runtime dependencies.
## Decision
### Relevant [Quality Scenarios](Quality-Scenarios)
- All developer quality scenarios: Developers might be scared off if dependency management requires many manual painful steps.
### Decision Criteria
#### Minimum Requirements
- Must work on continuous integration agents
- Must work on the main development platform (Windows)
- Must get along with Visual Studio 2017
#### Additional Criteria
- Ability to work on other development platforms (mainly Mac, since Xamarin does not support Linux)
- Effort required for setup and maintenance
### Options
1. NuGet
2. Gradle
3. Ant

### Current Decision
NuGet, since it is built into Visual Studio
## Status
Decided
## Consequences
Any desired dependency must be available as a NuGet package.