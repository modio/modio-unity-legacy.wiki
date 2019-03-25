# [ModManager](ModIO.ModManager).TryUninstallAllModVersions

public static bool TryUninstallAllModVersions(int modId);

## Parameters

| Name | Description |
| - | - |
| modId | Mod identifier of the mod to uninstall |

## Returns

**bool**: **TRUE** indicates that all of the detected versions of the mod installation were successfully removed.

## Description

Removes all versions of a mod from the installs folder.

See also: [[ModIO.ModManager.TryInstallMod]], [[ModIO.ModManager.GetModInstallDirectory]]

