# [ModManager](ModIO.ModManager).GetModStatistics

public static void GetModStatistics(int modId, Action\<[ModStatistics](ModIO.ModStatistics)> onSuccess, Action\<[WebRequestError](ModIO.WebRequestError)> onError);

## Parameters

| Name | Description |
| - | - |
| modId | Mod identifier for the mod statistics |
| onSuccess | Action to execute if the request succeeds |
| onError | Action to execute if the request returns an error |

## Description

Fetches and caches a Mod's Statistics (if not already cached or if expired).

As with all similar ModManager functions, this checks the cache for the [Modfile](ModIO.Modfile), and if not found, fetches it from the server and stores it in the cache. Unlike most other similar ModManager functions, this endpoint will not return obsolete data as [ModStatistics](ModIO.ModStatistics) objects contain an [expiration date](ModIO.ModStatistics.dateExpires) and will be re-fetched if expired.

See also: [[ModIO.APIClient.GetModStats]], [[ModIO.CacheClient.LoadModStatistics]]

