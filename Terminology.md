The terminology used within `GameParams.data` differs from that used in-game. They translate as follows:

|In game|In file|Description|
|-------|-------|-----------|
|Module|Upgrade|An improvement of a ship's component that can be researched for XP and bought for credits. Wargaming's naming scheme within the game data file is inconsistent here, in that module progressions are defined under `ShipUpgradeInfo`.|
|Upgrade|Modernization|An improvement of a ship that can be bought for credits. Some of them are mutually exclusive, as there are only a limited number of slots. Their number depends on the ship's tier.|
|Consumable|Ability|Can be equipped to give the ship a special power for a limited number of times in battle.|
|Commander|Crew|Commanders can be trained with skills to give the ship special powers.|