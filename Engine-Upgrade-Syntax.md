# Engine Upgrade Syntax ([BACK](https://github.com/hemeac/kiwiTechTree/wiki/Configuration-Syntax)) ([HOME](https://github.com/hemeac/kiwiTechTree/wiki/))

## Aerospike Engines (Liquid Fuel)
```
@PART[toroidalAerospike]:FOR[KiwiTechTree] // T-1 Toroidal Aerospike "Dart" Liquid Fuel Engine
{
	@TechRequired = experimentalPropulsion
	//@entryCost = 1950
	//@cost = 250
	engineUpgradeType = aerospikeLFO
	engineNumber = 1
	engineNumberUpgrade = 2
	engineName = Dart
	engineNameUpgrade = Dash
	enginePartUpgradeName = dartUpgrade
}
```
```
PARTUPGRADE
{
	name = dartUpgrade
	partIcon = toroidalAerospike
	techRequired = exoticPropulsion
	entryCost = 1
	cost = 0 // for display only; all parts implementing this will need a PartStatsUpgradeModule with cost = this.
	title = Filler
	basicInfo = 20% Increased Thrust, 10% Increased Specific Impulse.
	manufacturer = Kiwi Imagineers
	description = Filler
}
@PARTUPGRADE[dartUpgrade]:FOR[zKiwiTechTree]
{
	@entryCost = #$@PART[toroidalAerospike]/entryCost$
	@entryCost *= #$@KIWI_ENGINE_MULTIPLIERS/KEROLOX/UPGRADE_ENTRYCOST_MULTIPLIER$
	@title = #$@PART[toroidalAerospike]/title$ Upgrade
	@description = #Our imagineers dreamt about making the $@PART[toroidalAerospike]/engineName$ 20% thrustier and 10% efficientier and have "made it so".
}
@PART[toroidalAerospike]:AFTER[zzKiwiTechTree]
{
	@description = #$description$ \n\n<color=#ff0000>This engine has an upgrade in $@PARTUPGRADE[dartUpgrade]/techRequired$!</color> 
}
```