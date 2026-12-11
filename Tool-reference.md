# Tool reference

Every tool the AI can call, made from the tool code of release `r3` (commit `b7a552a`) when this wiki is published, so it always matches the release. Each page is the text the AI reads: what the tool does and each of its parameters. [Tools and autopilots](Tools-and-autopilots) groups them by job; [About this fork](About-this-fork) says what the fork added.

| Tool | Area | What it does | Origin |
| --- | --- | --- | --- |
| [`ksp_air`](ksp_air) | Telemetry | What the air is doing to the craft. IN FLIGHT it is measured: speed, Mach number, the pressure of the air on the craft, the angle the nose is off the way it flies, ... | upstream's |
| [`ksp_ascent`](ksp_ascent) | Autopilots | Autopilot: fly from the launch pad (or the surface of any body) to a circular orbit. | upstream's |
| [`ksp_attitude`](ksp_attitude) | Flying | Point the vessel and keep it there using the bridge's own attitude controller (works on any controllable vessel, whatever its SAS level). | parameters added in this fork |
| [`ksp_auto_pause`](ksp_auto_pause) | Time and long jobs | How the game waits for you while you think, for this flight (AI Freeze). | new in this fork |
| [`ksp_autopilot`](ksp_autopilot) | Flying | Manage the autopilot. action=status shows what it is doing; abort stops the running program and cuts the throttle; release drops every hold (attitude, throttle, ... | upstream's |
| [`ksp_bodies`](ksp_bodies) | Telemetry | Planets and moons with the numbers needed for planning: radius, surface gravity, atmosphere height, sphere of influence, a sensible low-orbit altitude and its speed, ... | upstream's |
| [`ksp_build`](ksp_build) | Design | Design and assemble a craft, save it and open it in the editor. | upstream's |
| [`ksp_call_limit`](ksp_call_limit) | Time and long jobs | How long this client lets one tool call run, as measured by the server. | upstream's |
| [`ksp_chat`](ksp_chat) | Talking with you | Talk with the player. They can type to you in the game's AI Bridge panel at any time, as a question (Ask), an instruction (Tell) or just a message, and it reaches you ... | upstream's |
| [`ksp_comms`](ksp_comms) | Telemetry | The craft's radio, in the editor or in flight: its aerials and what they add up to, how far that reaches the tracking station or a craft like itself, and heard_from: ... | upstream's |
| [`ksp_contracts`](ksp_contracts) | Career | Career contracts. action=list shows the contracts on offer and the active ones: what each pays (advance, on completion, on failure), its deadline, and every objective ... | new in this fork |
| [`ksp_control`](ksp_control) | Flying | Direct controls for the active vessel. Any combination of: throttle (0 to 1, held until changed), stage=true (fire the next stage), sas / rcs / gear / lights / brakes ... | upstream's |
| [`ksp_craft`](ksp_craft) | Design | Work with saved craft. action=info gives stats and the part list of the craft open in the editor (with breakdown=true also where its mass and its money are: the parts ... | upstream's |
| [`ksp_crew`](ksp_crew) | Career | The crew. action=list shows every kerbal on the roster: role, level (0 to 5) and experience with the experience the next level needs, what the flight they are on adds ... | new in this fork |
| [`ksp_debug`](ksp_debug) | Session | What the game's own debug window (Alt+F12) shows. | new in this fork |
| [`ksp_dock`](ksp_dock) | Autopilots | Docking. action=ports lists the docking ports of this vessel and of the target with their sizes and states. | parameters added in this fork |
| [`ksp_drive`](ksp_drive) | Autopilots | Autopilot: drive a rover over the ground to a spot and stop there with the brakes on. | upstream's |
| [`ksp_eva`](ksp_eva) | Autopilots | Kerbals outside the ship. action: status - who is aboard or outside, what the kerbal is doing, jetpack propellant, hatches and ladders in reach, nearby vessels. | upstream's |
| [`ksp_events`](ksp_events) | Telemetry | Things that happened in flight since an event id: staging, lift-off, parts destroyed, crashes, situation changes, sphere-of-influence changes, autopilot program results. | upstream's |
| [`ksp_execute_node`](ksp_execute_node) | Autopilots | Autopilot: fly the next maneuver node. Turns to the burn direction, time-warps to the start, burns (staging if a stage runs dry) and removes the node. | upstream's |
| [`ksp_flight_data`](ksp_flight_data) | Records | The flight recorder: every mission of the loaded game recorded all through its flight, kept in the game's save folder (KSP/saves/<save>/AIBridge/). | new in this fork |
| [`ksp_flight_plan`](ksp_flight_plan) | Time and long jobs | Hand the game a whole sequence of commands to carry out by itself. | parameters added in this fork |
| [`ksp_flight_save`](ksp_flight_save) | Time and long jobs | Save points and endings for a flight. quicksave / quickload store and restore the flight under 'name' (do this before anything risky); revert_to_launch puts the craft ... | upstream's |
| [`ksp_fly`](ksp_fly) | Autopilots | Aircraft autopilot (winged craft in an atmosphere). | upstream's |
| [`ksp_goto`](ksp_goto) | Session | Change scene: space_center, vab (rocket editor), sph (plane editor), tracking_station or main_menu. | upstream's |
| [`ksp_land`](ksp_land) | Autopilots | Autopilot: land the vessel, whatever the world. | upstream's |
| [`ksp_launch`](ksp_launch) | Design | Roll a craft out and start the flight. With no craft name it launches whatever is open in the editor. | parameters added in this fork |
| [`ksp_message`](ksp_message) | Session | Show a short message on the player's screen, e.g. | upstream's |
| [`ksp_milestones`](ksp_milestones) | Career | The world firsts (milestones) of the game (a sandbox game keeps them too, without pay): the firsts done (first launch, reaching space, the records, the landings at ... | new in this fork |
| [`ksp_multiplayer`](ksp_multiplayer) | Multiplayer | Multiplayer with LunaMultiplayer (when this game is connected to a server; ksp_status shows "multiplayer"). | new in this fork |
| [`ksp_node`](ksp_node) | Autopilots | Maneuver nodes by hand. action=list shows each node and the trajectory after it (including encounters and closest approach to the target); add creates one at 'at' ... | upstream's |
| [`ksp_part_action`](ksp_part_action) | Flying | Use a part's right-click menu. action=menu shows the buttons, actions and readouts the part offers right now; do presses one (e.g. | upstream's |
| [`ksp_part_info`](ksp_part_info) | Design | Full details for specific parts: node positions, dimensions, modules, description. | upstream's |
| [`ksp_parts`](ksp_parts) | Design | Search the parts catalog of this install: the game's own parts and those of every mod the player has installed, which are used exactly like the game's own. | upstream's |
| [`ksp_plan`](ksp_plan) | Autopilots | Create a maneuver node for a standard maneuver and report where it leads. | upstream's |
| [`ksp_raw`](ksp_raw) | Anything else | Escape hatch: call any AI Bridge command directly. | upstream's |
| [`ksp_research`](ksp_research) | Career | Career and science research. action=list shows the save's science, the nodes researched, the nodes that can be researched next (each with its science cost, whether it ... | new in this fork |
| [`ksp_resources`](ksp_resources) | Refueling | The flown craft's resources, and moving them between its tanks: refueling. | new in this fork |
| [`ksp_saves`](ksp_saves) | Session | Save games. action=list shows them; load opens one (ends at the Space Center); new creates a save (mode sandbox, science or career; sandbox has every part unlocked ... | upstream's |
| [`ksp_science`](ksp_science) | Career | Science experiments on the active vessel. | parameters added in this fork |
| [`ksp_screenshot`](ksp_screenshot) | Session | Look at the game. Returns the current frame as an image; optionally moves the camera first. | upstream's |
| [`ksp_space_center`](ksp_space_center) | Career | The space centre's buildings and the Administration building's strategies. | new in this fork |
| [`ksp_start_game`](ksp_start_game) | Session | Launch Kerbal Space Program if it is not running. | upstream's |
| [`ksp_status`](ksp_status) | Session | Start here. Reports whether KSP is running and where the game is: scene (main_menu, space_center, vab, sph, flight, tracking_station), current save, game time, the ... | upstream's |
| [`ksp_structure`](ksp_structure) | Telemetry | How well the craft is holding together. IN FLIGHT it is measured: each joint's pull and twist against what breaks it (percent_of_breaking), how far the craft is bent ... | upstream's |
| [`ksp_terrain`](ksp_terrain) | Telemetry | What the ground is like at a spot: terrain height, slope (and whether that is fit to land on), biome, distance and bearing from the vessel, and, near the vessel, any ... | upstream's |
| [`ksp_time`](ksp_time) | Time and long jobs | Pause the game or slow it down (slow motion), in flight, or put it back. | new in this fork |
| [`ksp_ui`](ksp_ui) | Session | Deal with on-screen UI. action=dialogs lists open popups with their text and buttons; click_dialog presses a popup button by its label; buttons lists visible labelled ... | parameters added in this fork |
| [`ksp_universe`](ksp_universe) |  | Everything in the game, read from any scene; never switches craft. | new in this fork |
| [`ksp_vessel`](ksp_vessel) | Telemetry | Telemetry for the vessel being flown: situation, altitude, speeds, attitude, orbit (apoapsis, periapsis, times, inclination, upcoming encounters), thrust, TWR, ... | upstream's |
| [`ksp_vessel_parts`](ksp_vessel_parts) | Telemetry | Parts of the vessel in flight (or of the craft open in the editor) with their state: engine running or flamed out, parachute stowed or deployed, panels extended, fuel ... | upstream's |
| [`ksp_vessels`](ksp_vessels) | Telemetry | Other vessels. action=list shows every vessel in the save with an id, and for each launch its date (launched, launched_ut), mission_time and crew ("not launched" ... | parameters added in this fork |
| [`ksp_voice`](ksp_voice) | Voice edition | The ship's voice (voice edition). action=on makes the ship's computer call out the flight by itself in a spoken voice inside the game (lift-off, staging, orbit, burn ... | upstream's |
| [`ksp_wait`](ksp_wait) | Time and long jobs | Wait in real time until something happens, instead of polling. | upstream's |
| [`ksp_warp`](ksp_warp) | Time and long jobs | Time warp. Give one of: to (apoapsis, periapsis, node, soi), seconds, ut, or rate (0 to 7, where 0 is normal speed). | upstream's |
| [`ksp_weather`](ksp_weather) | Telemetry | The weather where the craft is (at the space centre outside flight), from the Natural Weather mod when it is installed (without it the air is still and nothing here ... | upstream's |
