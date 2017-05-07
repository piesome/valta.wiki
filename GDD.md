# Valta

## Setting

* Naturally occuring magical creatures that can be recruited, enslaved or slain for resources/bonuses
* Magic has replaced conventional industrial means of energy production
* Game takes place on a world that was built by a more advanced unknown civilization and then left on its own
* The games factions are creatures who evolved on their own on the magic-saturated world
* These factions have access to magic, energy the can generate on their own and imbue into objects to alter their properties or for storage
* Research partly consists of learning things from the past civilization

## Game mechanics

### Factions / Races / Leaders

### Win conditions

* White flag: Have other players surrender
* War: Eliminate all other players by destroying their cities
* Magic/research: Summon a cthulhu-like and manage to convince it of your superiority
* Economy: Control x% of all resources/land/thing

### Cities

* Production queue for units and buildings
* Producing units might cost food or mana
* Producing buildings costs building materials

### Resources

* Gold
    * Trade
    * Encouraging innovation™
    * Building and unit maintenance
* Food
    * Unit production
    * Unit and population maintenance
* Building materials
    * Building production
    * Building maintenance
* Mana
    * Unit summoning
    * Accelerated thinking™ for research
    * Get yours fresh from a manapool® today

### Tech tree

Larger multi-branch tree. Each branch represents some victory codnition or tech type.

### Environment

* Consists of hexagonal segments
* There are multiple terrain types with different characteristics and limitations

### Units

* Civilian units
* Combat units, can be combined to form stronger units
* A civilian unit and a combat unit can be on the same terrain segment
* Hero units?

### Combat

* Status effects
    * for example an enchanted weapon might cause burn with a x% chance
* Melee / close quarters combat between two terrain segments that are next to each other
* Siege attacks from one or two terrain segments away

## Technical details

* Common
    * TypeScript on the client and server
    * Shared core game code between client and server
    * Offline singleplayer with AI where client calculates everything
    * For multiplayer the server calculates the results of the players/AI moves, clients just provide wanted actions
    * Communication through websockets or related technology
    * Client sends rpc calls
    * Hex coordinates: http://www.redblobgames.com/grids/hexagons/#coordinates-axial

* Client
    * UI (toolbars, menus, popups) with react/angular/other
    * Map rendering with canvas/webgl (tbd)
    * Two UI modes
        * Simplified mode for phones
            * Hides some information behing some sort of menus
            * Main focus is on being able to move units easily
        * Poweruser mode for computers
            * Infobar that provides a good overview of the status of the game

* Server
    * Able to serialize and deserialize game state for non-in-memory storage

