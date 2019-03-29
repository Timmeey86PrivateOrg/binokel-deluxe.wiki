# Introduction

What is **Binokel Deluxe**?
* A cross-platform single-player offline app which allows playing the card game "Binokel"
* It is available in multiple languages (and some dialects) 
* It has configurable rules in order to cope for regional differences
* It has a configurable amount of opponents
* It is open-source with high quality architecture documentation
* It provides an easy way to learn and get better at the game

## High Level Use Cases
![](https://raw.githubusercontent.com/Timmeey86/binokel-deluxe/master/doc/modelio/img/01_HighLevelUseCases.png)

A detailed list of requirements is assembled in the form of [User Stories](User-Stories). You can skip this if you just want to get an overview for now.

# Quality Goals

| Quality Goal | Reason and Details |
| --- | --- |
| A fair and reliable game (Functional Correctness/User Error Protection) | Since nothing is more frustrating than an opponent winning due to a bug in the game, correctness is the main quality goal to keep players happy. For the same reason, all players (computer or human) need to be prevented from doing illegal moves by accident or intentionally. |
| A quick start (Learnability) | Explaining the game to friends is usually very time consuming. The app should aim to speed up this process to prevent players from being bored / annoyed / frustrated before having played it. In theory, this could also make people teach the game by using the app rather than explaining things themselves. |
| Low effort for writing tests (Testability) | In order to achieve functional correctness, the code needs to be written in a way that keeps the overhead for writing tests as low as possible. This is usually achieved indirectly by trying to achieve high cohesion and low coupling, and then using mocks or fakes for dependencies in order to quickly create the object to be tested in an isolated environment. |
| An example for developers (Analysability) | One of the driving forces of this project is getting an idea about the benefits of lean, agile software architecture documentation. Potential contributors or interested software developers shall be able to quickly get an idea of what the app does, what it tries to achieve and how and why things are done. |
| An extensible game (Modifiability) | The game should be designed in a way which allows additional core features without breaking existing functionality, for example multiplayer support or support for two or more than four players. Luckily, code that is easy to test is usually easy to extend as well, so once again this is about high cohesion and low coupling. |

# Stakeholder

| Stakeholder | Description |
| --- | --- |
| Player | Anyone who just wants to play the game, but is not interested in development or software architecture. This is the group of people the App is built for. |
| Developer | The main developer or any contributor assisting in developing new features, fixing existing features, writing unit tests or adding missing documentation. Developers may also be players, but with a strong interest in the code. |
| Translator | People who would like to play the game in their own language, or want to make the game accessible to more people. This group may contain people without any programming experience. |
| Software Architecture Enthusiast | A person who is interested in Arc42, read a book on Software Architecture Documentation or finished an iSAQB certification. This group is mainly interested in the documentation, but may still contain players or developers. |