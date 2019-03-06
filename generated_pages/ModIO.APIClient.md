# APIClient

static class in ModIO

## Description

An interface for sending requests to the mod.io servers.
This class is the core class for sending requests to the mod.io servers directly. It can be used as a stand-alone class for direct manual control, or used in combination with [[ModIO.ModManager]] when necessary.


## Constant Properties
| Name | Description |
| - | - |
| [API_VERSION](ModIO.APIClient.API_VERSION) | Denotes the version of the mod.io web API that this class is compatible with. |
| [API_URL_TESTSERVER](ModIO.APIClient.API_URL_TESTSERVER) | URL for the test server. |
| [API_URL_PRODUCTIONSERVER](ModIO.APIClient.API_URL_PRODUCTIONSERVER) | URL for the production server |
| [UNITY_REQUEST_HEADER_KEYS](ModIO.APIClient.UNITY_REQUEST_HEADER_KEYS) | Collection of the HTTP request header keys used by Unity. |
| [MODIO_REQUEST_HEADER_KEYS](ModIO.APIClient.MODIO_REQUEST_HEADER_KEYS) | Collection of the HTTP request header keys used by mod.io. |

## Static Properties
| Name | Description |
| - | - |
| [apiURL](ModIO.APIClient.apiURL) | The base URL for the web API that the APIClient should use. |
| [gameId](ModIO.APIClient.gameId) | Game ID that the APIClient should use when contacting the API. |
| [gameAPIKey](ModIO.APIClient.gameAPIKey) | Game API Key that the APIClient should use when contacting the API. |
| [languageCode](ModIO.APIClient.languageCode) | Requested language for the API response messages. |
| [logAllRequests](ModIO.APIClient.logAllRequests) | Enable logging of all web requests. |

## Static Methods
| Name | Description |
| - | - |
| [AssertAuthorizationDetails](ModIO.APIClient.AssertAuthorizationDetails) | Asserts that the required authorization data for making API requests is set. |
| [GenerateRequestDebugString](ModIO.APIClient.GenerateRequestDebugString) | Generates a debug-friendly string of web request details. |
| [GenerateQuery](ModIO.APIClient.GenerateQuery) | Generates the object for a basic mod.io server request. |
| [GenerateGetRequest](ModIO.APIClient.GenerateGetRequest) | Generates the object for a mod.io GET request. |
| [GeneratePutRequest](ModIO.APIClient.GeneratePutRequest) | Generates the object for a mod.io PUT request. |
| [GeneratePostRequest](ModIO.APIClient.GeneratePostRequest) | Generates the object for a mod.io POST request. |
| [GenerateDeleteRequest](ModIO.APIClient.GenerateDeleteRequest) | Generates the object for a mod.io DELETE request. |
| [SendRequest](ModIO.APIClient.SendRequest) | A wrapper for sending a UnityWebRequest and attaching callbacks. |
| [SendRequest\<T>](ModIO.APIClient.SendRequest[T]) | A wrapper for sending a web request to mod.io and parsing the result. |
| [SendSecurityCode](ModIO.APIClient.SendSecurityCode) | Requests a login code be sent to an email address. |
| [GetOAuthToken](ModIO.APIClient.GetOAuthToken) | Requests a user OAuthToken in exchange for a security code. |
| [RequestSteamAuthentication](ModIO.APIClient.RequestSteamAuthentication) | Request an OAuthToken using a Steam User authentication ticket. |
| [GetAllGames](ModIO.APIClient.GetAllGames) | Fetches all the game profiles from the mod.io servers. |
| [GetGame](ModIO.APIClient.GetGame) | Fetches the game's/app's profile from the mod.io servers. |
| [EditGame](ModIO.APIClient.EditGame) | Updates the game's profile on the mod.io servers. |
| [GetAllMods](ModIO.APIClient.GetAllMods) | Fetches all mod profiles from the mod.io servers. |
| [GetMod](ModIO.APIClient.GetMod) | Fetches a mod profile from the mod.io servers. |
| [AddMod](ModIO.APIClient.AddMod) | Submits a new mod profile to the mod.io servers. |
| [EditMod](ModIO.APIClient.EditMod) | Submits changes to an existing mod profile. |
| [DeleteMod](ModIO.APIClient.DeleteMod) | Deletes a mod profile from the mod.io servers. |
| [GetAllModfiles](ModIO.APIClient.GetAllModfiles) | Fetches all modfiles for a given mod from the mod.io servers. |
| [GetModfile](ModIO.APIClient.GetModfile) | Fetch the a modfile from the mod.io servers. |
| [AddModfile](ModIO.APIClient.AddModfile) | Submits a new modfile and binary to the mod.io servers. |
| [EditModfile](ModIO.APIClient.EditModfile) | Submits changes to an existing modfile. |
| [AddGameMedia](ModIO.APIClient.AddGameMedia) | Submit new game media to the mod.io servers. |
| [AddModMedia](ModIO.APIClient.AddModMedia) | Submits new mod media to the mod.io servers. |
| [DeleteModMedia](ModIO.APIClient.DeleteModMedia) | Deletes mod media from a mod on the mod.io servers. |
| [SubscribeToMod](ModIO.APIClient.SubscribeToMod) | Subscribes the authenticated user to a mod. |
| [UnsubscribeFromMod](ModIO.APIClient.UnsubscribeFromMod) | Unsubscribes the authenticated user from a mod. |
| [GetModEvents](ModIO.APIClient.GetModEvents) | Fetches the update events for a given mod. |
| [GetAllModEvents](ModIO.APIClient.GetAllModEvents) | Fetches all the mod update events for the game profile. |
| [GetAllModStats](ModIO.APIClient.GetAllModStats) | Fetches the statistics for all mods. |
| [GetModStats](ModIO.APIClient.GetModStats) | Fetches the statics for a mod. |
| [GetAllGameTagOptions](ModIO.APIClient.GetAllGameTagOptions) | Fetches the tag categories specified by the game profile. |
| [AddGameTagOption](ModIO.APIClient.AddGameTagOption) | Submits new mod tag categories to the mod.io servers. |
| [DeleteGameTagOption](ModIO.APIClient.DeleteGameTagOption) | Removes mod tag options from the mod.io servers. |
| [GetModTags](ModIO.APIClient.GetModTags) | Fetches the tags applied to the given mod. |
| [AddModTags](ModIO.APIClient.AddModTags) | Submits new mod tags to the mod.io servers. |
| [DeleteModTags](ModIO.APIClient.DeleteModTags) | Removes tags from the given mod. |
| [AddModRating](ModIO.APIClient.AddModRating) | Submits a user's rating for a mod. |
| [GetAllModKVPMetadata](ModIO.APIClient.GetAllModKVPMetadata) | Fetches all the KVP metadata for a mod. |
| [AddModKVPMetadata](ModIO.APIClient.AddModKVPMetadata) | Submit KVP Metadata to a mod. |
| [DeleteModKVPMetadata](ModIO.APIClient.DeleteModKVPMetadata) | Deletes KVP metadata from a mod. |
| [GetAllModDependencies](ModIO.APIClient.GetAllModDependencies) | Fetches all the dependencies for a mod. |
| [AddModDependencies](ModIO.APIClient.AddModDependencies) | Submits new dependencides for a mod. |
| [DeleteModDependencies](ModIO.APIClient.DeleteModDependencies) | Removes dependencides from a mod. |
| [GetAllModTeamMembers](ModIO.APIClient.GetAllModTeamMembers) | Fetches the team members for a mod. |
| [AddModTeamMember](ModIO.APIClient.AddModTeamMember) | Submits a new team member to a mod. |
| [UpdateModTeamMember](ModIO.APIClient.UpdateModTeamMember) | Submits changes to a mod team member. |
| [DeleteModTeamMember](ModIO.APIClient.DeleteModTeamMember) | Submits a delete request for a mod team member. |
| [GetAllModComments](ModIO.APIClient.GetAllModComments) | Fetches all the comments for a mod. |
| [GetModComment](ModIO.APIClient.GetModComment) | Fetches a mod comment by id. |
| [DeleteModComment](ModIO.APIClient.DeleteModComment) | Submits a delete request for a mod comment. |
| [GetResourceOwner](ModIO.APIClient.GetResourceOwner) | Fetches the owner for a mod resource. |
| [GetAllUsers](ModIO.APIClient.GetAllUsers) | Fetches all the user profiles on mod.io. |
| [GetUser](ModIO.APIClient.GetUser) | Fetches a user profile from the mod.io servers. |
| [SubmitReport](ModIO.APIClient.SubmitReport) | Submits a report against a mod/resource on mod.io. |
| [GetAuthenticatedUser](ModIO.APIClient.GetAuthenticatedUser) | Fetches the user profile for the authenticated user. |
| [GetUserSubscriptions](ModIO.APIClient.GetUserSubscriptions) | Fetches the subscriptions for the authenticated user. |
| [GetUserEvents](ModIO.APIClient.GetUserEvents) | Fetch the update events for the authenticated user. |
| [GetUserGames](ModIO.APIClient.GetUserGames) | Fetches the games that the authenticated user is a team member of. |
| [GetUserMods](ModIO.APIClient.GetUserMods) | Fetches the mods that the authenticated user is a team member of. |
| [GetUserModfiles](ModIO.APIClient.GetUserModfiles) | Fetches the modfiles that the authenticated user uploaded. |
| [GetUserRatings](ModIO.APIClient.GetUserRatings) | Fetches all the ratings submitted by the authenticated user. |
