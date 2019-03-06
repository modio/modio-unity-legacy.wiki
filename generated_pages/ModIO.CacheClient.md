# CacheClient

static class in ModIO

## Description

An interface for storing/loading data retrieved for the mod.io servers on disk.

## Static Properties
| Name | Description |
| - | - |
| [cacheDirectory](ModIO.CacheClient.cacheDirectory) | Directory that the CacheClient uses to store data. |
| [gameProfileFilePath](ModIO.CacheClient.gameProfileFilePath) | File path for the game profile data. |

## Static Methods
| Name | Description |
| - | - |
| [SaveGameProfile](ModIO.CacheClient.SaveGameProfile) | Stores the game's profile in the cache. |
| [LoadGameProfile](ModIO.CacheClient.LoadGameProfile) | Retrieves the game's profile from the cache. |
| [GenerateModDirectoryPath](ModIO.CacheClient.GenerateModDirectoryPath) | Generates the path for a mod cache directory. |
| [GenerateModProfileFilePath](ModIO.CacheClient.GenerateModProfileFilePath) | Generates the file path for a mod's profile data. |
| [SaveModProfile](ModIO.CacheClient.SaveModProfile) | Stores a mod's profile in the cache. |
| [LoadModProfile](ModIO.CacheClient.LoadModProfile) | Retrieves a mod's profile from the cache. |
| [SaveModProfiles](ModIO.CacheClient.SaveModProfiles) | Stores a collection of mod profiles in the cache. |
| [IterateAllModProfiles](ModIO.CacheClient.IterateAllModProfiles) | Iterates through all of the mod profiles in the cache. |
| [IterateAllModProfilesFromOffset](ModIO.CacheClient.IterateAllModProfilesFromOffset) | Iterates through all of the mod profiles from the given offset. |
| [CountModProfiles](ModIO.CacheClient.CountModProfiles) | Determines how many ModProfiles are currently stored in the cache. |
| [DeleteMod](ModIO.CacheClient.DeleteMod) | Deletes all of a mod's data from the cache. |
| [GenerateModStatisticsFilePath](ModIO.CacheClient.GenerateModStatisticsFilePath) |  |
| [SaveModStatistics](ModIO.CacheClient.SaveModStatistics) |  |
| [LoadModStatistics](ModIO.CacheClient.LoadModStatistics) |  |
| [GenerateModBinariesDirectoryPath](ModIO.CacheClient.GenerateModBinariesDirectoryPath) | Generates the path for a cached mod build directory. |
| [GenerateModfileFilePath](ModIO.CacheClient.GenerateModfileFilePath) | Generates the file path for a modfile. |
| [GenerateModBinaryZipFilePath](ModIO.CacheClient.GenerateModBinaryZipFilePath) | Generates the file path for a mod binary. |
| [SaveModfile](ModIO.CacheClient.SaveModfile) | Stores a modfile in the cache. |
| [LoadModfile](ModIO.CacheClient.LoadModfile) | Retrieves a modfile from the cache. |
| [SaveModBinaryZip](ModIO.CacheClient.SaveModBinaryZip) | Stores a mod binary's ZipFile data in the cache. |
| [LoadModBinaryZip](ModIO.CacheClient.LoadModBinaryZip) | Retrieves a mod binary's ZipFile data from the cache. |
| [DeleteModfileAndBinaryZip](ModIO.CacheClient.DeleteModfileAndBinaryZip) | Deletes a modfile and binary from the cache. |
| [DeleteAllModfileAndBinaryData](ModIO.CacheClient.DeleteAllModfileAndBinaryData) | Deletes all modfiles and binaries from the cache. |
| [GenerateModLogoCollectionDirectoryPath](ModIO.CacheClient.GenerateModLogoCollectionDirectoryPath) | Generates the directory path for a mod logo collection. |
| [GenerateModLogoFilePath](ModIO.CacheClient.GenerateModLogoFilePath) | Generates the file path for a mod logo. |
| [GenerateModLogoVersionInfoFilePath](ModIO.CacheClient.GenerateModLogoVersionInfoFilePath) | Generates the file path for a mod logo's cached version information. |
| [GenerateModMediaDirectoryPath](ModIO.CacheClient.GenerateModMediaDirectoryPath) | Generates the directory path for the cached mod media. |
| [GenerateModGalleryImageFilePath](ModIO.CacheClient.GenerateModGalleryImageFilePath) | Generates the file path for a mod galley image. |
| [GenerateModYouTubeThumbnailFilePath](ModIO.CacheClient.GenerateModYouTubeThumbnailFilePath) | Generates the file path for a YouTube thumbnail. |
| [LoadModLogoFilePaths](ModIO.CacheClient.LoadModLogoFilePaths) | [Obsolete] Retrieves the file paths for the mod logos in the cache. |
| [GetModLogoVersionFileNames](ModIO.CacheClient.GetModLogoVersionFileNames) | Retrieves the file paths for the mod logos in the cache. |
| [SaveModLogo](ModIO.CacheClient.SaveModLogo) | Stores a mod logo in the cache with the given fileName. |
| [LoadModLogo](ModIO.CacheClient.LoadModLogo) | Retrieves a mod logo from the cache. |
| [LoadModLogo](ModIO.CacheClient.LoadModLogo) | Retrieves a mod logo from the cache if it matches the given fileName. |
| [GetModLogoFileName](ModIO.CacheClient.GetModLogoFileName) | Retrieves the information for the cached mod logos. |
| [SaveModGalleryImage](ModIO.CacheClient.SaveModGalleryImage) | Stores a mod gallery image in the cache. |
| [LoadModGalleryImage](ModIO.CacheClient.LoadModGalleryImage) | Retrieves a mod gallery image from the cache. |
| [SaveModYouTubeThumbnail](ModIO.CacheClient.SaveModYouTubeThumbnail) | Stores a YouTube thumbnail in the cache. |
| [LoadModYouTubeThumbnail](ModIO.CacheClient.LoadModYouTubeThumbnail) | Retrieves a YouTube thumbnail from the cache. |
| [GenerateModTeamFilePath](ModIO.CacheClient.GenerateModTeamFilePath) | Generates the file path for a mod team's data. |
| [SaveModTeam](ModIO.CacheClient.SaveModTeam) | Stores a mod team's data in the cache. |
| [LoadModTeam](ModIO.CacheClient.LoadModTeam) | Retrieves a mod team's data from the cache. |
| [DeleteModTeam](ModIO.CacheClient.DeleteModTeam) | Deletes a mod team's data from the cache. |
| [GenerateUserProfileFilePath](ModIO.CacheClient.GenerateUserProfileFilePath) | Generates the file path for a user's profile. |
| [GenerateUserAvatarDirectoryPath](ModIO.CacheClient.GenerateUserAvatarDirectoryPath) | Generates the file path for a user's profile. |
| [GenerateUserAvatarFilePath](ModIO.CacheClient.GenerateUserAvatarFilePath) | Generates the file path for a user's profile. |
| [SaveUserProfile](ModIO.CacheClient.SaveUserProfile) | Stores a user's profile in the cache. |
| [LoadUserProfile](ModIO.CacheClient.LoadUserProfile) | Retrieves a user's profile from the cache. |
| [DeleteUserProfile](ModIO.CacheClient.DeleteUserProfile) | Deletes a user's profile from the cache. |
| [IterateAllUserProfiles](ModIO.CacheClient.IterateAllUserProfiles) | Iterates through all the user profiles in the cache. |
| [SaveUserAvatar](ModIO.CacheClient.SaveUserAvatar) | Stores a user's avatar in the cache. |
| [LoadUserAvatar](ModIO.CacheClient.LoadUserAvatar) | Retrieves a user's avatar from the cache. |
| [DeleteUserAvatar](ModIO.CacheClient.DeleteUserAvatar) | Delete's a user's avatars from the cache. |
