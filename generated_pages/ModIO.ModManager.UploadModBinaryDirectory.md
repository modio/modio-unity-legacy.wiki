# [ModManager](ModIO.ModManager).UploadModBinaryDirectory

public static void UploadModBinaryDirectory(int modId, [EditableModfile](ModIO.EditableModfile) modfileValues, string binaryDirectory, bool setActiveBuild, Action\<[Modfile](ModIO.Modfile)> onSuccess, Action\<[WebRequestError](ModIO.WebRequestError)> onError);

## Parameters

| Name | Description |
| - | - |
| modId |  |
| modfileValues |  |
| binaryDirectory |  |
| setActiveBuild |  |
| onSuccess |  |
| onError |  |

## Description

Zips and uploads a mod data directory as a new build to the servers.

