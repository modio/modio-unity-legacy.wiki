# [ModManager](ModIO.ModManager).UploadModBinary_Unzipped

public static void UploadModBinary_Unzipped(int modId, [EditableModfile](ModIO.EditableModfile) modfileValues, string unzippedBinaryLocation, bool setActiveBuild, Action\<[Modfile](ModIO.Modfile)> onSuccess, Action\<[WebRequestError](ModIO.WebRequestError)> onError);

## Parameters

| Name | Description |
| - | - |
| modId |  |
| modfileValues |  |
| unzippedBinaryLocation |  |
| setActiveBuild |  |
| onSuccess |  |
| onError |  |

## Description

Zips and uploads a mod data file as a new build to the servers.

