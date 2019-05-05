# Context
Binokel Deluxe is supposed to have [high quality architecture documentation](Introduction-and-Goals#introduction). Apart from continuously deciding which parts need to be documented, the documentation also needs to stay up-to-date, but not too up-to-date.
# Solution
## Details
Classes which are part of the documentation will receive a `// DOOCUMENTED` comment before the relevant part (which might be a whole class or file).
Whenever a pull request is ready for being merged, the Modelio documentation in that pull request will be analyzed before merging. The pull request will not be merged before the documentation is up-to-date.
Note that Modelio does not support merging, so documentation updates must be coordinated.
## Checklist for PRs for new features:
* [ ] Documentation of [crosscutting concerns](https://github.com/Timmeey86/binokel-deluxe/wiki/Crosscutting-Concerns) and [architectural decisions](https://github.com/Timmeey86/binokel-deluxe/wiki/Architectural-Decisions) or changes to existing ones is up-to-date or unaffected.
* [ ] Modelio documentation was adapted, if applicable, or required changes to Modelio documentation have been described. (In the latter case, the repository owner needs to update the documentation in `master` before merging the PR).
* [ ] Code which is described in Modelio has a // DOCUMENTED tag.
* [ ] Unit Tests were added to critical/complex parts.
* [ ] No Style Cop warnings, or a task for fixing them has been created at [the project board](https://github.com/Timmeey86/binokel-deluxe/projects/1)
* [ ] PR was built successfully in Azure Pipelines.
* [ ] PR did not add unintended module dependencies.
* [ ] PR does not contain any // TODO comments
## Checklist for PRs for improvements to existing features:
* [ ] Modelio documentation was adapted for changed code which contains a // DOCUMENTED tag, or required changes to Modelio documentation have been described. (In the latter case, the repository owner needs to update the documentation in `master` before merging the PR).
* [ ] Unit Tests were added or adapted.
* [ ] No Style Cop warnings, or a task for fixing them has been created at [the project board](https://github.com/Timmeey86/binokel-deluxe/projects/1)
* [ ] PR was built successfully in Azure Pipelines.
* [ ] PR did not add unintended module dependencies.
* [ ] PR does not contain any // TODO comments
## Checklist for PRs for documentation updates:
* [ ] Code which is described in Modelio has a // DOCUMENTED tag.
