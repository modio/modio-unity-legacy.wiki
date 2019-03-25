# [ModManager](ModIO.ModManager).GetModGalleryImage

public static void GetModGalleryImage(int modId, [GalleryImageLocator](ModIO.GalleryImageLocator) imageLocator, [ModGalleryImageSize](ModIO.ModGalleryImageSize) size, Action\<Texture2D> onSuccess, Action\<[WebRequestError](ModIO.WebRequestError)> onError);

## Parameters

| Name | Description |
| - | - |
| modId | Mod identifier for the gallery image |
| imageLocator | Server data for the gallery image |
| size | Size of image to fetch |
| onSuccess | Action to execute if the request succeeds |
| onError | Action to execute if the request returns an error |

## Description

Fetches and caches a Mod Gallery Image (if not already cached).

As with all similar ModManager functions, this checks the cache for the mod gallery image first, and if not found, fetches it from the server and stores it in the cache. As such, there is the potential for the data returned by this function to be obsolete.

See also: [[ModIO.DownloadClient.DownloadModGalleryImage]], [[ModIO.CacheClient.LoadModGalleryImage]]

