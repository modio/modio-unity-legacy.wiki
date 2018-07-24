# [APIClient](ModIO.APIClient).EditMod

public static void EditMod(int modId, [EditModParameters](ModIO.API.EditModParameters) parameters, Action[[ModProfile](ModIO.ModProfile)] successCallback, Action[[WebRequestError](ModIO.WebRequestError)] errorCallback);

## Parameters

| Name | Description |
| - | - |
| modId |  |
| parameters |  |
| successCallback |  |
| errorCallback |  |
## Description

Edit details for a mod. If you want to update the logo or media associated with this mod, you need to use [[ModIO.APIClient.AddModMedia]]. The same applies to Mod Files, Metadata Key Value Pairs and Dependencies which are all managed via other endpoints. Successful request will return the updated [[ModIO.ModProfile]]. 



