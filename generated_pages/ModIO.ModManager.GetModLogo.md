# [ModManager](ModIO.ModManager).GetModLogo

public static void GetModLogo(int modId, [LogoImageLocator](ModIO.LogoImageLocator) logoLocator, [LogoSize](ModIO.LogoSize) size, Action\<Texture2D> onSuccess, Action\<[WebRequestError](ModIO.WebRequestError)> onError);

## Parameters

| Name | Description |
| - | - |
| modId |  |
| logoLocator |  |
| size |  |
| onSuccess |  |
| onError |  |

## Description

Fetches and caches a Mod Logo (if not already cached).

