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
  - Current show stoppers:
    * On MacOS, building for android does not seem to work (See [here](https://forum.unity.com/threads/travis-ci-android-build-under-osx-fails-to-load-installed-android-support-for-editor.521162/) for example).
    * On Windows and Linux, building by command line is not possible with a free license, since unity cannot be activated for free mode on the command line (See [here](https://answers.unity.com/questions/356476/is-it-possible-to-make-an-activation-of-unity-via.html) and [here](https://forum.unity.com/threads/activating-unity-free-in-batchmode.533021/))
* MonoGame
* Felgo
* Corona
### Current Decision
## Status
## Consequences