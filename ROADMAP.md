# Hammer of the Imperium Development Roadmap

The collection-wide development plan is maintained in
[GrimWorld Framework](https://github.com/HarrowKrodarius/GrimWorld-Framework/blob/main/ROADMAP.md).

The authoritative live task tracker is the
[GrimWorld Development Board](https://github.com/users/HarrowKrodarius/projects/2).

## Phase 01 - Restoration (complete)

Task: GW-005.

Completed within the documented technical scope:

- Original runtime baseline investigation.
- Dependency and metadata standardization.
- Trench behavior restoration for RimWorld 1.7.
- Dormant retention of Abhumans integration and the historical
  trench map generator.
- Definition and resource organization, including shared
  vehicle assets.
- Source repository cleanup and text and ignore rules.
- Native independent module version metadata.
- Automated startup runtime acceptance.
- Gameplay and save/reload testing in a full mod list.

## Compatibility Notes

The collection-wide compatibility checks before the release are
complete, with documented limitations; see
[README.md](README.md) and the central roadmap. Topics noted
during the restoration of Hammer of the Imperium:

- Gameplay without Combat Extended and without Vanilla
  Expanded Security.
- Combat Extended vehicle patches for GrimWorld vehicles.
- Duplicate lascannon shot and backpack layer definitions
  shared with Core Imperialis.
- Even More Linkables integration.
- Interaction with the dependent Regiments of Renown and
  Dead Men modules after their migrations.
- Other applicable official DLC functionality.

## Phase 02 - Initial Workshop Release (complete)

Version 1.0.0 was released on 2026-12-22:
[Steam Workshop page](https://steamcommunity.com/sharedfiles/filedetails/?id=3860694537),
part of the [GrimWorld Unofficial collection](https://steamcommunity.com/sharedfiles/filedetails/?id=3860700249).

The original Workshop publication identifier must not be reused.

## Post-Release Development

Potential future work includes:

- Porting the historical trench and siege map generator to the
  current RimWorld API ([GW-062](https://github.com/HarrowKrodarius/Hammer-of-the-Imperium/issues/2)).
- Restoring Abhumans integration if a RimWorld 1.7 release
  becomes available.
- Further compatibility improvements.
- Additional Astra Militarum content where suitable artwork and
  development capacity are available.

The order of new work across the collection is in the
[central roadmap](https://github.com/HarrowKrodarius/GrimWorld-Framework/blob/main/ROADMAP.md#current-order-of-work).

All future development remains subject to the central roadmap,
technical feasibility and applicable permissions.
