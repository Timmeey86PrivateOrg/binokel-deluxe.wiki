Basic solution strategy (will be documented in more detail at a later time:)
The current step is higlighted in a bold font

1. Set up a cross-platform project with a continuous integration chain
1. Decide and document the first important decisions. Decide and document other concepts whenever necessary.
1. Create a state machine for the game and offer interfaces for it.
1. Create an interface for the UI and write a controller with dummy implementations against that interface.
1. Design a cross-platform development UI with the intent to completely replace it later on. This allows minimizing the effort required to change the whole GUI layer.
1. Add [Style Cop Analyzers](https://www.nuget.org/packages/StyleCop.Analyzers/) to the solution and fix any warnings it produces in all of the existing code (will be a lot).
1. **Properly implement the game controller, with dummy (dumb) AI implementations**.
   1. Split the UI interface into smaller interfaces.
   2. **Split the Game Controller into several classes.**
   3. Implement storing and restoring of state in accordance with [Concept: Saving and Restoring State]((Concept)-Saving-and-Restoring-State)
1. Implement at least one AI implementation.
1. Write a proper UI. Anything that is common with the development UI, but does not directly work with textures, fonts or similar (but maybe their sizes) should be moved to a library that does not depend on the cross-platform framework being used. This reduces the effort required for switching to a new cross-platform UI framework in future.
1. Implement the Bettel and Durch game mechanics and predict and document the effort required for doing this on the finished game. This shall be performed as a validation of the architecture at that point and for potential lessons learned.