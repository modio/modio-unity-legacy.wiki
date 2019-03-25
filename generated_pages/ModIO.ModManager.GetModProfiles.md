# [ModManager](ModIO.ModManager).GetModProfiles

public static void GetModProfiles(IEnumerable\<int> modIds, Action\<List\<[ModProfile](ModIO.ModProfile)>> onSuccess, Action\<[WebRequestError](ModIO.WebRequestError)> onError);

## Parameters

| Name | Description |
| - | - |
| modIds | Identifiers for the mod profiles to get |
| onSuccess | Action to execute if the request succeeds |
| onError | Action to execute if the request returns an error |

## Description

Fetches and caches Mod Profiles (if not already cached).

As with all similar ModManager functions, this checks the cache for the relevant [ModProfiles](ModIO.ModProfile) first, and for any that aren't found, fetches the profiles from the server and stores them in the cache. As such, there is the potential for the data returned by this function to be obsolete.

See also: [[ModIO.CacheClient.IterateModProfiles]], [[ModIO.APIClient.GetAllMods]]

