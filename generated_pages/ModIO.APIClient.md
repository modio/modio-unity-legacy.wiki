# APIClient

static class in ModIO

## Description

This class provides a native wrapper for each of the endpoints available via the mod.io web API.

## Constant Properties
| Name | Description |
| - | - |
| [API_VERSION](ModIO.APIClient.API_VERSION) | Denotes which version of the mod.io web API that this class is compatible with. |
| [API_URL](ModIO.APIClient.API_URL) | The base URL for the web API |
| [UNITY_REQUEST_HEADER_KEYS](ModIO.APIClient.UNITY_REQUEST_HEADER_KEYS) | Collection of the HTTP request header keys used by Unity |
| [MODIO_REQUEST_HEADER_KEYS](ModIO.APIClient.MODIO_REQUEST_HEADER_KEYS) | Collection of the HTTP request header keys used by mod.io |

## Static Properties
| Name | Description |
| - | - |
| [gameId](ModIO.APIClient.gameId) | Game ID that the APIClient should use when contacting the API |
| [gameAPIKey](ModIO.APIClient.gameAPIKey) | Game API that the APIClient should use when contacting the API |
| [userAuthorizationToken](ModIO.APIClient.userAuthorizationToken) | The user's OAuthToken that the APIClient should include when contacting the API |
| [languageCode](ModIO.APIClient.languageCode) | The language code that designates requested language for the API response messages |

## Static Methods
| Name | Description |
| - | - |
| [AssertAuthorizationDetails](ModIO.APIClient.AssertAuthorizationDetails) | Asserts that the required authorization data for making API requests is set. |
| [GenerateQuery](ModIO.APIClient.GenerateQuery) | Generates a prefilled [UnityWebRequest](https://docs.unity3d.com/2018.2/Documentation/ScriptReference/Networking.UnityWebRequest.html) for a mod.io API endpoint request that requires no user authentication |
| [GenerateGetRequest](ModIO.APIClient.GenerateGetRequest) | Generates a prefilled [UnityWebRequest](https://docs.unity3d.com/2018.2/Documentation/ScriptReference/Networking.UnityWebRequest.html) for a mod.io API endpoint 'GET' request |
| [GeneratePutRequest](ModIO.APIClient.GeneratePutRequest) | Generates a prefilled [UnityWebRequest](https://docs.unity3d.com/2018.2/Documentation/ScriptReference/Networking.UnityWebRequest.html) for a mod.io API endpoint 'PUT' request |
| [GeneratePostRequest](ModIO.APIClient.GeneratePostRequest) | Generates a prefilled [UnityWebRequest](https://docs.unity3d.com/2018.2/Documentation/ScriptReference/Networking.UnityWebRequest.html) for a mod.io API endpoint 'POST' request |
| [GenerateDeleteRequest](ModIO.APIClient.GenerateDeleteRequest) | Generates a prefilled [UnityWebRequest](https://docs.unity3d.com/2018.2/Documentation/ScriptReference/Networking.UnityWebRequest.html) for a mod.io API endpoint 'DELETE' request |
| [SendRequest](ModIO.APIClient.SendRequest) | Sends the request and attaches the callbacks to the [UnityWebRequestAsyncOperation](https://docs.unity3d.com/2018.2/Documentation/ScriptReference/Networking.UnityWebRequestAsyncOperation.html) that is created. |
| [SendRequest\<T>](ModIO.APIClient.SendRequest[T]) | Sends the request and attaches the callbacks to the [UnityWebRequestAsyncOperation](https://docs.unity3d.com/2018.2/Documentation/ScriptReference/Networking.UnityWebRequestAsyncOperation.html) that is created, and attempts to parse the response. |
| [SendSecurityCode](ModIO.APIClient.SendSecurityCode) |  |
| [GetOAuthToken](ModIO.APIClient.GetOAuthToken) |  |
| [GetAllGames](ModIO.APIClient.GetAllGames) | Get all games. Successful request will return an [[ModIO.API.ResponseArray]] of [[ModIO.GameProfile]]. We recommended reading the [filtering documentation](https://docs.mod.io/#filtering) to return only the records you want. |
| [GetGame](ModIO.APIClient.GetGame) | Get a game. Successful request will return a single [[ModIO.GameProfile]]. |
| [EditGame](ModIO.APIClient.EditGame) | Update details for a game. If you want to update the icon, logo or header fields you need to use the [[ModIO.APIClient.AddGameMedia]] endpoint. Successful request will return updated [[ModIO.GameProfile]]. |
| [GetAllMods](ModIO.APIClient.GetAllMods) | Get all mods for the corresponding game. Successful request will return a [[ModIO.API.ResponseArray]] of [[ModIO.ModProfile]]. We recommended reading the [filtering documentation](https://docs.mod.io/#filtering) to return only the records you want. |
| [GetMod](ModIO.APIClient.GetMod) | Get a mod. Successful request will return a single [[ModIO.ModProfile]]. |
| [AddMod](ModIO.APIClient.AddMod) | Add a mod. Successful request will return the newly created [[ModIO.ModProfile]]. By publishing your mod on mod.io, you are agreeing to the mod.io distribution agreement. |
| [EditMod](ModIO.APIClient.EditMod) | Edit details for a mod. If you want to update the logo or media associated with this mod, you need to use [[ModIO.APIClient.AddModMedia]]. The same applies to Mod Files, Metadata Key Value Pairs and Dependencies which are all managed via other endpoints. Successful request will return the updated [[ModIO.ModProfile]]. |
| [DeleteMod](ModIO.APIClient.DeleteMod) | Delete a mod profile. Successful request will return 204 No Content and create a [[ModIO.ModEvent]] with the type [[ModIO.ModEventType.ModUnavailable]]. |
| [GetAllModfiles](ModIO.APIClient.GetAllModfiles) | Get all files that are published for the corresponding mod. Successful request will return a [[ModIO.API.ResponseArray]] of [[ModIO.Modfile]]. We recommended reading the [filtering documentation ](https://docs.mod.io/#filtering) to return only the records you want. |
| [GetModfile](ModIO.APIClient.GetModfile) | Get a file. Successful request will return a single [[ModIO.Modfile]]. |
| [AddModfile](ModIO.APIClient.AddModfile) | Upload a file for the corresponding mod. Successful request will return the newly created [[ModIO.Modfile]]. Ensure that the release you are uploading is stable and free from any critical issues. Files are scanned upon upload, any users who upload malicious files will have their accounts closed promptly. |
| [EditModfile](ModIO.APIClient.EditModfile) | Edit the details of a published file. If you want to update fields other than the changelog, version and active status, you should add a new file instead. Successful request will return updated [[ModIO.Modfile]]. |
| [AddGameMedia](ModIO.APIClient.AddGameMedia) | Upload new media to a game. Successful request will return an [[ModIO.APIMessage]]. |
| [AddModMedia](ModIO.APIClient.AddModMedia) | This endpoint is very flexible and will add any images posted to the mods gallery regardless of their body name providing they are a valid image. Successful request will return an [[ModIO.APIMessage]]. |
| [DeleteModMedia](ModIO.APIClient.DeleteModMedia) | Delete images, sketchfab or youtube links from a mod profile. Successful request will return 204 No Content. |
| [SubscribeToMod](ModIO.APIClient.SubscribeToMod) | Subscribe the authenticated user to a corresponding mod. No body parameters are required for this action. Successful request will return the [[ModIO.ModProfile]] of the newly subscribed mod. |
| [UnsubscribeFromMod](ModIO.APIClient.UnsubscribeFromMod) | Unsubscribe the authenticated user from the corresponding mod. No body parameters are required for this action. Successful request will return 204 No Content. |
| [GetModEvents](ModIO.APIClient.GetModEvents) | Get the event log for a mod, showing changes made sorted by latest event first. Successful request will return a [[ModIO.API.ResponseArray]] of [[ModIO.ModEvent]]. We recommended reading the [filtering documentation](https://docs.mod.io/#filtering) to return only the records you want. |
| [GetAllModEvents](ModIO.APIClient.GetAllModEvents) | Get all mods events for the corresponding game sorted by latest event first. Successful request will return a [[ModIO.API.ResponseArray]] of [[ModIO.ModEvent]]. |
| [GetAllGameTagOptions](ModIO.APIClient.GetAllGameTagOptions) | Get all tags for the corresponding game, that can be applied to any of its mods. Successful request will return a [[ModIO.API.ResponseArray]] of [[ModIO.ModTagCategory]]. |
| [AddGameTagOption](ModIO.APIClient.AddGameTagOption) | Add tags which mods can apply to their profiles. Successful request will return an [[ModIO.APIMessage]]. Tagging is a critical feature that powers the searching and filtering of mods for your game, as well as allowing you to control how mods are installed and played. For example you might enforce mods to be a particular type (map, model, script, save, effects, blueprint), which dictates how you install it. You may use tags to specify what the mod replaces (building, prop, car, boat, character). Or perhaps the tags describe the theme of the mod (fun, scenic, realism). The implementation is up to you, but the more detail you support the better filtering and searching becomes. If you need to store more advanced information, you can also use [[ModIO.ModProfile.metadataKVPs]]. |
| [DeleteGameTagOption](ModIO.APIClient.DeleteGameTagOption) | Delete an entire group of tags or individual tags. Successful request will return 204 No Content. |
| [GetModTags](ModIO.APIClient.GetModTags) | Get all tags for the corresponding mod. Successful request will return a [[ModIO.API.ResponseArray]] of [[ModIO.ModTag]]. We recommended reading the [filtering documentation](https://docs.mod.io/#filtering) to return only the records you want. |
| [AddModTags](ModIO.APIClient.AddModTags) | Add tags to a mod's profile. You can only add tags allowed by the parent game, which are listed under [[ModIO.GameProfile.tagCategories]]. Successful request will return an [[ModIO.APIMessage]]. |
| [DeleteModTags](ModIO.APIClient.DeleteModTags) | Delete tags from a mod's profile. Deleting tags is identical to adding tags except the request method is DELETE instead of POST. Successful request will return 204 No Content. |
| [AddModRating](ModIO.APIClient.AddModRating) | Submit a positive or negative rating for a mod. Each user can supply only one rating for a mod, subsequent ratings will override the old value. Successful request will return an [[ModIO.APIMessage]]. |
| [GetAllModKVPMetadata](ModIO.APIClient.GetAllModKVPMetadata) | Get all metadata stored by the game developer for this mod as searchable key value pairs. Successful request will return a [[ModIO.API.ResponseArray]] of [[ModIO.MetadataKVP]]. |
| [AddModKVPMetadata](ModIO.APIClient.AddModKVPMetadata) | Add metadata for this mod as searchable key value pairs. Metadata is useful to define how a mod works, or other information you need to display and manage the mod. Successful request will return an [[ModIO.APIMessage]]. |
| [DeleteModKVPMetadata](ModIO.APIClient.DeleteModKVPMetadata) | Delete key value pairs metadata defined for this mod. Successful request will return 204 No Content. |
| [GetAllModDependencies](ModIO.APIClient.GetAllModDependencies) |  |
| [AddModDependencies](ModIO.APIClient.AddModDependencies) |  |
| [DeleteModDependencies](ModIO.APIClient.DeleteModDependencies) |  |
| [GetAllModTeamMembers](ModIO.APIClient.GetAllModTeamMembers) | Get all users that are part of a mod team. Successful request will return a [[ModIO.API.ResponseArray]] of [[ModIO.ModTeamMember]]. We recommend reading the [filtering documentation ](https://docs.mod.io/#filtering) to return only the records you want. |
| [AddModTeamMember](ModIO.APIClient.AddModTeamMember) | Add a user to a mod team. Successful request will return an [[ModIO.APIMessage]] and fire a [[ModIO.ModEventType.ModTeamChanged]] [[ModIO.ModEvent]]. |
| [UpdateModTeamMember](ModIO.APIClient.UpdateModTeamMember) | Update a mod team members details. Successful request will return an [[ModIO.APIMessage]]. |
| [DeleteModTeamMember](ModIO.APIClient.DeleteModTeamMember) | Delete a user from a mod team. This will revoke their access rights if they are not the original creator of the resource. Successful request will return 204 No Content and fire a [[ModIO.ModEventType.ModTeamChanged]] [[ModIO.ModEvent]]. |
| [GetAllModComments](ModIO.APIClient.GetAllModComments) |  |
| [GetModComment](ModIO.APIClient.GetModComment) |  |
| [DeleteModComment](ModIO.APIClient.DeleteModComment) |  |
| [GetResourceOwner](ModIO.APIClient.GetResourceOwner) | Get the user that is the original submitter of a resource. Successful request will return a single [[ModIO.UserProfile]]. |
| [GetAllUsers](ModIO.APIClient.GetAllUsers) | Get all users registered on mod.io. Successful request will return a [[ModIO.API.ResponseArray]] of [[ModIO.UserProfile]]. We recommend reading the [filtering documentation](https://docs.mod.io/#filtering) to return only the records you want. |
| [GetUser](ModIO.APIClient.GetUser) | Get a user. Successful request will return a single [[ModIO.UserProfile]]. |
| [SubmitReport](ModIO.APIClient.SubmitReport) |  |
| [GetAuthenticatedUser](ModIO.APIClient.GetAuthenticatedUser) | Get the authenticated user details. Successful request will return a single [[ModIO.UserProfile]]. |
| [GetUserSubscriptions](ModIO.APIClient.GetUserSubscriptions) | Get all mod's the authenticated user is subscribed to. Successful request will return a [[ModIO.API.ResponseArray]] of [[ModIO.ModProfile]]. We recommend reading the [filtering documentation](https://docs.mod.io/#filtering) to return only the records you want. |
| [GetUserEvents](ModIO.APIClient.GetUserEvents) | Get events that have been fired specific to the user. Successful request will return a [[ModIO.API.ResponseArray]] of [[ModIO.UserEvent]]. We recommend reading the [filtering documentation](https://docs.mod.io/#filtering) to return only the records you want. |
| [GetUserGames](ModIO.APIClient.GetUserGames) | Get all games the authenticated user added or is a team member of. Successful request will return a [[ModIO.API.ResponseArray]] of [[ModIO.GameProfile]]. We recommend reading the [filtering documentation](https://docs.mod.io/#filtering) to return only the records you want. |
| [GetUserMods](ModIO.APIClient.GetUserMods) | Get all mods the authenticated user added or is a team member of. Successful request will return a [[ModIO.API.ResponseArray]] of [[ModIO.ModProfile]]. We recommended reading the [filtering documentation](https://docs.mod.io/#filtering) to return only the records you want. |
| [GetUserModfiles](ModIO.APIClient.GetUserModfiles) | Get all modfiles the authenticated user uploaded. Successful request will return a [[ModIO.API.ResponseArray]] of [[ModIO.Modfile]]. We recommend reading the [filtering documentation](https://docs.mod.io/#filtering) to return only the records you want. |
