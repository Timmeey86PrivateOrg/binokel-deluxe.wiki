Basic solution strategy (will be documented in more detail at a later time:)
The current step is higlighted in a bold font

1. Set up a cross-platform project with a continuous integration chain
1. Decide and document the first important decisions. Decide and document other concepts whenever necessary.
1. Create a state machine for the game and offer interfaces for it.
1. Create an interface for the UI and write a controller with dummy implementations against that interface.
1. **Design a cross-platform development UI with the intent to completely replace it later on. This allows minimizing the effort required to change the whole GUI layer.**
1. With the experience from steps 3-5, write down rules for the future coding style.
1. Adapt all current code to the coding style as proof of concept. Adapt the coding style as necessary.
1. Properly implement the game controller, with dummy (dumb) AI implementations.
1. Implement at least one AI implementation.
1. Write a proper UI. Anything that is common with the development UI, but does not directly work with textures, fonts or similar (but maybe their sizes) should be moved to a library that does not depend on the cross-platform framework being used. This reduces the effort required for switching to a new cross-platform UI framework in future.