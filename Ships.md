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

