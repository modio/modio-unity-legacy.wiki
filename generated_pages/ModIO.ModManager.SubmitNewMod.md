# [ModManager](ModIO.ModManager).SubmitNewMod

public static void SubmitNewMod([EditableModProfile](ModIO.EditableModProfile) newModProfile, Action\<[ModProfile](ModIO.ModProfile)> onSuccess, Action\<[WebRequestError](ModIO.WebRequestError)> onError);

## Parameters

| Name | Description |
| - | - |
| newModProfile | Data to submit to the server |
| onSuccess | Action to execute if the submission succeeds |
| onError | Action to execute if the submission returns an error |

## Description

Submits a new mod to the server.

