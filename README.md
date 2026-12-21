# GrimWorld 40,000 - Hammer of the Imperium [Unofficial Continuation]

For the most up-to-date information regarding migration progress, planned features, compatibility fixes, known issues and upcoming development, please consult the [GrimWorld Development Board](https://github.com/users/HarrowKrodarius/projects/2). The development board is the primary source for current development status across the GrimWorld collection.

![GrimWorld Hammer of the Imperium](About/Preview.png)

![RimWorld](https://img.shields.io/badge/RimWorld-1.7-orange)
![Version](https://img.shields.io/badge/Version-1.0.0-blue)
![Status](https://img.shields.io/badge/Status-Active_Development-green)
![Continuation](https://img.shields.io/badge/Continuation-Unofficial-yellow)
![License](https://img.shields.io/badge/License-CC_BY--NC--SA_4.0-lightgrey)

## About

Hammer of the Imperium is the Astra Militarum module of the
GrimWorld 40,000 collection, centred on the Cadian Shock Troops.
It is part of the original "Regiments of Renown" subseries.

This independently maintained unofficial continuation by
Harrow Krodarius preserves and restores the work of the
Original GrimWorld Team for RimWorld 1.7.

## Content

The module contains:

- The Astra Militarum faction, its pawn kinds, traders and
  two scenarios.
- Cadian, Kasrkin, officer, Commissar, Enginseer, Ministorum
  and Sanctioned Psyker apparel, helmets and backpacks.
- Lasguns, hellguns, autoguns, bolters, plasma and melta weapons,
  flamers, launchers and industrial and power melee weapons.
- Heavy bolter, autocannon, lascannon and Tarantula turrets.
- The Earthshaker cannon and its 132mm shells.
- Trenches and trench barricades.
- Militarum weapon and armor workbenches and research projects.
- Optional Vehicle Framework vehicles: Astra Militarum bike,
  Chimera, Leman Russ, Baneblade, Stormhammer, Taurox, Valkyrie
  and Marauder.

The migration preserves the existing content and does not
introduce new gameplay balance changes.

## Development Status

| Property | Status |
| --- | --- |
| Supported RimWorld version | 1.7 |
| Module version | 1.0.0 release candidate |
| Module type | Content-only active distribution |
| Local compilation | Not required |
| Repository organization | Complete |
| Technical migration validation | Passed within documented scope |
| Development integration | Technical validation and remote staging integration complete; release permissions remain under maintainer responsibility |
| Workshop release | [Version 1.0.0](https://steamcommunity.com/sharedfiles/filedetails/?id=3860694537), 2026-12-22 |

Historical RimWorld 1.5 and 1.6 files remain preserved but are
not actively maintained or newly validated game versions.

## Requirements

| Dependency | Requirement |
| --- | --- |
| RimWorld 1.7 | Required |
| Vanilla Expanded Framework | Required |
| GrimWorld Framework | Required |
| Core Imperialis | Required |
| Harmony | Required through Framework |
| Vehicle Framework | Optional integration |
| Vanilla Expanded Security | Optional integration |

Vanilla Expanded Framework, GrimWorld Framework and Core
Imperialis are explicitly declared as module dependencies.

Regiments of Renown and Dead Men depend on this module.

Module release versions are informational and independently
maintained. No exact or minimum GrimWorld dependency version
restrictions are enforced by this module.

Package ID: `Grimworld.AstraMilitarum`

## Installation

Install the maintained GrimWorld repositories inside the
RimWorld Mods directory.

Recommended foundational load order:

1. Harmony.
2. RimWorld and installed official expansions.
3. Vanilla Expanded Framework.
4. Vehicle Framework and Vanilla Expanded Security, if used.
5. GrimWorld Framework.
6. Core Imperialis.
7. Hammer of the Imperium.

Use compatible development or release revisions of the collection.

Do not enable the original and continuation versions of the
same module simultaneously, as they retain the same package ID.

Back up existing saves before changing installed mod versions.

### Steam Workshop

Subscribe to [Hammer of the Imperium on the Steam Workshop](https://steamcommunity.com/sharedfiles/filedetails/?id=3860694537)
and its required items, or get all modules from the
[GrimWorld Unofficial collection](https://steamcommunity.com/sharedfiles/filedetails/?id=3860700249).
See [CHANGELOG.md](CHANGELOG.md) for what is in version 1.0.0.

Questions and feedback are welcome on our [Discord server](https://discord.gg/us55kPb4YE).

## RimWorld 1.7 Migration

### Trenches

The original 1.7 trench definition referenced a Vanilla Expanded
Security component type that no longer exists, which produced a
startup error and disabled the trench terrain effect.

The trench now uses Security's current building extension,
loaded only when Security is active, and its native slow aura
ticks again. The Security effect is guarded so the trench also
loads without Security; only the Security-enabled configuration
was runtime-tested.

### Dormant Content

Two unsupported optional components are retained unchanged in
1.7/Dormant and are not loaded:

- Abhumans integration (Ogryn and Ratling), whose required
  mod has no RimWorld 1.7 release.
- The historical eridanus_trenches trench and siege map
  generator and its assembly. Porting its source to the current
  API is deferred until after the initial release.

### Gameplay Corrections

- The Imperial Guard scenario no longer gives its starting
  chainswords a stuff material they cannot be made from.
- The Cadia MK IV chainsword uses the shared Core Imperialis
  chainsword hit sound.

### Repository Standardization

- Established explicit Framework and Core dependencies.
- Preserved the original module package ID.
- Added native independent module version metadata.
- Removed the original Workshop publication identifier.
- Organized 37 definition XML files by definition type and purpose.
- Relocated 384 shared textures to Common/Textures.
- Moved 187 vehicle textures and one vehicle sound to
  Common/Mods/Vehicles, loaded only with Vehicle Framework.
- Moved the Even More Linkables patch to 1.7/Patches/Compatibility.
- Removed tracked IDE and build output from Source.
- Added UTF-8/LF text rules and a standard .gitignore.
- Preserved historical content and existing optional loading
  conditions.

All relocated XML definitions and assets remain byte-identical.
Existing definition identifiers and texture paths remain unchanged.

## Repository Structure

    Hammer-of-the-Imperium/
    |-- 1.5/
    |-- 1.6/
    |-- 1.7/
    |   |-- Defs/
    |   |   |-- FactionDefs/
    |   |   |-- HediffDefs/
    |   |   |-- PawnKindDefs/
    |   |   |-- ResearchProjectDefs/
    |   |   |-- ScenarioDefs/
    |   |   |-- SoundDefs/
    |   |   |-- ThingCategoryDefs/
    |   |   |-- ThingDefs_Apparel/
    |   |   |-- ThingDefs_Buildings/
    |   |   |-- ThingDefs_Weapons/
    |   |   `-- TraderKindDefs/
    |   |-- Dormant/
    |   |   |-- Abhumans/
    |   |   `-- TrenchGenerator/
    |   |-- Mods/
    |   |   `-- Vehicles/
    |   `-- Patches/
    |       `-- Compatibility/
    |-- About/
    |-- Common/
    |   |-- Mods/
    |   |   `-- Vehicles/
    |   |-- Sounds/
    |   `-- Textures/
    |-- CustomArmyCreator/
    |-- Source/
    |   `-- eridanus_trenches/
    |-- WeaponTweakData/
    |-- loadFolders.xml
    |-- BUILDING.md
    |-- CHANGELOG.md
    |-- LICENSE
    |-- NOTICE.md
    |-- README.md
    `-- ROADMAP.md

CustomArmyCreator holds the original apparel artwork resources.
WeaponTweakData holds the original melee weapon tweak data for
external melee animation mods; it was not part of this migration
validation.

## Validation

### Original Runtime Baseline

The original module failed startup acceptance with one error:
the obsolete Security trench component type could not be found.

Run ID: `401c642fc6fa48efa3926c09f5ef3518` (25 passed, 1 failed).

### Automated Runtime Acceptance

Using the same 13-module profile (Harmony, RimWorld and official
expansions, Vanilla Expanded Framework, Vanilla Expanded Security, Vehicle Framework,
GrimWorld Framework, Core Imperialis and Hammer):

| Validation | Result |
| --- | --- |
| Runtime checks | 30/30 |
| Detected error markers | 0 |
| Native process exit code | 0 |
| Fresh native game log | Collected |
| Protected distributions | Unchanged |
| Original saves and configuration | Unchanged |

Run ID: `f7986def9f364bfa82324c376438cc18`.

### Manual Gameplay and Save Acceptance

A 24-item gameplay and save/reload checklist was completed in
the maintainer's full 365-mod list, including Combat Extended,
Vehicle Framework and Vanilla Expanded Security.

| Test scope | Result |
| --- | --- |
| Faction, scenarios, research and production | Passed |
| Weapons, apparel, turrets and Earthshaker | Passed |
| Trenches, including the Security trench effect | Passed |
| All eight vehicles | Passed |
| Save and reload | Passed |

The two Hammer issues found during the test were corrected and
retested. The lascannon turret value check does not apply under
Combat Extended, which replaces that ammunition.

Manual gameplay observations are tester-reported. Native
Player.log output from the session was collected and reviewed.

Technical acceptance applies only to the tested distributions,
profiles and scenarios.

## Known Limitations

- Saves made with the original 1.6 versions should load. Keep a backup before you switch.
- Lascannons do less damage than intended, because this module replaces the Core Imperialis
  lascannon shot with a weaker one (GW-056). Planned for an update after the release.
- Ogryns, Ratlings and the trench map generator are not active.
- The Even More Linkables patch is untested, because that mod has no RimWorld 1.7 version.
- Most gameplay testing was done with Combat Extended. Without it, the module was only
  started and spot-checked.

Report problems on the [issue page](https://github.com/HarrowKrodarius/Hammer-of-the-Imperium/issues).

## Development

Hammer's active distribution is content-only.

No local C# compilation is required. See [BUILDING.md](BUILDING.md)
for development and validation procedures.

The shared technical functionality belongs in GrimWorld Framework.
Shared Imperial resources and definitions belong in Core Imperialis.

Hammer owns its Astra Militarum apparel, weapons, buildings,
vehicles, faction content and related patches.

See [ROADMAP.md](ROADMAP.md) for the module development scope.

## Credits and Licensing

Full credit for the original content belongs to the Original
GrimWorld Team and its respective contributors.

Original contributor names are preserved in [NOTICE.md](NOTICE.md).

The Original GrimWorld Team publishes its modules under Creative
Commons Attribution-NonCommercial-ShareAlike 4.0 International.

Material covered by that license remains subject to its terms.
Continuation adaptations of that material use the same license
to the extent that the maintainer holds the necessary rights.

See [LICENSE](LICENSE) and [NOTICE.md](NOTICE.md).

This does not establish blanket permission for third-party
assets, historical assemblies or underlying intellectual property.

## AI-Assisted Development

AI-assisted tools are used during development, including code analysis, troubleshooting, implementation assistance, documentation and testing.

All changes remain subject to maintainer review and appropriate validation. The maintainer remains responsible for development decisions and published releases.

AI assistance does not alter the ownership or attribution of original contributions.

## Project Links

- [Original Hammer repository](https://github.com/GrimWorld-40-000/Hammer-of-the-Imperium)
- [Original Workshop publication](https://steamcommunity.com/sharedfiles/filedetails/?id=3015391450)
- [Hammer continuation](https://github.com/HarrowKrodarius/Hammer-of-the-Imperium)
- [Migration task GW-005](https://github.com/HarrowKrodarius/Hammer-of-the-Imperium/issues/1)
- [GrimWorld Framework](https://github.com/HarrowKrodarius/GrimWorld-Framework)
- [Core Imperialis](https://github.com/HarrowKrodarius/Core-Imperialis)
- [Development Board](https://github.com/users/HarrowKrodarius/projects/2)
- [Collection roadmap](https://github.com/HarrowKrodarius/GrimWorld-Framework/blob/staging/ROADMAP.md)
- [Collection compatibility](https://github.com/HarrowKrodarius/GrimWorld-Framework/blob/staging/COMPATIBILITY.md)

## Disclaimer

This non-commercial community continuation is unofficial
and is not affiliated with, sponsored by or endorsed by the
Original GrimWorld Team, Ludeon Studios or Games Workshop.

Warhammer 40,000 and associated intellectual property belong
to their respective rights holders.

Public distribution remains subject to applicable permissions.

---

**Preserve. Restore. Modernize. Expand.**

*Unofficially continued by Harrow Krodarius.*
