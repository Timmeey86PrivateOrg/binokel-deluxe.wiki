## Context
It is state-of-the-art to have a continuous integration pipeline early in a project's life cycle so you can deploy and test the software with minimal effort whenever you like. Additionally, integration problems are detected in an early stage where there is not a lot of pressure due to time or budget reasons.
## Decision
### Relevant [Quality Scenarios](Quality-Scenarios)
- No directly related scenarios. This is more of a general software quality decision
### Decision Criteria
#### Minimum Requirements
- Must be free to use
- Must support building for the desired target platforms
- Good support in case of technical difficulties (active community)
#### Additional Criteria
- A fast build is preferrable
### Options
- [Travis](https://travis-ci.com/)
- [Azure DevOps Pipelines](https://azure.microsoft.com/en-us/services/devops/pipelines/)
- [TeamCity](https://www.jetbrains.com/teamcity/)
### Current Decision
The decision was made for `Azure DevOps` rather than `Travis CI` since Azure offers a MAC build slave with preinstalled Xamarin and allows creating an Android App within minutes, while also being able to build for Desktop platforms. Travis offers Android and MAC as different build slaves. Additionally, setting up and debugging Azure DevOps Pipelines took less time.
`TeamCity` was not analyzed since it is just a tool but does not offer free cloud-based build slaves. 
## Status
Decided
## Consequences
No major consequences are known as of now.