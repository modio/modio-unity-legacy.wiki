# [ModManager](ModIO.ModManager).UploadModBinary_Unzipped

public static void UploadModBinary_Unzipped(int modId, [EditableModfile](ModIO.EditableModfile) modfileValues, string unzippedBinaryLocation, bool setActiveBuild, Action\<[Modfile](ModIO.Modfile)> onSuccess, Action\<[WebRequestError](ModIO.WebRequestError)> onError);

## Parameters

| Name | Description |
| - | - |
| modId | Identifier of the binary submission target mod |
| modfileValues | Modfile data to submit |
| unzippedBinaryLocation | Location of the build file |
| setActiveBuild |  |
| onSuccess | Action to execute if the submission succeeds |
| onError | Action to execute if the submission returns an error |

## Description

Zips and uploads a mod data file as a new build to the servers.

