# [ModManager](ModIO.ModManager).GetModProfiles

public static void GetModProfiles(IEnumerable\<int> modIds, Action\<List\<[ModProfile](ModIO.ModProfile)>> onSuccess, Action\<[WebRequestError](ModIO.WebRequestError)> onError);

## Parameters

| Name | Description |
| - | - |
| modIds |  |
| onSuccess |  |
| onError |  |

## Description

Fetches and caches Mod Profiles (if not already cached).

