# [ModManager](ModIO.ModManager).UploadModBinaryDirectory

public static void UploadModBinaryDirectory(int modId, [EditableModfile](ModIO.EditableModfile) modfileValues, string binaryDirectory, bool setActiveBuild, Action\<[Modfile](ModIO.Modfile)> onSuccess, Action\<[WebRequestError](ModIO.WebRequestError)> onError);

## Parameters

| Name | Description |
| - | - |
| modId | Identifier of the binary submission target mod |
| modfileValues | Modfile data to submit |
| binaryDirectory | Directory of the mod contents |
| setActiveBuild |  |
| onSuccess | Action to execute if the submission succeeds |
| onError | Action to execute if the submission returns an error |

## Description

Zips and uploads a mod data directory as a new build to the servers.

