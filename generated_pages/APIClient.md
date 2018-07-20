# Description
Placeholder Description

# Constant Properties
| Name | Description |
| - | - |
| [API_URL](ModIO.APIClient.API_URL) |  |
| [API_VERSION](ModIO.APIClient.API_VERSION) | Denotes the version of the mod.io web API that this class is compatible with  |
| [MODIO_REQUEST_HEADER_KEYS](ModIO.APIClient.MODIO_REQUEST_HEADER_KEYS) |  |
| [UNITY_REQUEST_HEADER_KEYS](ModIO.APIClient.UNITY_REQUEST_HEADER_KEYS) |  |

# Static Properties
| Name | Description |
| - | - |
| [gameAPIKey](ModIO.APIClient.gameAPIKey) |  |
| [gameId](ModIO.APIClient.gameId) |  |
| [languageCode](ModIO.APIClient.languageCode) |  |
| [userAuthorizationToken](ModIO.APIClient.userAuthorizationToken) |  |

# Static Methods
| Name | Description |
| - | - |
| [AddGameMedia](ModIO.APIClient.AddGameMedia) | Upload new media to a game. Successful request will return an [[ModIO.APIMessage]].  |
| [AddGameTagOption](ModIO.APIClient.AddGameTagOption) | Add tags which mods can apply to their profiles. Successful request will return an [[ModIO.APIMessage]]. Tagging is a critical feature that powers the searching and filtering of mods for your game, as well as allowing you to control how mods are installed and played. For example you might enforce mods to be a particular type (map, model, script, save, effects, blueprint), which dictates how you install it. You may use tags to specify what the mod replaces (building, prop, car, boat, character). Or perhaps the tags describe the theme of the mod (fun, scenic, realism). The implementation is up to you, but the more detail you support the better filtering and searching becomes. If you need to store more advanced information, you can also use [[ModIO.ModProfile.metadataKVPs]].  |
| [AddMod](ModIO.APIClient.AddMod) | Add a mod. Successful request will return the newly created [[ModIO.ModProfile]]. By publishing your mod on mod.io, you are agreeing to the mod.io distribution agreement.  |
| [AddModDependencies](ModIO.APIClient.AddModDependencies) |  |
| [AddModfile](ModIO.APIClient.AddModfile) | Upload a file for the corresponding mod. Successful request will return the newly created [[ModIO.Modfile]]. Ensure that the release you are uploading is stable and free from any critical issues. Files are scanned upon upload, any users who upload malicious files will have their accounts closed promptly.  |
| [AddModKVPMetadata](ModIO.APIClient.AddModKVPMetadata) | Add metadata for this mod as searchable key value pairs. Metadata is useful to define how a mod works, or other information you need to display and manage the mod. Successful request will return an [[ModIO.APIMessage]].  |
| [AddModMedia](ModIO.APIClient.AddModMedia) | This endpoint is very flexible and will add any images posted to the mods gallery regardless of their body name providing they are a valid image. Successful request will return an [[ModIO.APIMessage]].  |
| [AddModRating](ModIO.APIClient.AddModRating) | Submit a positive or negative rating for a mod. Each user can supply only one rating for a mod, subsequent ratings will override the old value. Successful request will return an [[ModIO.APIMessage]].  |
| [AddModTags](ModIO.APIClient.AddModTags) | Add tags to a mod's profile. You can only add tags allowed by the parent game, which are listed under [[ModIO.GameProfile.tagCategories]]. Successful request will return an [[ModIO.APIMessage]].  |
| [AddModTeamMember](ModIO.APIClient.AddModTeamMember) | Add a user to a mod team. Successful request will return an [[ModIO.APIMessage]] and fire a [[ModIO.ModEventType.ModTeamChanged]] [[ModIO.ModEvent]].  |
| [AssertAuthorizationDetails](ModIO.APIClient.AssertAuthorizationDetails) |  |
| [DeleteGameTagOption](ModIO.APIClient.DeleteGameTagOption) | Delete an entire group of tags or individual tags. Successful request will return 204 No Content.  |
| [DeleteMod](ModIO.APIClient.DeleteMod) | Delete a mod profile. Successful request will return 204 No Content and create a [[ModIO.ModEvent]] with the type [[ModIO.ModEventType.ModUnavailable]].  |
| [DeleteModComment](ModIO.APIClient.DeleteModComment) |  |
| [DeleteModDependencies](ModIO.APIClient.DeleteModDependencies) |  |
| [DeleteModKVPMetadata](ModIO.APIClient.DeleteModKVPMetadata) | Delete key value pairs metadata defined for this mod. Successful request will return 204 No Content.  |
| [DeleteModMedia](ModIO.APIClient.DeleteModMedia) | Delete images, sketchfab or youtube links from a mod profile. Successful request will return 204 No Content.  |
| [DeleteModTags](ModIO.APIClient.DeleteModTags) | Delete tags from a mod's profile. Deleting tags is identical to adding tags except the request method is DELETE instead of POST. Successful request will return 204 No Content.  |
| [DeleteModTeamMember](ModIO.APIClient.DeleteModTeamMember) | Delete a user from a mod team. This will revoke their access rights if they are not the original creator of the resource. Successful request will return 204 No Content and fire a [[ModIO.ModEventType.ModTeamChanged]] [[ModIO.ModEvent]].  |
| [EditGame](ModIO.APIClient.EditGame) | Update details for a game. If you want to update the icon, logo or header fields you need to use the [[ModIO.APIClient.AddGameMedia]] endpoint. Successful request will return updated [[ModIO.GameProfile]].  |
| [EditMod](ModIO.APIClient.EditMod) | Edit details for a mod. If you want to update the logo or media associated with this mod, you need to use [[ModIO.APIClient.AddModMedia]]. The same applies to Mod Files, Metadata Key Value Pairs and Dependencies which are all managed via other endpoints. Successful request will return the updated [[ModIO.ModProfile]].  |
| [EditModfile](ModIO.APIClient.EditModfile) | Edit the details of a published file. If you want to update fields other than the changelog, version and active status, you should add a new file instead. Successful request will return updated [[ModIO.Modfile]].  |
| [GenerateDeleteRequest](ModIO.APIClient.GenerateDeleteRequest) |  |
| [GenerateGetRequest](ModIO.APIClient.GenerateGetRequest) |  |
| [GeneratePostRequest](ModIO.APIClient.GeneratePostRequest) |  |
| [GeneratePutRequest](ModIO.APIClient.GeneratePutRequest) |  |
| [GenerateQuery](ModIO.APIClient.GenerateQuery) |  |
| [GetAllGames](ModIO.APIClient.GetAllGames) | Get all games. Successful request will return an [[ModIO.API.ResponseArray]] of [[ModIO.GameProfile]]. We recommended reading the [filtering documentation](https://docs.mod.io/#filtering) to return only the records you want.  |
| [GetAllGameTagOptions](ModIO.APIClient.GetAllGameTagOptions) | Get all tags for the corresponding game, that can be applied to any of its mods. Successful request will return a [[ModIO.API.ResponseArray]] of [[ModIO.ModTagCategory]].  |
| [GetAllModComments](ModIO.APIClient.GetAllModComments) |  |
| [GetAllModDependencies](ModIO.APIClient.GetAllModDependencies) |  |
| [GetAllModEvents](ModIO.APIClient.GetAllModEvents) | Get all mods events for the corresponding game sorted by latest event first. Successful request will return a [[ModIO.API.ResponseArray]] of [[ModIO.ModEvent]].  |
| [GetAllModfiles](ModIO.APIClient.GetAllModfiles) | Get all files that are published for the corresponding mod. Successful request will return a [[ModIO.API.ResponseArray]] of [[ModIO.Modfile]]. We recommended reading the [filtering documentation ](https://docs.mod.io/#filtering) to return only the records you want.  |
| [GetAllModKVPMetadata](ModIO.APIClient.GetAllModKVPMetadata) | Get all metadata stored by the game developer for this mod as searchable key value pairs. Successful request will return a [[ModIO.API.ResponseArray]] of [[ModIO.MetadataKVP]].  |
| [GetAllMods](ModIO.APIClient.GetAllMods) | Get all mods for the corresponding game. Successful request will return a [[ModIO.API.ResponseArray]] of [[ModIO.ModProfile]]. We recommended reading the [filtering documentation](https://docs.mod.io/#filtering) to return only the records you want.  |
| [GetAllModTeamMembers](ModIO.APIClient.GetAllModTeamMembers) | Get all users that are part of a mod team. Successful request will return a [[ModIO.API.ResponseArray]] of [[ModIO.ModTeamMember]]. We recommend reading the [filtering documentation ](https://docs.mod.io/#filtering) to return only the records you want.  |
| [GetAllUsers](ModIO.APIClient.GetAllUsers) | Get all users registered on mod.io. Successful request will return a [[ModIO.API.ResponseArray]] of [[ModIO.UserProfile]]. We recommend reading the [filtering documentation](https://docs.mod.io/#filtering) to return only the records you want.  |
| [GetAuthenticatedUser](ModIO.APIClient.GetAuthenticatedUser) | Get the authenticated user details. Successful request will return a single [[ModIO.UserProfile]].  |
| [GetGame](ModIO.APIClient.GetGame) | Get a game. Successful request will return a single [[ModIO.GameProfile]].  |
| [GetMod](ModIO.APIClient.GetMod) | Get a mod. Successful request will return a single [[ModIO.ModProfile]].  |
| [GetModComment](ModIO.APIClient.GetModComment) |  |
| [GetModEvents](ModIO.APIClient.GetModEvents) | Get the event log for a mod, showing changes made sorted by latest event first. Successful request will return a [[ModIO.API.ResponseArray]] of [[ModIO.ModEvent]]. We recommended reading the [filtering documentation](https://docs.mod.io/#filtering) to return only the records you want.  |
| [GetModfile](ModIO.APIClient.GetModfile) | Get a file. Successful request will return a single [[ModIO.Modfile]].  |
| [GetModTags](ModIO.APIClient.GetModTags) | Get all tags for the corresponding mod. Successful request will return a [[ModIO.API.ResponseArray]] of [[ModIO.ModTag]]. We recommended reading the [filtering documentation](https://docs.mod.io/#filtering) to return only the records you want.  |
| [GetOAuthToken](ModIO.APIClient.GetOAuthToken) |  |
| [GetResourceOwner](ModIO.APIClient.GetResourceOwner) | Get the user that is the original submitter of a resource. Successful request will return a single [[ModIO.UserProfile]].  |
| [GetUser](ModIO.APIClient.GetUser) | Get a user. Successful request will return a single [[ModIO.UserProfile]].  |
| [GetUserEvents](ModIO.APIClient.GetUserEvents) | Get events that have been fired specific to the user. Successful request will return a [[ModIO.API.ResponseArray]] of [[ModIO.UserEvent]]. We recommend reading the [filtering documentation](https://docs.mod.io/#filtering) to return only the records you want.  |
| [GetUserGames](ModIO.APIClient.GetUserGames) | Get all games the authenticated user added or is a team member of. Successful request will return a [[ModIO.API.ResponseArray]] of [[ModIO.GameProfile]]. We recommend reading the [filtering documentation](https://docs.mod.io/#filtering) to return only the records you want.  |
| [GetUserModfiles](ModIO.APIClient.GetUserModfiles) | Get all modfiles the authenticated user uploaded. Successful request will return a [[ModIO.API.ResponseArray]] of [[ModIO.Modfile]]. We recommend reading the [filtering documentation](https://docs.mod.io/#filtering) to return only the records you want.  |
| [GetUserMods](ModIO.APIClient.GetUserMods) | Get all mods the authenticated user added or is a team member of. Successful request will return a [[ModIO.API.ResponseArray]] of [[ModIO.ModProfile]]. We recommended reading the [filtering documentation](https://docs.mod.io/#filtering) to return only the records you want.  |
| [GetUserSubscriptions](ModIO.APIClient.GetUserSubscriptions) | Get all mod's the authenticated user is subscribed to. Successful request will return a [[ModIO.API.ResponseArray]] of [[ModIO.ModProfile]]. We recommend reading the [filtering documentation](https://docs.mod.io/#filtering) to return only the records you want.  |
| [SendRequest](ModIO.APIClient.SendRequest) |  |
| [SendRequest[T]](ModIO.APIClient.SendRequest[T]) |  |
| [SendSecurityCode](ModIO.APIClient.SendSecurityCode) |  |
| [SubmitReport](ModIO.APIClient.SubmitReport) |  |
| [SubscribeToMod](ModIO.APIClient.SubscribeToMod) | Subscribe the authenticated user to a corresponding mod. No body parameters are required for this action. Successful request will return the [[ModIO.ModProfile]] of the newly subscribed mod.  |
| [UnsubscribeFromMod](ModIO.APIClient.UnsubscribeFromMod) | Unsubscribe the authenticated user from the corresponding mod. No body parameters are required for this action. Successful request will return 204 No Content.  |
| [UpdateModTeamMember](ModIO.APIClient.UpdateModTeamMember) | Update a mod team members details. Successful request will return an [[ModIO.APIMessage]].  |
