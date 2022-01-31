# General

Ships are large data structures within `GameParams.data`. While they have some intrinsic properties, much of their data is actually stored in substructures, which for the purposes of this project will be called _Components_. A ship can have the following components:

- Hull
- Artillery (main battery) 
- ATBAs (secondary battery)
- Torpedoes
- Air defense (AA guns)
- Air support (bombing strikes, including ASW depthcharge strikes)
- Air armament (catapult-launched organic air support: fighters and spotter planes)
- Fire control
- Engine

These follow a naming convention: For the hull, the word '_Hull' is prefixed by a capital letter that increments for each researchable hull (the stock hull is A). All other components are prefixed by a series of capital letters and a number. The number increments for each researchable upgrade, the letters seem to denote on which hulls this upgrade is valid.

**Note**: There are some ships which do not follow this convention, especially older aircraft carriers. In them, the airplanes are actually called by their reference name (e.g. the torpedo bombers in PASA010_Ranger_1944 are called PAUB002_Grumman_TBF). It _appears_ that these are legacy files, possibly left over from before the CV rework, because there are also files for these ships that do follow the naming convention laid out above (e.g. in PASA106_Ranger, the torpedo bombers are called AB1_TorpedoBomber and AB2_TorpedoBomber, respectively).


# Module research progression

The research progression for the ship is contained in `ShipUpgradeInfo`. It contains a series of arbitrarily-named children whose data establishes a series of research paths that are linked together by the `prev` property and define the ship's configuration in their `components` field. A module might change more than one component: For example, a hull module often also changes the AA armament. 

The children mentioned above have the following properties:
|Property name|Type|Description|
|-------------|----|-----------|
|canBuy|boolean|Presumably, whether this upgrade is presented to the player or not. It might be a way to switch modules off without having to actually remove them from the game files.|
|components|object|A set of key-value pairs where the key is the component being changed and the value is an array containing the names of the component definitions within the ship (e.g. `engine: [AB2_Engine]`). Most ships are pretty straightforward in this regard in that the array contains only one item. In those ships where this array contains several items, it denotes the component definitions the ship can have with this module equipped. There must then be some other module that will narrow this down.|
|disabledAbilities|array|An array of abilities (consumables) that the ship theoretically has, but that are unavailable with this module. (For example, Defensive AA Fire only becomes available on Fletcher on the top hull.)|
|nextShips|array|An array of the ships that become unlocked after researching this module.|
|prev|string|The name of the module definition that is required for this one to become available. `""` if none are required - means this module is part of the stock configuration.|
|ucType|string|Seems to always be the name of the primarily affected component prefixed with an underscore.|

The arrays contained under an module's `components` signify the possible configurations the ship can take with this module equipped. When the array contains just one item, the semantics of this are simple: There is only one possible configuration for this component, equipping the module directly "sets" that component. When there are several, module from the other lines must be consulted as well to narrow this down to just one. This is done by intersecting their arrays. Generally speaking, with any combination of modules that contains one module from each path, the component must be unambiguous. 
Because this assumption is fundamental to the code in this project, it is checked at app startup with `assertModulesAreUnambiguous`.