# [APIClient](ModIO.APIClient).AddGameTagOption

public static void AddGameTagOption([AddGameTagOptionParameters](ModIO.API.AddGameTagOptionParameters) parameters, Action\<[APIMessage](ModIO.APIMessage)> successCallback, Action\<[WebRequestError](ModIO.WebRequestError)> errorCallback);

## Parameters

| Name | Description |
| - | - |
| parameters |  |
| successCallback |  |
| errorCallback |  |

## Description

Add tags which mods can apply to their profiles. Successful request will return an [[ModIO.APIMessage]]. Tagging is a critical feature that powers the searching and filtering of mods for your game, as well as allowing you to control how mods are installed and played. For example you might enforce mods to be a particular type (map, model, script, save, effects, blueprint), which dictates how you install it. You may use tags to specify what the mod replaces (building, prop, car, boat, character). Or perhaps the tags describe the theme of the mod (fun, scenic, realism). The implementation is up to you, but the more detail you support the better filtering and searching becomes. If you need to store more advanced information, you can also use [[ModIO.ModProfile.metadataKVPs]].

You can also manage tags via the mod.io web interface. This is the recommended approach.

