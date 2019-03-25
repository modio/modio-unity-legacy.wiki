# [ModManager](ModIO.ModManager).SubmitModChanges

public static void SubmitModChanges(int modId, [EditableModProfile](ModIO.EditableModProfile) modEdits, Action\<[ModProfile](ModIO.ModProfile)> onSuccess, Action\<[WebRequestError](ModIO.WebRequestError)> onError);

## Parameters

| Name | Description |
| - | - |
| modId | Identifier of the mod to update |
| modEdits | Data to submit to the server |
| onSuccess | Action to execute if the submission succeeds |
| onError | Action to execute if the submission returns an error |

## Description

Submits changes to a mod to the server.

