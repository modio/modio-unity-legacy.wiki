# [ModManager](ModIO.ModManager).UploadModBinary_Zipped

public static void UploadModBinary_Zipped(int modId, [EditableModfile](ModIO.EditableModfile) modfileValues, string binaryZipLocation, bool setActiveBuild, Action\<[Modfile](ModIO.Modfile)> onSuccess, Action\<[WebRequestError](ModIO.WebRequestError)> onError);

## Parameters

| Name | Description |
| - | - |
| modId |  |
| modfileValues |  |
| binaryZipLocation |  |
| setActiveBuild |  |
| onSuccess |  |
| onError |  |

## Description

Uploads a zipped mod binary as a new build to the servers.

