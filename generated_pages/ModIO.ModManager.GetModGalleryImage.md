# [ModManager](ModIO.ModManager).GetModGalleryImage

public static void GetModGalleryImage(int modId, [GalleryImageLocator](ModIO.GalleryImageLocator) imageLocator, [ModGalleryImageSize](ModIO.ModGalleryImageSize) size, Action\<Texture2D> onSuccess, Action\<[WebRequestError](ModIO.WebRequestError)> onError);

## Parameters

| Name | Description |
| - | - |
| modId |  |
| imageLocator |  |
| size |  |
| onSuccess |  |
| onError |  |

## Description

Fetches and caches a Mod Gallery Image (if not already cached).

