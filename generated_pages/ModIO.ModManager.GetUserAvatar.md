# [ModManager](ModIO.ModManager).GetUserAvatar

public static void GetUserAvatar(int userId, [AvatarImageLocator](ModIO.AvatarImageLocator) avatarLocator, [UserAvatarSize](ModIO.UserAvatarSize) size, Action\<Texture2D> onSuccess, Action\<[WebRequestError](ModIO.WebRequestError)> onError);

## Parameters

| Name | Description |
| - | - |
| userId |  |
| avatarLocator |  |
| size |  |
| onSuccess |  |
| onError |  |

## Description

Fetches and caches a User Avatar (if not already cached).

