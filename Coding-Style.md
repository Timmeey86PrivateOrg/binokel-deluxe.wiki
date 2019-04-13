Currently, this is only a list of things that become obvious one after another while trying things out or developing the actual game.

* Whenever two equally complex solutions exist, where one involves inheritance and the other involves composition, prefer the composition one.
* Non-UI code should not depend on MonoGame in case the framework will be replaced.
* Class names and method names shall be in CamelCase with the first letter being a capital letter, with the exception that interfaces receive a capital `I` in front of what would be the regular name (this means interfaces start with two capital letters).
* Each class shall have a comment stating the responsibility of that class. 
* Method comments should only be made if they explain more than the method/property name.