
# Development

Development will be completely open source. The project will be hosted on GitHub from day one. *?Assets will be kept separate from the code repo.?*

## Technology

Taking advantage of modern software environments, the entire client should run in a web browser client. Today's browsers are incredibly powerful, and with the correct usage can provide any features a game title needs.

For multiplayer aspects, a node.js server will handle all necessary sockets. The multiplayer server will be easily installable in a stand-alone environment (indeed, the single player version will actually be the full multi server running locally).

### Client

Communication between the client and server will happen over [socket.io](http://socket.io). The SNS core libraries will be a vanilla model wired to Socket.io. These core objects will allow hooking into the game state.

The console interfaces will be in DOM. By exposing a consistent and clean socket.io interface and a framework agnostic game model, developers will be free to choose which DOM technology to use when creating consoles and clients. Core dev will probably use [AngularJS](https://angularjs.org/).

The viewscreen will be WebGL, probably using the [THREE.js](http://threejs.org) library with [S3age](https://github.com/DavidSouther/S3age) and others plugins, as needed. Consoles themselves can, of course, use WebGL to display their interface. The helm would have a 3d rendering of the current trajectory and attitude. Engineering would have a detailed schematic of the player's vessel. Weapons would have a schematic of the enemy vessel, to use for specifying targets.


[WebRTC](http://www.webrtc.org/) offers some great opportunities for doing neat things in the multiplayer, including a "cheap" ventrillo alternative. This could also be a fun "open hailing frequencies" game mechanic - set up a webcam correctly, and get the full experience of Captains staring each other down over massive viewscreens!

#### Audio

Audio has some very interesting ideas. Sound effects should be "Inside Ship" - heavy on internal sounds, machinery, etc. The larger the ship, the higher the crew luxury, the less that machinery will sound on the bridge. Think about the differences between the Red October (the nuclear submarine), a diesel sub, and the USS Enterprise D. The first two would be incredibly noisy, while the third has diplomatic luxury and would be more comfortable with a low thrumming of energy from the ship's core.

Music should be a dynamic system. It should be electronica inspired, and keyed to the current state of the game. Let's take a battle for a concrete example. As the battle begins, the music track starts at 80bpm. The BPM itself will be tied to the % health of the currently weaker vessel, maxing out between say 140 and 180 BPM immediately before destruction. The player's vessel itself has a base bass loop, that unerlies the entire composition. The shields have a mid-range loop, that starts the battle very clean. As the shields are damaged, the shield loop gets increasingly distorted, until being nearly pure static in its frequency ranges as the shields are disabled. Finally, the weapons systems have high-range, perhaps hihat loops, that crescendo as the weapon charges, dropping back to no volume after firing.

This combination of music and sound effects should provide a fantastic tension in the game, and should help greatly in keeping the game world fun and interesting during play.

### Server

The server will be a node server that compiles and serves client assets on the fly, alleviating a need for a compilation step during development. The server will run the actual game state and update code, being responsible for calculating all physics in the game. It will not handle AI - that will be the responsibility of AI aware browser consoles. 

### Code

Code will be written in [CoffeeScript](http://coffeescript.org), [Jade](http://jade-lang.org), [Stylus](http://learnboost.github.io/stylus/), and Web GLSL.

## Phases

This doc describes a hugely ambitious project, on par with a AAA game title. Without a large team, these phases should get us through some basics to a minimum viable product, and hopefully build some excitement.

### MVP

1. Earth, Navigation, Viewscreen. The viewscreen will have several views out from the ship's location. The ship will be in orbit, and navigation will be able to guide the ship between orbits. Game state must be in a module portable between the browser and Node, as it will run in both places.
  * Earth: A sphere with a texture.
  * Viewscreen: Show the Earth, with a starfield skybox and orbital projection.
  * Navigation: Schematic representation of Earth and ship, orbital projection, and ship rotation controls.
  * The conn shows as an overlay on top of the Viewscreen.

1. Moon, Improved Navigation. Adding a second body to the system allows a much wider variety of navigational options.
  * Moon: Second sphere with texture. Basic system physics (treat as inertial frame, only calculate 3-body for the craft).
  * Improved Navigation: add Burn Plan to Conn.

1. Networking. The Viewscreen can and should be run on a dedicated high-graphics client, allowing the consoles to run from lower-powered clients. The different ship consoles will communicate through a server backend to maintain state.
  * Networking: The Viewscreen and Conn will connect over sockets to a node server. The node server will handle game state updates, pushing new state to the various connected consoles. The consoles will render normally.

1. Tactical, AI Ship. Adding an AI enemy and combat allows the core gameplay to begin play. Minimal tactical is beam weapons and hull damage only.
  * AI Ship: Mesh, texture, and shader assets. AI can navigate, either station keeping or seeking. Weapons fire every N seconds(?).
  * Tactical: Beam graphics, basic ship targeting (point and click), beam range and weapon cooldown. "Fire!"

1. Mars, Sol. Adding a second planet and the star to the system finishes the minimum core of the game.
  * Mars, Sol: Assets
  * Physics: Move inertial planetary systems to stellar system. To simplify physics, all body orbits will be parameterized to a closed form elipse. Only vessel calculations then need be computed, since everything else is "static", at least orbitally.

1. Procedural System Generator. With parameterized base stars, planets, and moons, we can generate a variety of systems to test gameplay and system performance. These won't be completely random, but seeded from known star and planet catalogs of the local stellar neighborhood. Alderson Tramlines to jump between systems.

At this point, we have two (three?) working consoles, all the basics of ship combat, and could begin playing single-player games.

### Basic Game

* **System Jumps**
* **Navigation** Continued play testing and improvements.
* **Tactical**
  1. Exotic Weapons
  1. Shields
  1. Subsystems
* **Engineering**
  1. Power management
  1. Damage control
  1. Ship improvements
* **Science**
  1. System scanning
  1. Ship scanning
* **Combat**

### Fleets
* **Communication**
* **Fleets**
  1. Fleet navigation
  1. Fleet formations
  1. Fleet combat - just multiship combat? Lots of AI work.
* **Fleets 2**
  1. Resources
  1. Installations
  1. Ship construction
  1. Ship research

### Full Game
* **Engagements** Large scale set pieces, composed of several objectives. About 45 minutes' worth of playable content per engagement.
* **Campaigns** Groups of engagements with a good story and progression. Should shoot for about 10 hours of playtime, ~14 engagements.
