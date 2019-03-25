# [ModManager](ModIO.ModManager).GetModProfile

public static void GetModProfile(int modId, Action\<[ModProfile](ModIO.ModProfile)> onSuccess, Action\<[WebRequestError](ModIO.WebRequestError)> onError);

## Parameters

| Name | Description |
| - | - |
| modId | Identifier for the mod profile to get |
| onSuccess | Action to execute if the request succeeds |
| onError | Action to execute if the request returns an error |

## Description

Fetches and caches a Mod Profile (if not already cached).

As with all similar ModManager functions, this checks the cache for the relevant [ModProfile](ModIO.ModProfile) first, and if not found, fetches it from the server and stores it in the cache. As such, there is the potential for the data returned by this function to be obsolete.

See also: [[ModIO.CacheClient.LoadModProfile]], [[ModIO.APIClient.GetMod]]

