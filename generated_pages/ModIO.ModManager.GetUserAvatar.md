# [ModManager](ModIO.ModManager).GetUserAvatar

public static void GetUserAvatar(int userId, [AvatarImageLocator](ModIO.AvatarImageLocator) avatarLocator, [UserAvatarSize](ModIO.UserAvatarSize) size, Action\<Texture2D> onSuccess, Action\<[WebRequestError](ModIO.WebRequestError)> onError);

## Parameters

| Name | Description |
| - | - |
| userId | User identifier for the user avatar |
| avatarLocator | Server data for the user avatar |
| size | Image size of the avatar |
| onSuccess | Action to execute if the request succeeds |
| onError | Action to execute if the request returns an error |

## Description

Fetches and caches a User Avatar (if not already cached).

As with all similar ModManager functions, this checks the cache for the user avatar, and if not found, fetches it from the server and stores it in the cache. As such, there is the potential for the data returned by this function to be obsolete.

See also: [[ModIO.DownloadClient.DownloadUserAvatar]], [[ModIO.CacheClient.LoadUserAvatar]]

