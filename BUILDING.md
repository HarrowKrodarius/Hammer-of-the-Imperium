# Development and Validation

## Module Type

The active Hammer of the Imperium distribution is a content-only
RimWorld 1.7 module.

It loads no local C# assemblies. No dotnet build or assembly
deployment is required.

Shared runtime functionality is supplied by GrimWorld Framework,
Core Imperialis and Vanilla Expanded Framework.

## Active Content

- 1.7/Defs: organized XML definitions.
- 1.7/Patches: compatibility patches for other mods.
- 1.7/Mods/Vehicles: Vehicle Framework definitions.
- Common/Textures and Common/Sounds: shared resources.
- Common/Mods/Vehicles: shared vehicle textures and sounds.
- About: module metadata and preview resources.
- loadFolders.xml: active and historical loading configuration.

Both vehicle folders load only when Vehicle Framework is active.

## Inactive Content

- 1.7/Dormant: unsupported optional content retained unchanged
  and not referenced by loadFolders.xml.
- Source/eridanus_trenches: historical trench generator source,
  not built or loaded by the active distribution.
- CustomArmyCreator and WeaponTweakData: original resources
  outside the RimWorld load folders.

Historical version directories are retained unchanged.

## Development Requirements

- Local RimWorld 1.7 installation.
- Harmony.
- Vanilla Expanded Framework.
- Accepted GrimWorld Framework and Core Imperialis distributions.
- Vehicle Framework and Vanilla Expanded Security for optional
  integration testing.
- Git.
- XML editing and validation tools.

## Validation Workflow

Use targeted validation according to the affected functionality.

1. Inspect modified XML definitions and references.
2. Preserve package IDs and existing definition identities.
3. Verify applicable conditional mod and DLC loading.
4. Validate affected assets and patch targets.
5. Run relevant isolated runtime profiles.
6. Perform targeted gameplay and save checks where required.
7. Verify protected distributions and original player data.
8. Commit accepted changes and integrate into staging.

Reuse previously accepted evidence when the changed scope does
not invalidate it.

Documentation-only changes do not require runtime testing.

## Automated Runtime Testing

Use the independent GrimWorld RuntimeTestRunner.

From the runner repository:

    bash run.sh --profile gw005-hammer-original \
        --check startup-only --timeout 900 --preflight

    bash run.sh --profile gw005-hammer-original \
        --check startup-only --timeout 900

The runner and its diagnostic module are development tooling,
not player dependencies or production distribution content.

## Module Versioning

The native modVersion field in About/About.xml records the
independent module release version.

Supported RimWorld versions are declared separately.

Do not introduce enforced exact or minimum GrimWorld module
dependency versions.

Release tags and applicable release documentation should match
the released module version.

## Branching

- main: protected stable baseline.
- staging: accepted development integration.
- feature/*: scoped feature or migration work.
- fix/*: scoped corrections.
- docs/*: independent documentation changes.

Stable main promotion is a separate release decision.

Review and synchronize the relevant Framework collection
documentation after each accepted module update.

## Release Safety

Technical acceptance is not redistribution clearance.

Do not reuse the original Workshop publication identifier.

Preserve original credits and applicable license notices.

Do not include local game assemblies, diagnostic fixtures,
development backups, Source build output or private test saves
in Workshop packages.
