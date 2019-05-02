Basic solution strategy (will be documented in more detail at a later time:)
The current step is higlighted in a bold font

1. Set up a cross-platform project with a continuous integration chain
2. Decide and document the first important decisions. Decide and document other concepts whenever necessary.
3. Create a state machine for the game and offer interfaces for it.
4. Create an interface for the UI and write a controller with dummy implementations against that interface.
5. **Design a cross-platform development UI with the intent to completely replace it later on. This allows minimizing the effort required to change the whole GUI layer.**
6. Properly implement the game controller, with dummy (dumb) AI implementations.
7. Implement at least one AI implementation.
8. Write a proper UI. Anything that is common with the development UI, but does not directly work with textures, fonts or similar (but maybe their sizes) should be moved to a library that does not depend on the cross-platform framework being used. This reduces the effort required for switching to a new cross-platform UI framework in future.