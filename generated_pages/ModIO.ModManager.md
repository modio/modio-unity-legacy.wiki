# ModManager

static class in ModIO


## Constant Properties
| Name | Description |
| - | - |
| [VERSION](ModIO.ModManager.VERSION) | Current version of the ModManager/Plugin. |
| [PERSISTENTDATA_FILEPATH](ModIO.ModManager.PERSISTENTDATA_FILEPATH) | File path used to store the persistent data. |
| [PERSISTENTDATA_FILENAME](ModIO.ModManager.PERSISTENTDATA_FILENAME) | File name used to store the persistent data. |

## Static Properties
| Name | Description |
| - | - |
| [installationDirectory](ModIO.ModManager.installationDirectory) | Install directory used by the ModManager. |

## Static Methods
| Name | Description |
| - | - |
| [GetSubscribedModIds](ModIO.ModManager.GetSubscribedModIds) | Returns the subscribed mods. |
| [SetSubscribedModIds](ModIO.ModManager.SetSubscribedModIds) | Sets the subscribed mods and writes the data to disk. |
| [GetEnabledModIds](ModIO.ModManager.GetEnabledModIds) | Returns the enabled mods. |
| [SetEnabledModIds](ModIO.ModManager.SetEnabledModIds) | Sets the enabled mods and writes the data to disk. |
| [GetModInstallDirectory](ModIO.ModManager.GetModInstallDirectory) | Generates the path for a given modfile install directory. |
| [TryInstallMod](ModIO.ModManager.TryInstallMod) | Extracts a mod archive to the installs folder and removes other installed versions. |
| [TryUninstallAllModVersions](ModIO.ModManager.TryUninstallAllModVersions) | Removes all versions of a mod from the installs folder. |
| [TryUninstallModVersion](ModIO.ModManager.TryUninstallModVersion) | Removes a specific version of a mod from the installs folder. |
| [GetInstalledModDirectories](ModIO.ModManager.GetInstalledModDirectories) | Returns all of the mod directories of installed mods. |
| [GetInstalledModVersions](ModIO.ModManager.GetInstalledModVersions) | Returns all of the mod version info of installed mods. |
| [IterateInstalledMods](ModIO.ModManager.IterateInstalledMods) | Returns the data of all the mods installed. |
| [UpdateAllInstalledMods_Coroutine](ModIO.ModManager.UpdateAllInstalledMods_Coroutine) | Downloads and installs any new mods binaries. |
| [GetGameProfile](ModIO.ModManager.GetGameProfile) | Fetches and caches the Game Profile (if not already cached). |
| [GetModProfile](ModIO.ModManager.GetModProfile) | Fetches and caches a Mod Profile (if not already cached). |
| [GetModProfiles](ModIO.ModManager.GetModProfiles) | Fetches and caches Mod Profiles (if not already cached). |
| [GetModLogo](ModIO.ModManager.GetModLogo) | Fetches and caches a Mod Logo (if not already cached). |
| [GetModLogo](ModIO.ModManager.GetModLogo) | Fetches and caches a Mod Logo (if not already cached). |
| [GetModGalleryImage](ModIO.ModManager.GetModGalleryImage) | Fetches and caches a Mod Gallery Image (if not already cached). |
| [GetModGalleryImage](ModIO.ModManager.GetModGalleryImage) | Fetches and caches a Mod Gallery Image (if not already cached). |
| [GetModYouTubeThumbnail](ModIO.ModManager.GetModYouTubeThumbnail) | Fetches and caches a Mod YouTube Thumbnail (if not already cached). |
| [GetModfile](ModIO.ModManager.GetModfile) | Fetches and caches a Modfile (if not already cached). |
| [GetModStatistics](ModIO.ModManager.GetModStatistics) | Fetches and caches a Mod's Statistics (if not already cached or if expired). |
| [GetUserProfile](ModIO.ModManager.GetUserProfile) | Fetches and caches a User Profile (if not already cached). |
| [GetUserAvatar](ModIO.ModManager.GetUserAvatar) | Fetches and caches a User Avatar (if not already cached). |
| [GetUserAvatar](ModIO.ModManager.GetUserAvatar) | Fetches and caches a User Avatar (if not already cached). |
| [FetchAllModEvents](ModIO.ModManager.FetchAllModEvents) | Fetches all mod events for the game. |
| [FetchModEvents](ModIO.ModManager.FetchModEvents) | Fetches all mod events for the given mod ids. |
| [FetchAllUserEvents](ModIO.ModManager.FetchAllUserEvents) | Fetches all user events for the authenticated user. |
| [SubmitNewMod](ModIO.ModManager.SubmitNewMod) | Submits a new mod to the server. |
| [SubmitModChanges](ModIO.ModManager.SubmitModChanges) | Submits changes to a mod to the server. |
| [UploadModBinaryDirectory](ModIO.ModManager.UploadModBinaryDirectory) | Zips and uploads a mod data directory as a new build to the servers. |
| [UploadModBinary_Unzipped](ModIO.ModManager.UploadModBinary_Unzipped) | Zips and uploads a mod data file as a new build to the servers. |
| [UploadModBinary_Zipped](ModIO.ModManager.UploadModBinary_Zipped) | Uploads a zipped mod binary as a new build to the servers. |
| [GetAuthenticatedUserProfile](ModIO.ModManager.GetAuthenticatedUserProfile) | Fetches and caches the User Profile for the values in UserAuthenticationData. |
| [FetchAuthenticatedUserMods](ModIO.ModManager.FetchAuthenticatedUserMods) | Fetches all mods associated with the authenticated user. |
