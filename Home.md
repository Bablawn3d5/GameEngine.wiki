Welcome to the GameEngine wiki!

We're just going to use this to give out a public facing roadmap for features.

We'll update this to be our docs & catchup manual, but for now its easier to explain everything by hand. Hopefully its all intuitive enough to catch on by looking.

## Roadmap for v0.1.x

- [x] CMake Builds for Major Platforms
 - [x] Windows (Native)
 - [x] Linux
 - [x] MacOSX (Well, just clang.. but in theroy should extend to Mac).
- [ ] JSON Loading
 - [x] Components Serialize-able to Json::Value
 - [x] Keybinds loadable from file
 - [x] Entitys loadable from Json::Value format
 - [ ] On-the-fly Component Updates
- [ ] Barebones "Physics"
 - [x] Allow for Physics Based Movement
 - [ ] Collision detection
- [ ] Barebones "Room" Loading
- [ ] Barebones "Floor" Loading
 - [ ] Barebones "View"/"Camera"
  - [ ] Camera zooms to player's active room
 - [ ] Rooms are interconnected by doors
 - [ ] Exit point from floor to new floor (triggering load)
- [ ] Barebones AI 
 - [ ] Basic PathFinding
 - [ ] Basic ActionState
 - [ ] Basic Decision/State Trees
- [ ] GameState handling
 - [ ] 'Loading' State
 - [ ] 'In-Game' State
 - [ ] 'In-Menu' State
 - [ ] Arbitrary system state (? May get cut)
- [x] Basic Input Handling
- [ ] Basic Particles