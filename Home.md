This wiki contains information on World of Warship data structures and on third-party tools to work with them. Most of the information in here is reverse engineered by looking at a bunch of their files and trying to fathom how they go together.

# Where to get current game data

A (pretty much) up-to-date GameParams.data can be gotten from [the WoWs-ShipBuilder project's github page](https://github.com/WoWs-Builder-Team/WoWs-ShipBuilder). It can be converted to JSON using the python scripts from the [WoWS Fitting Tool github page](https://github.com/EdibleBug/WoWS-GameParams):
```
python3 OneFileToRuleThemAll.py
python3 OneFileToSplitThemAll.py
```