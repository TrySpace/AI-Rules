# Game Dev Tools
Specialized game development flow tools for agents. minimal UI, purely based on iterative game development and testing.
To streamline iteration and testing of assets, gameplay loops, mechanics etc.
Still accessible and conductable by the user, but through layers of abstraction to take away cognitive load and provide access to actionable results.

## Skeletons
Game loops, mechanics and rendering should be separately kept threads of information; or at least separable wholes that can be run individually; an abstracted game loop can be simplified in a high-level flow chart with different granularities; game mechanics should be isolated and tested in specialized enviroment and be portable to be applied to different enviroments or playable characters etc.
Ideally all the latter being posisble to test without a specific engine in mind perse but should be mostly algebraic conceptualizations; which would then be flexibly applicable. This would allow for easier switching between different engines, or even building the exact same core game to completely different enginges; when we keep all game logic and individual assets separate from implementation.
This would basically fall under the terminogloy of requirements; separated from implementation.
This is not to say that everything should always be exactly separated, but it is prefered since the separation also provides possible benefits like less overhead, separation of concerns, portability, testability.

## Loops
Create simplified diagrams of gameplay loops to simulate different mechanics without having to run entire game engine. The data should be readily translateable/transferrable to the actual game engine so that the user can test certain versions in real-time. And vice-versa: a recorded play by the user can be loaded into a simulation to assist in debugging certain aspects.
So in other words the simulations can run in fake-time; in faster-time.

## Mechanics
Providing mechanics descriptions in detailed language can generate algebraic formulas (i.e. floaty physics would describe a lunar gravity in psysics formulas) and orderly lists of simplified concepts that govern the mechanics.

### Mechanics Example
Make abstraction of city-block simulation by having a number and 3d location for each NPC instead of having to load a whole city and NPC models and moving them in a 3d-engine, we can just simulate a simplified version.

