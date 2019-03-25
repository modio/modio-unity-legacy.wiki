# [ModManager](ModIO.ModManager).GetModLogo

public static void GetModLogo(int modId, [LogoImageLocator](ModIO.LogoImageLocator) logoLocator, [LogoSize](ModIO.LogoSize) size, Action\<Texture2D> onSuccess, Action\<[WebRequestError](ModIO.WebRequestError)> onError);

## Parameters

| Name | Description |
| - | - |
| modId | Mod identifier for the logo |
| logoLocator | Server data for the logo |
| size | Size of image to fetch |
| onSuccess | Action to execute if the request succeeds |
| onError | Action to execute if the request returns an error |

## Description

Fetches and caches a Mod Logo (if not already cached).

As with all similar ModManager functions, this checks the cache for the mod logo first, and if not found, fetches it from the server and stores it in the cache. As such, there is the potential for the data returned by this function to be obsolete.

See also: [[ModIO.DownloadClient.DownloadModLogo]], [[ModIO.CacheClient.LoadModLogo]]

