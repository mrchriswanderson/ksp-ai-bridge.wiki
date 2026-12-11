# KSP AI Bridge

> **Changed in this fork:** [upstream's page](https://github.com/IshiakiZ/ksp-ai-bridge/wiki/Home). See [About this fork](About-this-fork).

An AI designs, launches, flies and lands rockets in Kerbal Space Program 1 while you watch. The short version is on the repository's front page.

This is the fork's wiki: upstream's pages, changed where this build differs, and pages of its own (*new* below). [About this fork](About-this-fork) says what differs from upstream and where each change is in the code. It describes the build of 2026-12-07 07:32 (`20261207073217`: one build, the same in both games), the one whose time the game's AI Bridge panel shows at its foot ("build 26-12-07 07:32") and [`ksp_status`](ksp_status) gives as `bridge_build`. Where a tool's description says more than these pages, it may describe a newer build than the game has.

**Setting up**

* [The long description](The-long-description): everything the front page said before it was cut short, and what was tried on each system
* [Installing](Installing)
* [A model on your own computer](A-model-on-your-own-computer), instead of Claude
* [Voice edition](Voice-edition): the ship talks, and listens

**Using it**

* [Talking to the AI](Talking-to-the-AI) from inside the game
* [Tools and autopilots](Tools-and-autopilots): what the AI can do
* [Describing a craft](Describing-a-craft): the parts list [`ksp_build`](ksp_build) takes
* [Jobs longer than one tool call](Jobs-longer-than-one-tool-call)
* [Playing a career](Playing-a-career) (*new*): contracts, research, buildings, crew, the launch checks
* [Realtime AI and AI Freeze](Realtime-AI-and-AI-Freeze) (*new*): what the game does while the AI thinks, and the player's controls
* [The flight recorder](The-flight-recorder) (*new*): every mission recorded
* [Multiplayer](Multiplayer) (*new*): with LunaMultiplayer, each player's time, what is refused, the server's chat and part limits, and docking with another player's craft
* [Refueling](Refueling) (*new*): moving fuel between a craft's tanks, a tanker or a visitor docked to a station ([`ksp_resources`](ksp_resources))

**The craft in the air**

* [Structure and strain](Structure-and-strain): how well a craft is holding together, measured and estimated
* [The air](The-air-and-the-radio#the-air-ksp_air): what the air is doing to a craft, steadying it or upsetting it ([`ksp_air`](ksp_air))
* The weather: wind, storms and the launch go / no go ([`ksp_weather`](ksp_weather), in [Tools and autopilots](Tools-and-autopilots))

**Radio**

* [The radio](The-air-and-the-radio#the-radio-ksp_comms): how far a craft's aerials reach, and whether it is heard from each world ([`ksp_comms`](ksp_comms))

**For the AI flying** (*new*)

* [AI guides](AI-Guides): which tool for which job, and the traps the flights have found

**How well it works**

* [What has been flown](What-has-been-flown)
* [Limits](Limits)
* [Developing](Developing)
