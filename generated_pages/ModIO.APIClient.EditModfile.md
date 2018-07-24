# [APIClient](ModIO.APIClient).EditModfile

public static void EditModfile(int modId, int modfileId, [EditModfileParameters](ModIO.API.EditModfileParameters) parameters, Action[[Modfile](ModIO.Modfile)] successCallback, Action[[WebRequestError](ModIO.WebRequestError)] errorCallback);

## Parameters

| Name | Description |
| - | - |
| modId |  |
| modfileId |  |
| parameters |  |
| successCallback |  |
| errorCallback |  |
## Description

Edit the details of a published file. If you want to update fields other than the changelog, version and active status, you should add a new file instead. Successful request will return updated [[ModIO.Modfile]]. 



