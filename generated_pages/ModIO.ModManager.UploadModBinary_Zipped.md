# [ModManager](ModIO.ModManager).UploadModBinary_Zipped

public static void UploadModBinary_Zipped(int modId, [EditableModfile](ModIO.EditableModfile) modfileValues, string binaryZipLocation, bool setActiveBuild, Action\<[Modfile](ModIO.Modfile)> onSuccess, Action\<[WebRequestError](ModIO.WebRequestError)> onError);

## Parameters

| Name | Description |
| - | - |
| modId | Identifier of the binary submission target mod |
| modfileValues | Modfile data to submit |
| binaryZipLocation | Location of the mod archive |
| setActiveBuild |  |
| onSuccess | Action to execute if the submission succeeds |
| onError | Action to execute if the submission returns an error |

## Description

Uploads a zipped mod binary as a new build to the servers.

