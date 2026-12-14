**Warzone 2100 Mod: More Fortress**

Adds 13 new Fortress defenses, 1 large wall, 1 ATGM emplacement, and 1 new tank weapon to skirmish and multiplayer.

## Installation

1. Copy this folder (or its `.wz` pack) into your Warzone 2100 mods folder:
   `mods/<version>/multiplay`
2. Enable the mod when hosting a multiplay or skirmish game.

## New structures

All fortresses join onto walls and come with their own gun. Most are 2x2;
the 3x3 Cannon Fortress is the exception. The Large Wall is a gunless 2x2 block.

MRT = Minimum Research Time from `research_time.py` (clean No Bases start,
1 fully-moduled lab, power cost ignored). Blocks below ordered by ascending MRT.

Mini-Rocket Pod Fortress:

![Mini-Rocket Pod Fortress](Pictures/X-Super-MiniPod.png)

- List of Required Researches:
  - Mini-Rocket Pod (`R-Wpn-Rocket05-MiniPod`)
  - Improved Hardcrete Mk3 (`R-Defense-WallUpgrade03`)
  - HE Rockets Mk3 (`R-Wpn-Rocket-Damage03`)
  - Stabilized Rockets (`R-Wpn-Rocket-Accuracy01`)
- MRT: 10:39
- Build Power: 750
- Build Points: 650
- Weapon:
- Name: Mini-Rocket-Pod
- Range: 5-10 tiles
- ROF: 200/min
- Damage: 45 (150/s)
- Damage Type: Kinetic
- Damage Mod: Anti-Tank
- Splash: no
- Radius Damage: No
- Burn: no
- Burn Damage: No
- Note: Becomes redundant once the stock Heavy Rocket Bastion is researched

ATGM Emplacement:

![ATGM Emplacement](Pictures/Emplacement-ATGM.png)

- List of Required Researches:
  - Anti-Tank Guided Missile Launcher (`R-Wpn-Rocket-ATGM`)
- MRT: 13:22
- Build Power: 250
- Build Points: 400
- Weapon:
- Name: ATGM
- Range: 4-30 tiles
- ROF: 11/min
- Damage: 105 (19.2/s)
- Salvo: 4 Rounds
- Salvo Damage: 420
- Damage Type: Kinetic
- Damage Mod: Anti-Tank
- Splash: no
- Radius Damage: No
- Burn: no
- Burn Damage: No

Flamer Fortress:

![Flamer Fortress](Pictures/X-Super-Flame.png)

- List of Required Researches:
  - Heavy Flamer - Inferno (`R-Wpn-Flame2`)
  - Improved Hardcrete Mk3 (`R-Defense-WallUpgrade03`)
- MRT: 14:39
- Build Power: 750
- Build Points: 650
- Weapon:
- Name: FlamerFortress
- Range: 4-10 tiles
- ROF: 40/min
- Damage: 55 (36.7/s)
- Damage Type: Heat
- Damage Mod: Flamer
- Splash: 2 tiles
- Radius Damage: 40 damage / 2 Tiles
- Burn: 2 tiles for 5 seconds
- Burn Damage: 20 damage

Assault Gun Fortress:

![Assault Gun Fortress](Pictures/X-Super-AG.png)

- List of Required Researches:
  - Assault Gun (`R-Wpn-MG4`)
  - Improved Hardcrete Mk3 (`R-Defense-WallUpgrade03`)
- MRT: 15:29
- Build Power: 750
- Build Points: 650
- Weapon:
- Name: Assault Gun Fortress
- Range: 8-11 tiles
- ROF: 600/min
- Damage: 35 (350/s)
- Damage Type: Kinetic
- Damage Mod: Anti-Personnel
- Splash: no
- Radius Damage: No
- Burn: no
- Burn Damage: No

Large Wall:

![Large Wall](Pictures/X-Large-Wall.png)

- List of Required Researches:
  - Supercrete Mk2 (`R-Defense-WallUpgrade05`)
- MRT: 18:54
- Build Power: 100
- Build Points: 500
- Weapon: none (gunless wall block)

Mortar Fortress:

![Mortar Fortress](Pictures/X-Super-Mortar.png)

- List of Required Researches:
  - Supercrete Mk2 (`R-Defense-WallUpgrade05`)
  - HEAP Mortar Shells (`R-Wpn-Mortar-Damage04`)
  - Target Acquisition Mortar Shells (`R-Wpn-Mortar-Acc03`)
- MRT: 20:38
- Build Power: 1000
- Build Points: 650
- Weapon:
- Name: Mortar Fortress
- Range: 11-22 tiles
- ROF: 20/min
- Damage: 200 (66.7/s)
- Damage Type: Kinetic
- Damage Mod: Artillery Round
- Splash: 4 tiles
- Radius Damage: 100 damage / 4 Tiles
- Burn: no
- Burn Damage: No
- Note: Radar-Assisted Mortar Targeting (`R-Wpn-Mortar-Acc04`) adds another 10% accuracy after Target Acquisition shells

Large Sunburst Array Fortress:

![Large Sunburst Array Fortress](Pictures/X-Super-Sunburst.png)

- List of Required Researches:
  - Sunburst AA Rocket Array (`R-Wpn-Sunburst`)
  - Supercrete Mk2 (`R-Defense-WallUpgrade05`)
- MRT: 20:38
- Build Power: 1000
- Build Points: 1750
- Weapon:
- Name: Large Sunburst Array
- Range: 11-20 tiles
- ROF: 171/min
- Damage: 138 (393.3/s)
- Salvo: 36 Rounds
- Salvo Damage: 4968
- Damage Type: Kinetic
- Damage Mod: Anti-Tank
- Splash: 1.5 tiles
- Radius Damage: 50 damage / 1.5 Tiles
- Burn: no
- Burn Damage: No
- Note: triple-size turret, stock rockets at double speed



AA Flak Fortress:

![AA Flak Fortress](Pictures/X-Super-AA.png)

- List of Required Researches:
  - AA Tornado Flak Cannon (`R-Wpn-AAGun02`)
  - Supercrete Mk2 (`R-Defense-WallUpgrade05`)
- MRT: 25:03
- Build Power: 750
- Build Points: 1500
- Weapon:
- Name: AA Flak Fortress
- Range: 11-20 tiles
- ROF: 43/min
- Damage: 250 (179.2/s)
- Salvo: 4 Rounds
- Salvo Damage: 1000
- Damage Type: Kinetic
- Damage Mod: Anti-Tank
- Splash: 5 tiles
- Radius Damage: 180 damage / 5 Tiles
- Burn: no
- Burn Damage: No

Plasma Cannon Fortress:

![Plasma Cannon Fortress](Pictures/X-Super-Plasma.png)

- List of Required Researches:
  - Plasma Cannon (`R-Wpn-PlasmaCannon`)
  - Plasmite Flamer (`R-Wpn-Plasmite-Flamer`)
  - Supercrete Mk2 (`R-Defense-WallUpgrade05`)
- MRT: 28:59
- Build Power: 1750
- Build Points: 2500
- Weapon:
- Name: Plasma Cannon Fortress
- Range: 10-15 tiles
- ROF: 4.8/min
- Damage: 650 (52.0/s)
- Damage Type: Heat
- Damage Mod: All-Rounder
- Splash: 5 tiles
- Radius Damage: 400 damage / 5 Tiles
- Burn: 3 tiles for 5 seconds
- Burn Damage: 125 damage
- Note: Makes the Flamer Fortress (`X-Super-Flame`) redundant once researched

Laser Fortress:

![Laser Fortress](Pictures/X-Super-Laser.png)

- List of Required Researches:
  - Pulse Laser (`R-Wpn-Laser02`)
  - Supercrete Mk2 (`R-Defense-WallUpgrade05`)
- MRT: 35:03
- Build Power: 1250
- Build Points: 2000
- Weapon:
- Name: Laser Fortress
- Range: 11.7-24 tiles
- ROF: 112/min
- Damage: 380 (709.3/s)
- Salvo: 15 Rounds
- Salvo Damage: 5700
- Damage Type: Heat
- Damage Mod: Anti-Personnel
- Splash: no
- Radius Damage: No
- Burn: no
- Burn Damage: No
- Note: Makes the Assault Gun Fortress (`X-Super-AG`) redundant once researched

Wide-Spectrum Sensor Fortress:

![Wide-Spectrum Sensor Fortress](Pictures/X-Super-WideSpec.png)

- List of Required Researches:
  - Wide Spectrum Sensor (`R-Sys-Sensor-WS`)
  - Wide Spectrum Sensor Tower (`R-Sys-Sensor-WSTower`)
  - Plascrete Mk2 (`R-Defense-WallUpgrade08`)
- MRT: 39:11
- Build Power: 2000
- Build Points: 4000
- Weapon: none (unarmed sensor, limited to 3 per player)

M1299 Howitzer Fortress:

![M1299 Howitzer Fortress](Pictures/X-Super-Howitzer.png)

- List of Required Researches:
  - HEAP Howitzer Shells (`R-Wpn-Howitzer-Damage04`)
  - Plascrete Mk2 (`R-Defense-WallUpgrade08`)
- MRT: 39:11
- Build Power: 1800
- Build Points: 2000
- Weapon:
- Name: M1299 Howitzer
- Range: 30-80 tiles
- ROF: 2.4/min
- Damage: 1400 (56/s)
- Damage Type: Kinetic
- Damage Mod: Artillery Round
- Splash: 4 tiles
- Radius Damage: 1400 damage / 4 Tiles
- Burn: 4 tiles for 2.5 seconds
- Burn Damage: 1 damage
- Note: Makes the Mortar Fortress (`X-Super-Mortar`) redundant once researched

Nexus Link Fortress:

![Nexus Link Fortress](Pictures/X-Super-Nexus.png)

- List of Required Researches:
  - Nexus Link Turret (`R-Sys-SpyTurret`)
  - Plascrete Mk2 (`R-Defense-WallUpgrade08`)
- MRT: 39:11
- Build Power: 5000
- Build Points: 4000
- Weapon:
- Name: Nexus Link Fortress
- Range: 17.5 tiles
- ROF: 600/min
- Damage: 20 (200/s)
- Damage Type: Heat
- Damage Mod: Anti-Personnel
- Splash: no
- Radius Damage: No
- Burn: no
- Burn Damage: No
- Limit: 2 per player (`userLimits`)

3x3 Cannon Fortress (concept test):

![3x3 Cannon Fortress](Pictures/X-Super-Cannon3x.png)

- List of Required Researches:
  - Plascrete Mk2 (`R-Defense-WallUpgrade08`)
  - HVAPFSDS Cannon Rounds Mk2 (`R-Wpn-Cannon-Damage08`)
  - Cannon Autoloader Mk3 (`R-Wpn-Cannon-ROF03`)
- MRT: 39:42
- Build Power: 5000
- Build Points: 4000
- Weapon:
- Name: 3x3 Cannon Fortress
- Range: 2-22 tiles
- ROF: 12.5/min
- Damage: 750 (156.2/s)
- Damage Type: Kinetic
- Damage Mod: All-Rounder
- Splash: 5 tiles
- Radius Damage: 520 damage / 5 Tiles
- Burn: 5 tiles for 3 seconds
- Burn Damage: 1 damage
- Note: Makes the stock Cannon Fortress (`X-Super-Cannon`) redundant once researched

Super RIM-116 AA Fortress:

![Super RIM-116 AA Fortress](Pictures/X-Super-RIM116.png)

- List of Required Researches:
  - Avenger SAM (`R-Wpn-Missile-LtSAM`)
  - Supercrete Mk2 (`R-Defense-WallUpgrade05`)
  - Target Prediction Missiles (`R-Wpn-Missile-Accuracy01`)
  - Advanced Missile Allocation System (`R-Wpn-Missile-ROF01`)
  - Sensor Upgrade Mk3 (`R-Sys-Sensor-Upgrade03`)
- MRT: 42:16
- Build Power: 2250
- Build Points: 2000
- Weapon:
- Name: RIM-116 AA Missile
- Range: 5-32 tiles
- ROF: 78.3/min
- Damage: 550 (717.4/s)
- Salvo: 30 Rounds
- Salvo Damage: 16500
- Damage Type: Kinetic
- Damage Mod: Anti-Tank
- Splash: 0.5 tiles
- Radius Damage: 100 damage / 0.5 Tiles
- Burn: no
- Burn Damage: No
- Note: Makes the Large Sunburst Array Fortress (`X-Super-Sunburst`) redundant once researched

ATGM-ER Fortress:

- List of Required Researches:
  - Anti-Tank Guided Missile (ATGM) (`R-Wpn-Rocket-ATGM`)
  - Supercrete Mk2 (`R-Defense-WallUpgrade05`)
  - Scourge Missile (`R-Wpn-Missile2A-T`)
  - Target Prediction Missiles (`R-Wpn-Missile-Accuracy01`)
  - Sensor Upgrade Mk3 (`R-Sys-Sensor-Upgrade03`)
- MRT: 42:16
- Build Power: 1250
- Build Points: 2000
- Weapon:
- Name: ATGM-ER
- Range: 4-64 tiles
- ROF: 44.4/min
- Damage: 250 (185.2/s)
- Salvo: 12 Rounds
- Salvo Damage: 3000
- Damage Type: Kinetic
- Damage Mod: Anti-Tank
- Splash: no
- Radius Damage: No
- Burn: no
- Burn Damage: No
- Note: Makes the stock Heavy Rocket Bastion (`X-Super-Rocket`) and the Mini-Rocket Pod Fortress (`X-Super-MiniPod`) redundant once researched

## Research upgrades

Ultra-High Performance Concrete, Carbon-Fibre Reinforced Concrete and
Self-Healing Nano-Concrete:
- Three final wall upgrades, researched in order after "Plasteel Mk3"
  (`R-Defense-WallUpgrade12`), each adding 100% hit points to every wall,
  bunker and fortress on top of the twelve base wall tiers
- Together they add 300%, turning a Laser or RIM-116 Fortress from 3200
  hit points into 24320, and the M1299 Howitzer Fortress from 4000 into
  30400
- Brutally expensive: 65535 research points and 4500 research power each,
  the most expensive research in the game, for 196605 research points and
  13500 research power to get all three
- They add hit points only, so armour still comes from the Plasteel tiers

## New weapon

Anti-Tank Guided Missile Launcher:
- A designable turret for your own tank designs
- List of Required Researches:
  - Lancer AT Rocket (`R-Wpn-Rocket01-LtAT`)
- Build Power: 250
- Build Points: 1500
- Weapon:
- Name: ATGM
- Range: 4-30 tiles
- ROF: 11/min
- Damage: 105 (19.2/s)
- Salvo: 4 Rounds
- Salvo Damage: 420
- Damage Type: Kinetic
- Damage Mod: Anti-Tank
- Splash: no
- Radius Damage: No
- Burn: no
- Burn Damage: No
- MRT: 12:34
