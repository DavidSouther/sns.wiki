Overall, game mechanics are built on a resource management scheme. Within the ship, three resources are available for broad tasks: fuel, energy, crew. On the ship, these are generally use-only within a sortie, and refilled when returning to base. Within a fleet, resources are used to build, repair, and improve vessels and installations. Vessels carry out your objectives, while installations generate resources. Primary resources are Hydrogen (power/fuel), Common Metals (General construction), Rare Metals (specialty construction), and Population (personnel resources for ships and installations).

## Consoles

This game mode uses a hierarchy of "consoles" to engage with various aspects of naval command management. Consoles allow interacting with specific portions of the game. Ship consoles coordinate commands to individual systems. The command console gives commands to other ship consoles, specifying higher level objectives that the system consoles engage. In a single player setting, players will typically work in the Command console, allowing game AI to handle specific actions, but will be able to "take over" specific actions as needed. In co-op single-ship multiplayer, one crew will man several consoles together.

In multi-ship settings, consoles begin to coordinate groups of ships, stations, and planets. Fleet commanders can provide formation and objective orders to a group of ships, and provide requests for ships from naval command or order their private stations to repair and manufacture their vessels. Station commanders organize the production, inputs, and outputs for a station, while a system governor coordinates the continuous transfer of materials around the extraction, refinement, and production centers.

A fleet admiral coordinates the same, at a multi-system level.

### Single Ship

* **Navigation** Manage your ship's position in the universe, from altering orbits around a body for different effects to moving between systems and coordinating Alderson jumps. Decisions include getting to certain points within allotted time, while conserving fuel efficiency for future engagements and missions. During engagements, must handle maintaining orbits while bringing weapons to bear and keeping weak spots from enemy fire. Resource: Fuel
   * *Rotation* ships are large craft, with significant mass to manage in combat situations. While thrusters across the ship are able to provide any needed change in rotational orientation, it does take some time to rotate the ship to an appropriate vector. A good helmsman will maintain an orientation vector in combat. A great helmsman will schedule reverse burns to control the torque at various points of the maneuver. (See Kerbal Space Program.)
   * *Burn plan* The most basic navigation technique. The conn plots the current orbit on a schematic of the system. The helmsman can then choose a point on the projected orbit to schedule a burn, specifying ship orientation and burn rate and time. The conn will then plot a second orbital line, based on the calculated orbit after the first burn. The helmsman can continue building plans indefinitely. The conn will alert the helmsman if a deemed "unsafe" burn is chosen. See (Kerbal's MechJeb mod.)
   * *Position/Orientation/Time* The helmsman chooses a point above the body's surface in Latitude/Longitude/Altitude components, chooses an orbital orientation for the desired orbit when at the position, and chooses some delta-T range for the orbit to take. The conn then computes a potential burn plan, which the helmsman is free to edit as needed. (Doesn't have a Kerbal equivalent?)

* **Tactical** Manage fire control on a vessel, attacking targets of interest. Basic combat involves point-defense lasers vs missiles, and heavy lasers for more direct engagement. Tactical designates target areas on enemy vessels for various weapons, and manages point-defense laser concerns. Lasers take a drain on energy, missile supply is limited. Resource: Energy, Missiles

   * *Kinetics* A 100kg missile hitting an object at 225km/h (shuttle reentry speed) imparts some 5*10^12 joules of kinetic energy, causing damage on the scale of a medium sized nuclear power plant. Targeting the missiles requires plotting the trajectory of the projectiles, accounting for the continued orbital trajectory of the firing vessel, the target vessel, and the missile.

   * *Lasers* Beam weapons are much shorter range, but higher precision, than kinetic weapons. Laser systems fall in two broad categories - point defense and heavy damage. Point defense lasers are configured to track and damage missiles while the missile is in flight. The laser must maintain a tight focus on the missile for several seconds to heat the kinetic enough to cause structural collapse. Heavy beam weapons are used to damage large swaths of armor at a time, and possibly rupture the hull directly. Managing beam intensity to cause damage, while not overheating or overdrawing energy is an important task for the tactical officer.

   * *Armor* It's a bit odd, but the most effective armors against kinetic weapons generally involve wrapping your vessel in another layer of explosives. Called Reactive Armor Systems on modern (21st century) tanks, these armors are composed of a layer of explosive between two plates of metal. When the kinetic pierces the outermost layer, the explosive detonates, converting the mass of the kinetic into plasmas and altering the trajectory of the remaining solid, shunting it into yet more armor. Any panel, of course, can only be used once. Keeping a well-armored section of the hull towards an incoming barrage becomes more important as the engagement wages longer.

   * *Marines & Infantry* Simulated, but not played, in the game. *Boarding* Not as common, but a possible covert operation. A small, stealth vessel is released from the parent craft. It intercepts, attaches to, and breaches the enemy hull. Marines attempt to take control of the vessel. Vice versa, marines must respond quickly to enemy boarding attempts. *Powered Armor Drops* These are hard. Read the Mobile Infantry parts of Starship Troopers. Feel free to ignore the politics. This is a tight collaboration between tactical and helm - drops must be at precise points on a planet, and the recovery capsule has an incredibly tight window for return.

* **Engineering** Manage overall vessel health, including general maintenance and improvement outside combat and emergency repairs in combat. Manage overall systems energy levels, routing power to systems in need on-demand. Resource: Energy, Crew, Hull

   * *Energy* Engineering is responsible for maintaining effective energy levels, and routing that power between various ships systems. Nearly everything on the ship takes power - main engines, thrusters, active capacitive armor, beam weapons, life support. Reactive armor and kinetics don't require energy during combat.

   * *Repairs* After combat, hull damage needs repair, reactive armor needs replacing. Weapons need calibrating, reactors need tuning. Keeping a space vessel running well and smoothly is quite the undertaking!

* **Science** Manage vessel observation equipment, including planetary and astrogation observations out of combat and enemy appraisal in combat. In combat, works closely with tactical to provide fire-control recommendations and solutions. Out of combat, work with Engineering on unique ship improvements, and navigation for creative conning solutions. Resource: Energy or Crew

    * *Detection* Vessels don't behave or look much different than a particularly warm metal asteroid when they aren't actively encaging engines. On the other hand, space rocks don't look or behave much differently than unpowered vessels! Add in finding Alderson tramlines to connect to new systems, finding planets, moons, rings, and asteroids in known but uncharted systems, and finding the myriad other unknowns in the Final Frontier, detection makes up a large part of a vessel's science departments responsibility.

    * *Identification* There are hundreds, if not thousands, of objects of interest in a stellar system. Having found them, the science team then must identify them. The basics: orbit, dimensions, and mass. Composition: metals? Rocks? Gasses? Is it a vessel? If so, comms will be brought in to work with IFF. If it's a hostile vessel, identification goes further in identifying strengths and weaknesses: hull composition, power, propulsion, and weapons capabilities, feasible future trajectories.

    * *Research* Science itself is, of course, about testing. The science personnell have a large role and responsibility in both pure research, and in support for other divisions' research. On ship, science can work with other departments to improve ship functionality and systems. They can also gather "pure" research, to pass back to fleet as a resource for larger research projects, improving the systems of the entire armada.

* **Communications** Manage fleet communications, IFF, and non-friendly messaging. Ensure proper Identify Friend/Foe functions, secure communication among friendlies, and manage sending messages to non-friendly vessels. Resource: Minigame

   * *IFF* Comms are responsible for correctly identifying who, and who not, you can shoot.
   * *Diplomacy* Sometimes, you might be able to talk the other guy down.
   * *Fleet / Formations* Secure communication with the fleet is critical for long-duration missions with no realtime contact to the admiralty. When in a fleet action, knowing when and where a vessel must be in formation is the difference between victory and massive fleet destruction before the battle even begins!

* **Command / Executive** Provide overall orders to bridge officers, passing necessary information between stations and making final ship decisions. When both CO and XO are present, decision duties fall to CO while XO handles coordination of the bridge. Resource: All

   * *Goose* Move between locations in a system, using fuel-efficient Hohman & brachistichrone transfers.
   * *Antelope* Move between locations, using constant 15m/s burns.
   * *Eagle* From a long distance (interplanetary), observe targets of interest. Targets have very small burn windows to change course 
   undetected. Maintain higher velocities, but instead of constant burns, keep total speed to match target low.
   * *Cat* Intraplanetary, plot glancing intercept courses. Course should bring vessels past barrage range. Switches to mouse when losing.
   * *Mouse* When enemy is expected to attack, carry out evasive actions. Burn when out of sight (behind planetoids). Escape if possible. Switches to cat when gaining the upper hand.

* **Fleet Commander**
   * *Navigation* Order vessels & groups to certain locations at certain times. Specify fleet layout for larger tactical operations.
   * *Engagements* Specify engagement objectives, from broad "Destroy/Capture" to specific orders for individual vessels.
   * *Repair & Refit* Instruct ships to reconfigure themselves for certain mission parameters.
   * *Requisition* Request additional ships from fleet supplies or civilian manufacturing.
   * **Personnel** Manage population in the fleet's sphere of influence.


## Logistics

Logistics in a system with orbiting planets has not been explored in video games. Keeping resources moving between points when distances are changing and travel times are long & changing is, I think, really interesting.

* **Construction** Manage fleet repair and new vessel and installation construction.
* **Research** Manage research of improvements for across the fleet.
* **Trade** Manage supply lines within and between systems.

### Tech Tree

The tech tree can be broken into Ship and Fleet. Ship improvements affect a single vessel, and are the types of things a crew could perform independently. Its progression will be bounded by research in the Fleet tree - certain levels will be unavailable without the appropriate fleet research, while some fleet research will grant every ship in the fleet other improvements.

* **Fleet**
  * *Propulsion* Efficiency improvements on engine types. Experimenting and finding ways to push systems envelope limits.
  * *Power*
  * *Weapons*
  * *Armor*
  * *Optics / Sensing*

* **Civilian**
  * *Propulsion Systems* New types of propulsion systems - New reactants, Ion, Electrothermal, Nuclear, Diametric? Alcubierre?
  * *Power Systems* New types of power - solar, fission, fusion, tokomak, etc.
  * *Weapons Systems* Larger mass drivers, smaller mass drivers, UV/Microwave/xray beams
  * *Defensive Systems* Reactive Armor systems, ablative armor systems, hybrids
  * *Sensing Systems* Optical sensing, IR, cooling systems (don't give off signatures). Combat spectroscopy - get spectral data from hits on enemy craft.

## Fog of War at Speed of Light

*This is probably not going to be fun.* In Age of Sail, and in Space, information takes very long periods of time to travel. You will be making decisions based on out of date information. Getting that information takes time, and by the time you get it, it is out of date. Can that be fun? Is there a way to have that delay be interesting? In static video games, probably not. In active video games, StarCraft and 4x and the like, it's a hard cutoff from your scouts' view and the Fog of War shows the last seen terrain. This idea would show similar fog of war, but with a faded cutoff based on distance from last observation + communication lag.