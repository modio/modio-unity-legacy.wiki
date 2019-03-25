# [ModManager](ModIO.ModManager).GetInstalledModVersions

public static List\<[ModfileIdPair](ModIO.ModfileIdPair)> GetInstalledModVersions(bool excludeDisabledMods);

## Parameters

| Name | Description |
| - | - |
| excludeDisabledMods | Passing TRUE causes this function to omit any disabled mods in the returned collection |

## Returns

**List\<[ModfileIdPair](ModIO.ModfileIdPair)>**: A collection containing the a [ModfileIdPair](ModIO.ModfileIdPair) for each installed mod version.

## Description

Returns all of the mod version info of installed mods.

See also: [[ModIO.ModManager.GetInstalledModDirectories]], [[ModIO.ModManager.IterateInstalledMods]]

