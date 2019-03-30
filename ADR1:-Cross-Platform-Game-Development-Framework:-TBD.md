## Context
Being a cross-platform game is one of the [core elements](Introduction-and-Goals#introduction) of **Binokel Deluxe**. At the sime time, this is also the main technical risk ([Risk-1](Technical-Risks)). In order to reduce that risk to a minimum, handling of cross-platform differences should be left to people with a high experience in that - in other words, the creators of a cross-platform development framework. In order to be able to pick the most suitable framework, the programming language will be a result rather than a criteria for selecting the framework.
## Decision
### Decision Criteria
#### Minimum Requirements
* Support for at least Windows, Linux, Android, iOS?
* Free or Open Source license
* Up-to-date API documentation
* Access to tutorials
* Active community or free support
* Suitability for 2D applications (a 3D VR Binokel Game might be a bit of overkill...)
#### Additional Criteria
* Support for additional operating systems/platforms
* Support for consoles
* Simulation for the target platforms
* Suitability for continuous integration
* Effort required to compile for all platforms
* Possibility to compile/debug for non-Windows platforms on Windows
### Options
For 2D cross-platform game development, the three most popular and suitable frameworks found were:
* Unity
* MonoGame
* Felgo
### Current Decision
## Status
## Consequences